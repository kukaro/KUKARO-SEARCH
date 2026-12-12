---
title: Redis Sorted Set (ZSet) 구조, 원리, 예제 상세 분석
tags: [redis, sorted-set, zset, leaderboard, data-structure]
created: 2026-12-12
updated: 2026-12-12
---

# Redis Sorted Set (ZSet)

## 1. ZSet이란?

**Sorted Set(ZSet)** 은 Redis의 자료구조 중 하나로, 각 멤버(member)에 **score(점수)** 가 부여되어 score 기준으로 **자동 정렬**되는 집합이다.

```
Key: "game:leaderboard"
┌──────────┬───────┐
│  Member  │ Score │
├──────────┼───────┤
│  alice   │ 1500  │  ← rank 2 (0-based)
│  charlie │ 1800  │  ← rank 1
│  bob     │ 2000  │  ← rank 0 (1등)
└──────────┴───────┘
  score 오름차순으로 내부 정렬됨
```

### Set과의 차이

| 자료구조 | 중복 허용 | 정렬 | 용도 |
|---------|----------|------|------|
| Set | X | X (순서 없음) | 태그, 좋아요 유저 목록 |
| Sorted Set | X (member 기준) | O (score 기준) | 랭킹, 타임라인, 우선순위 큐 |

---

## 2. 내부 구조와 원리

ZSet은 내부적으로 **두 가지 자료구조를 동시에** 사용한다.

### 소규모일 때: ziplist (listpack)

멤버 수가 적고(기본 128개 이하) 각 멤버 크기가 작을 때(기본 64바이트 이하) 사용한다.

```
연속된 메모리 블록에 [member1, score1, member2, score2, ...] 순서대로 저장
→ 메모리 효율 극대화, 순차 탐색
```

**128개면 순차 탐색이 느리지 않은가?**

직관적으로는 128개도 많아 보이지만, 실제로는 **Skip List보다 빠르다.**

- ziplist는 **연속된 메모리 블록**이다. CPU 캐시 라인(보통 64바이트)에 여러 항목이 한꺼번에 올라온다
- Skip List는 각 노드가 **포인터로 연결**되어 메모리 여기저기에 흩어져 있다. 노드 접근마다 캐시 미스 발생 가능

```
ziplist (연속 메모리):
[m1|s1|m2|s2|m3|s3|...] → CPU 캐시에 한 번에 로드, 순차 접근 매우 빠름

Skip List (포인터 기반):
node1 → (포인터) → node2 → (포인터) → node3 → 메모리 점프마다 캐시 미스 가능
```

| 비교 항목 | ziplist (128개) | Skip List (128개) |
|----------|----------------|-------------------|
| 알고리즘 복잡도 | O(N) = 128 | O(log N) ≈ 7 |
| 메모리 접근 패턴 | 연속 → 캐시 히트 | 포인터 추적 → 캐시 미스 |
| 실제 속도 | **더 빠름** | 더 느림 |
| 메모리 사용량 | 매우 적음 (오버헤드 없음) | 노드당 포인터 여러 개 |

O(128)의 순차 스캔이 O(7)의 포인터 점프보다 실제로 빠른 이유는 **현대 CPU의 캐시 구조** 때문이다. 연속 메모리의 순차 읽기는 CPU가 가장 잘 하는 작업이다. 이것은 Redis 개발자가 벤치마크를 통해 128이라는 임계값을 정한 결과이다.

이 임계값은 `redis.conf`에서 변경할 수 있다:

```bash
zset-max-ziplist-entries 128    # 멤버 수 임계값
zset-max-ziplist-value 64       # 멤버 크기 임계값 (바이트)
```

### 대규모일 때: Skip List + Hash Table

멤버가 많아지면 자동으로 전환된다.

```
Skip List (정렬 + 범위 검색)
━━━━━━━━━━━━━━━━━━━━━━━━━━━
Level 3:  HEAD ─────────────────────────────── bob(2000)
Level 2:  HEAD ──────────── charlie(1800) ──── bob(2000)
Level 1:  HEAD ── alice(1500) ── charlie(1800) ── bob(2000)

+ Hash Table (O(1) 단건 조회)
━━━━━━━━━━━━━━━━━━━━━━━━━━━
"alice"   → 1500
"bob"     → 2000
"charlie" → 1800
```

**Skip List**는 여러 레벨의 연결 리스트로, 상위 레벨에서 큰 폭으로 건너뛰며 탐색하므로 평균 O(log N)의 검색 성능을 제공한다. 균형 트리(B-Tree, Red-Black Tree)와 성능이 비슷하지만 구현이 훨씬 단순하다.

**레벨 결정 방식: 확률(랜덤)**

Skip List의 각 노드가 몇 레벨까지 올라갈지는 score나 삽입 순서가 아니라 **동전 던지기(확률)** 로 결정된다.

Redis의 실제 구현 (`t_zset.c`):

```c
// Redis 소스코드의 레벨 결정 함수
#define ZSKIPLIST_MAXLEVEL 32  // 최대 레벨
#define ZSKIPLIST_P 0.25       // 승급 확률 (25%)

int zslRandomLevel(void) {
    int level = 1;
    while ((random() & 0xFFFF) < (ZSKIPLIST_P * 0xFFFF))
        level += 1;              // 25% 확률로 레벨 +1
    return (level < ZSKIPLIST_MAXLEVEL) ? level : ZSKIPLIST_MAXLEVEL;
}
```

동작 원리:
1. 새 노드 삽입 시 `zslRandomLevel()` 호출
2. 기본 레벨 1에서 시작
3. **25% 확률**로 레벨을 1 올림 → 다시 25% 확률로 또 올림 → 반복
4. 최대 32레벨까지 가능

```
삽입되는 각 노드의 레벨 확률:
Level 1: 75%         ← 대부분의 노드
Level 2: 18.75%      (0.25 × 0.75)
Level 3: 4.69%       (0.25² × 0.75)
Level 4: 1.17%       (0.25³ × 0.75)
Level 5: 0.29%
  ...
Level 32: 거의 0%    ← 이론상 4^31개(≈4.6×10¹⁸)의 노드가 있어야 기대됨
```

예시 — 8개 노드 삽입 후 (확률에 의한 결과):

```
Level 4:  HEAD ─────────────────────────────────────── bob(2000)
Level 3:  HEAD ─────────────── charlie(1800) ───────── bob(2000)
Level 2:  HEAD ── alice(1500) ── charlie(1800) ─────── bob(2000) ── eve(2500)
Level 1:  HEAD ── dave(1200) ── alice(1500) ── frank(1700) ── charlie(1800) ── ...
```

- dave는 레벨 1 → Level 1에만 존재
- alice는 레벨 2 → Level 1, 2에 존재
- bob은 레벨 4 → Level 1, 2, 3, 4에 존재 (운이 좋았음)

**탐색 방식: 최상위 레벨에서 시작하여 내려온다**

```
찾으려는 값: charlie(1800)

Level 4:  HEAD ───────────────────────────────── bob(2000)
          ① 2000 > 1800 → 아래로 ↓

Level 3:  HEAD ─────────── charlie(1800) ─────── bob(2000)
          ② 오른쪽 이동 → charlie(1800) 발견!
```

탐색 알고리즘:
1. **최상위 레벨의 HEAD에서 시작**
2. 오른쪽 노드의 score가 목표보다 작거나 같으면 → **오른쪽으로 이동**
3. 오른쪽 노드의 score가 목표보다 크면 → **한 레벨 아래로 내려감**
4. 목표를 찾거나 Level 1에서도 못 찾으면 종료

좀 더 복잡한 예시 (frank(1700) 찾기):

```
Level 4:  HEAD ─────────────────────────────────────── bob(2000)
          ① HEAD에서 시작. 오른쪽 bob(2000) > 1700 → 아래로 ↓

Level 3:  HEAD ─────────── charlie(1800) ─────────── bob(2000)
          ② 오른쪽 charlie(1800) > 1700 → 아래로 ↓

Level 2:  HEAD ── alice(1500) ── charlie(1800) ─────── bob(2000)
          ③ 오른쪽 alice(1500) ≤ 1700 → 오른쪽으로 →
          ④ alice에서 오른쪽 charlie(1800) > 1700 → 아래로 ↓

Level 1:  ... ── alice(1500) ── frank(1700) ── charlie(1800) ── ...
          ⑤ alice에서 오른쪽 frank(1700) = 1700 → 발견!
```

이렇게 상위 레벨에서 큰 폭으로 건너뛰고, 하위 레벨에서 세밀하게 찾기 때문에 전체 노드를 순차 탐색할 필요가 없다. 마치 사전에서 목차로 대략적인 위치를 잡고, 해당 페이지에서 세부 항목을 찾는 것과 같다.

**이진 탐색과의 비교 — 비슷하지만 다르다**

레벨을 줄이며 범위를 좁혀간다는 점에서 이진 탐색과 개념이 유사하다. 하지만 구조적 차이가 있다.

| 구분 | 이진 탐색 | Skip List |
|------|----------|-----------|
| 자료구조 | 정렬된 **배열** | **연결 리스트** 기반 |
| 분할 방식 | 정확히 절반 | 확률적 (25%가 상위 레벨) |
| 중간 지점 접근 | O(1) — 인덱스로 바로 접근 | 불가능 — 포인터를 따라가야 함 |
| 삽입/삭제 | O(N) — 배열 밀어내기 필요 | **O(log N)** — 포인터만 변경 |
| 검색 | O(log N) | O(log N) |

핵심 차이는 **삽입/삭제 성능**이다:

```
이진 탐색 (배열):
삽입 전: [1200, 1500, 1800, 2000, 2500]
1700 삽입: [1200, 1500, 1700, 1800, 2000, 2500]
                          ↑ 여기부터 뒤로 한 칸씩 밀어야 함 → O(N)

Skip List (연결 리스트):
삽입 전: ...→ 1500 → 1800 →...
1700 삽입: ...→ 1500 → 1700 → 1800 →...
                       ↑ 포인터만 연결 → O(log N) (탐색) + O(1) (삽입)
```

검색만 하면 정렬된 배열 + 이진 탐색이 더 효율적이다. 하지만 Redis ZSet은 **실시간으로 score가 추가/변경/삭제**되는 환경이다. 매번 배열을 밀어내는 O(N) 비용은 감당할 수 없기 때문에, 검색도 O(log N)이고 삽입/삭제도 O(log N)인 Skip List가 선택된 것이다.

**왜 확률인가? (B-Tree와의 비교)**

| 구분 | B-Tree / Red-Black Tree | Skip List |
|------|------------------------|-----------|
| 균형 유지 | 삽입/삭제 시 회전(rotation) 연산 필요 | 확률로 자연스럽게 균형 |
| 구현 복잡도 | 높음 (회전, 색상 변환 등) | 낮음 (랜덤 레벨 + 포인터 연결) |
| 동시성 | 회전 시 여러 노드 잠금 필요 | 국소적 잠금만으로 충분 |
| 평균 성능 | O(log N) 보장 | O(log N) 기대값 (확률적) |

확률 기반이므로 최악의 경우 모든 노드가 Level 1이 될 수 있지만, 그 확률은 천문학적으로 낮다. 실용적으로는 균형 트리와 동등한 성능이면서 구현이 훨씬 간단하다. Redis 개발자 antirez가 Skip List를 선택한 이유도 "비슷한 성능에 코드가 훨씬 단순하고 디버깅이 쉽다"는 것이었다.

**왜 25%인가?**

Skip List 논문(William Pugh, 1990)에서는 p=0.5(50%)를 제안했지만, Redis는 **p=0.25(25%)** 를 사용한다.

| 확률 | 평균 포인터 수/노드 | 메모리 | 검색 성능 |
|------|-------------------|--------|----------|
| p=0.5 | 2개 | 많음 | 약간 더 빠름 |
| p=0.25 | 1.33개 | **적음** | 충분히 빠름 |

p=0.25는 메모리를 절약하면서도 검색 성능 저하가 미미하다. 노드당 평균 포인터 수가 `1/(1-p)` = 1.33개로, p=0.5의 2개보다 33% 적은 메모리를 사용한다.

**값이 중복 저장되어 메모리 손해 아닌가?**

좋은 질문이지만, **값(member, score)은 중복 저장되지 않는다.** 각 레벨에 저장되는 것은 값의 복사본이 아니라 **포인터(주소)**다.

```
실제 메모리 구조:

노드 객체 (1개만 존재)
┌─────────────────────────┐
│ member: "alice"          │
│ score: 1500              │
│ levels[]:                │
│   [0] → 다음 Level 1 노드 포인터   (8바이트)
│   [1] → 다음 Level 2 노드 포인터   (8바이트)
│   [2] → 다음 Level 3 노드 포인터   (8바이트)  ← 레벨 3까지 올라간 경우
└─────────────────────────┘
```

Level 1, 2, 3에 alice가 보이지만, 실제로는 **하나의 노드 객체**에 각 레벨별 포인터만 추가된 것이다. `"alice"`라는 문자열이나 `1500`이라는 score가 3번 복사되는 것이 아니다.

```
도식에서 이렇게 보이지만:
Level 3:  HEAD ── alice(1500) ──────── ...
Level 2:  HEAD ── alice(1500) ──────── ...
Level 1:  HEAD ── alice(1500) ──────── ...

실제로는:
Level 3:  HEAD ── ┐
Level 2:  HEAD ── ┤── [alice 노드 1개] ── ...
Level 1:  HEAD ── ┘
```

추가되는 메모리는 레벨당 **포인터 하나(8바이트, 64bit 시스템)** 뿐이다.

| 항목 | 크기 |
|------|------|
| member "alice" | 5바이트 (1번만 저장) |
| score 1500 | 8바이트 (1번만 저장) |
| Level 1 포인터 | 8바이트 (모든 노드) |
| Level 2 포인터 | 8바이트 (25%의 노드만) |
| Level 3 포인터 | 8바이트 (6.25%의 노드만) |

p=0.25 기준 노드당 평균 포인터 수는 1.33개이므로, 순수 연결 리스트(포인터 1개) 대비 약 **33%의 포인터 오버헤드**만 추가된다. 이 정도의 메모리로 O(N) → O(log N) 성능을 얻는 것은 매우 효율적인 트레이드오프다.

**Hash Table**은 멤버 이름으로 score를 O(1)에 조회하기 위해 병행 사용된다.

| 연산 | Skip List 역할 | Hash Table 역할 |
|------|---------------|----------------|
| ZADD | 정렬된 위치에 삽입 | member→score 매핑 저장 |
| ZSCORE | - | member로 score 즉시 조회 |
| ZRANK | 순서대로 순위 계산 | - |
| ZRANGE | 범위 순회 | - |

---

## 3. 시간 복잡도

| 명령어 | 복잡도 | 설명 |
|--------|--------|------|
| `ZADD` | O(log N) | Skip List에 삽입 |
| `ZREM` | O(log N) | 삭제 |
| `ZSCORE` | O(1) | Hash Table에서 조회 |
| `ZRANK` / `ZREVRANK` | O(log N) | 순위 계산 |
| `ZRANGE` / `ZREVRANGE` | O(log N + M) | M = 반환 개수 |
| `ZINCRBY` | O(log N) | score 변경 후 재정렬 |
| `ZCARD` | O(1) | 전체 멤버 수 |

RDB에서 `ORDER BY score DESC LIMIT 10`은 인덱스가 없으면 풀 스캔이지만, ZSet은 항상 O(log N + M)이다.

---

## 4. Redis CLI 예제

### 기본 CRUD

```bash
# 멤버 추가 (ZADD key score member)
ZADD game:leaderboard 1500 alice
ZADD game:leaderboard 2000 bob
ZADD game:leaderboard 1800 charlie

# 한번에 여러 멤버 추가
ZADD game:leaderboard 1200 dave 2500 eve 1900 frank
```

### 조회

```bash
# score 오름차순 전체 조회
ZRANGE game:leaderboard 0 -1 WITHSCORES
# 결과: dave(1200), alice(1500), charlie(1800), frank(1900), bob(2000), eve(2500)

# score 내림차순 상위 3명
ZREVRANGE game:leaderboard 0 2 WITHSCORES
# 결과: eve(2500), bob(2000), frank(1900)

# 특정 멤버의 score 조회
ZSCORE game:leaderboard alice
# 결과: "1500"

# 특정 멤버의 순위 (내림차순, 0-based)
ZREVRANK game:leaderboard alice
# 결과: 4 (즉 5등)

# 전체 멤버 수
ZCARD game:leaderboard
# 결과: 6
```

### score 범위로 조회

```bash
# score 1500~2000 사이의 멤버 (오름차순)
ZRANGEBYSCORE game:leaderboard 1500 2000 WITHSCORES
# 결과: alice(1500), charlie(1800), frank(1900), bob(2000)

# score 1500 초과 ~ 2000 미만
ZRANGEBYSCORE game:leaderboard (1500 (2000 WITHSCORES
# 결과: charlie(1800), frank(1900)

# score 상위 무한대 ~ 하위 1800 이상
ZREVRANGEBYSCORE game:leaderboard +inf 1800 WITHSCORES
# 결과: eve(2500), bob(2000), frank(1900), charlie(1800)
```

### 수정 및 삭제

```bash
# score 증감
ZINCRBY game:leaderboard 700 alice
# 결과: "2200" (alice: 1500 → 2200, 자동 재정렬)

# 멤버 삭제
ZREM game:leaderboard dave
# 결과: 1 (삭제된 수)

# 순위 범위로 삭제 (하위 2명 제거)
ZREMRANGEBYRANK game:leaderboard 0 1

# score 범위로 삭제 (1000~1500점 제거)
ZREMRANGEBYSCORE game:leaderboard 1000 1500
```

---

## 5. Spring Boot 코드 예제 (이 프로젝트)

### LeaderboardService

```java
@Service
public class LeaderboardService {

    private static final String KEY = "game:leaderboard";

    @Autowired
    private RedisTemplate<String, Object> redisTemplate;

    // ──────────────── ZADD ────────────────
    // 점수 등록/갱신. 같은 member가 이미 있으면 score만 업데이트된다.
    public void addScore(String player, double score) {
        redisTemplate.opsForZSet().add(KEY, player, score);
    }

    // ──────────────── ZREVRANGE WITHSCORES ────────────────
    // 상위 N명을 score 내림차순으로 조회.
    // TypedTuple<Object>는 (value, score) 쌍을 담는 객체이다.
    public Set<ZSetOperations.TypedTuple<Object>> getTopN(int n) {
        return redisTemplate.opsForZSet().reverseRangeWithScores(KEY, 0, n - 1);
    }

    // ──────────────── ZREVRANK ────────────────
    // 특정 플레이어의 순위를 반환한다 (0-based, 내림차순).
    // 반환값 0 = 1등, 1 = 2등, null = 해당 멤버 없음
    public Long getRank(String player) {
        return redisTemplate.opsForZSet().reverseRank(KEY, player);
    }

    // ──────────────── ZINCRBY ────────────────
    // 기존 score에 delta를 더한다. 음수를 넣으면 감소.
    // 멤버가 없으면 0 + delta로 새로 생성된다.
    public Double incrementScore(String player, double delta) {
        return redisTemplate.opsForZSet().incrementScore(KEY, player, delta);
    }
}
```

### RedisTemplate 메서드 ↔ Redis 명령어 대응

| Java 메서드 | Redis 명령어 | 설명 |
|------------|-------------|------|
| `opsForZSet().add(key, member, score)` | `ZADD key score member` | 추가/갱신 |
| `opsForZSet().remove(key, member)` | `ZREM key member` | 삭제 |
| `opsForZSet().score(key, member)` | `ZSCORE key member` | score 조회 |
| `opsForZSet().rank(key, member)` | `ZRANK key member` | 순위 (오름차순) |
| `opsForZSet().reverseRank(key, member)` | `ZREVRANK key member` | 순위 (내림차순) |
| `opsForZSet().range(key, start, end)` | `ZRANGE key start end` | 범위 조회 (오름차순) |
| `opsForZSet().reverseRange(key, start, end)` | `ZREVRANGE key start end` | 범위 조회 (내림차순) |
| `opsForZSet().reverseRangeWithScores(key, start, end)` | `ZREVRANGE key start end WITHSCORES` | score 포함 조회 |
| `opsForZSet().incrementScore(key, member, delta)` | `ZINCRBY key delta member` | score 증감 |
| `opsForZSet().rangeByScore(key, min, max)` | `ZRANGEBYSCORE key min max` | score 범위 조회 |
| `opsForZSet().size(key)` | `ZCARD key` | 전체 멤버 수 |

### API 호출 예시와 Redis 내부 변화

```
① POST /api/leaderboard/alice/1500
   Redis: ZADD game:leaderboard 1500 alice
   내부:  [alice:1500]

② POST /api/leaderboard/bob/2000
   Redis: ZADD game:leaderboard 2000 bob
   내부:  [alice:1500, bob:2000]  ← 자동 정렬

③ POST /api/leaderboard/charlie/1800
   Redis: ZADD game:leaderboard 1800 charlie
   내부:  [alice:1500, charlie:1800, bob:2000]

④ GET /api/leaderboard/top/3
   Redis: ZREVRANGE game:leaderboard 0 2 WITHSCORES
   응답:  [bob:2000, charlie:1800, alice:1500]

⑤ GET /api/leaderboard/rank/alice
   Redis: ZREVRANK game:leaderboard alice
   응답:  2 (0-based → 실제 3등)

⑥ POST /api/leaderboard/increment/alice/700
   Redis: ZINCRBY game:leaderboard 700 alice
   내부:  [charlie:1800, bob:2000, alice:2200]  ← 자동 재정렬!
   응답:  2200.0

⑦ GET /api/leaderboard/top/3
   Redis: ZREVRANGE game:leaderboard 0 2 WITHSCORES
   응답:  [alice:2200, bob:2000, charlie:1800]  ← alice가 1등으로!
```

---

## 6. 실전 활용 사례

| 사례 | Key | Member | Score |
|------|-----|--------|-------|
| 게임 리더보드 | `game:leaderboard` | 플레이어 ID | 점수 |
| 실시간 인기 검색어 | `trending:search` | 검색어 | 검색 횟수 |
| 타임라인/피드 정렬 | `feed:user:123` | 게시물 ID | 타임스탬프 (Unix) |
| 작업 우선순위 큐 | `job:priority` | 작업 ID | 우선순위 값 |
| 근처 매장 거리순 | `nearby:stores` | 매장 ID | 거리 (km) |
| Rate Limiter | `ratelimit:user:123` | 요청 타임스탬프 | 타임스탬프 |

### 타임라인 예시

```bash
# 게시물을 타임스탬프(score)로 추가
ZADD feed:user:123 1702400000 "post:1001"
ZADD feed:user:123 1702400300 "post:1002"
ZADD feed:user:123 1702400600 "post:1003"

# 최신 게시물 10개 조회 (내림차순 = 최신순)
ZREVRANGE feed:user:123 0 9
```

### Rate Limiter 예시 (1분에 최대 10회)

```bash
# 요청마다 현재 타임스탬프를 member이자 score로 추가
ZADD ratelimit:user:123 1702400050 "1702400050"

# 1분 이전 요청 삭제
ZREMRANGEBYSCORE ratelimit:user:123 0 1702399990

# 현재 요청 수 확인
ZCARD ratelimit:user:123
# 10 이상이면 → 요청 거부
```

---

## 7. 주의사항

- **member는 유일해야 한다.** 같은 member로 `ZADD`하면 score가 덮어써진다 (upsert 동작)
- **score는 double 타입이다.** 부동소수점이므로 정밀한 금액 비교에는 주의가 필요하다
- **score가 같으면?** member를 사전순(lexicographic)으로 정렬한다
- **0-based 순위:** `ZREVRANK`의 반환값 0 = 1등이다. 사용자에게 보여줄 때는 +1 필요
