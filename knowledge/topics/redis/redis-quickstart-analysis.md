---
title: Redis Quickstart 프로젝트 분석
tags: [redis, spring-boot, java, cache, pub-sub, distributed-lock, leaderboard]
created: 2026-12-12
updated: 2026-12-12
---

# Redis Quickstart 프로젝트 분석

## 1. 프로젝트 개요

Spring Boot 3.4.1 + Java 21 기반의 Redis 활용 예제 프로젝트이다. Redis의 핵심 기능 5가지를 REST API로 체험할 수 있도록 구성되어 있다.

| 기능 | Redis 자료구조 | 핵심 클래스 |
|------|---------------|------------|
| 상품 CRUD | Hash | `ProductRepository` |
| 사용자 캐싱 | String (Spring Cache) | `UserService` |
| 리더보드 | Sorted Set (ZSet) | `LeaderboardService` |
| 알림 Pub/Sub | Channel | `NotificationPublisher` / `NotificationSubscriber` |
| 분산 락 | String + Lua Script | `DistributedLockService` |

---

## 2. 인프라 구성

### Docker Compose

```yaml
# docker-compose.yml
services:
  redis:
    image: redis:7.4-alpine
    ports:
      - "6379:6379"
    command: redis-server --requirepass mypassword --appendonly yes
    volumes:
      - redis-data:/data

  redis-insight:
    image: redis/redisinsight:latest
    ports:
      - "5540:5540"
    depends_on:
      - redis
```

- **Redis 7.4 Alpine**: 경량 이미지 사용, 비밀번호 인증 + AOF 영속화 활성화
- **RedisInsight**: 브라우저 기반 Redis GUI 도구 (포트 5540)

### application.yml

```yaml
spring:
  data:
    redis:
      host: localhost
      port: 6379
      password: mypassword
  cache:
    type: redis
    redis:
      time-to-live: 60000  # 캐시 TTL 60초
```

---

## 3. Redis 설정 (Config)

### 3-1. RedisTemplate 직렬화 설정

```java
// config/RedisConfig.java
@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);

        // Key → 문자열 직렬화
        template.setKeySerializer(new StringRedisSerializer());
        // Value → JSON 직렬화
        template.setValueSerializer(new GenericJackson2JsonRedisSerializer());

        // Hash의 Key/Value도 동일하게 설정
        template.setHashKeySerializer(new StringRedisSerializer());
        template.setHashValueSerializer(new GenericJackson2JsonRedisSerializer());
        return template;
    }
}
```

**핵심 포인트:**
- `StringRedisSerializer`: Redis에서 Key를 사람이 읽을 수 있는 문자열로 저장
- `GenericJackson2JsonRedisSerializer`: Value를 JSON 형태로 직렬화 → `@class` 필드가 자동 포함되어 역직렬화 시 타입 복원 가능
- 기본 `JdkSerializationRedisSerializer`를 사용하면 바이너리로 저장되어 Redis CLI에서 읽기 어려움

### 3-2. 캐시 활성화

```java
// config/CacheConfig.java
@Configuration
@EnableCaching  // Spring Cache 추상화 활성화
public class CacheConfig {
}
```

`@EnableCaching`만 선언하면 `application.yml`의 `spring.cache.type: redis` 설정에 의해 Redis가 캐시 저장소로 사용된다.

### 3-3. Pub/Sub 설정

```java
// config/PubSubConfig.java
@Configuration
public class PubSubConfig {

    @Bean
    public ChannelTopic topic() {
        return new ChannelTopic("notification");  // 채널 이름 정의
    }

    @Bean
    public MessageListenerAdapter messageListener() {
        return new MessageListenerAdapter(new NotificationSubscriber());
    }

    @Bean
    public RedisMessageListenerContainer container(
            RedisConnectionFactory connectionFactory,
            MessageListenerAdapter messageListener,
            ChannelTopic topic) {
        RedisMessageListenerContainer container = new RedisMessageListenerContainer();
        container.setConnectionFactory(connectionFactory);
        container.addMessageListener(messageListener, topic);  // 리스너 ↔ 채널 바인딩
        return container;
    }
}
```

**구조:** Publisher → `"notification"` 채널 → `RedisMessageListenerContainer` → `NotificationSubscriber.onMessage()`

---

## 4. 기능별 상세 분석

### 4-1. 상품 CRUD — Redis Hash 활용

**Redis Hash**는 하나의 Key 안에 여러 field-value 쌍을 저장하는 자료구조이다. RDB의 테이블 한 행(row)과 유사하다.

```java
// repository/ProductRepository.java
@Repository
public class ProductRepository {

    private static final String HASH_KEY = "Product";  // Redis Hash의 Key

    @Autowired
    private RedisTemplate<String, Object> template;

    // 저장: HSET Product {id} {product JSON}
    public Product save(Product product) {
        template.opsForHash().put(HASH_KEY, product.getId(), product);
        return product;
    }

    // 전체 조회: HVALS Product
    public List<Object> findAll() {
        return template.opsForHash().values(HASH_KEY);
    }

    // 단건 조회: HGET Product {id}
    public Product findById(String id) {
        return (Product) template.opsForHash().get(HASH_KEY, id);
    }

    // 삭제: HDEL Product {id}
    public void delete(String id) {
        template.opsForHash().delete(HASH_KEY, id);
    }
}
```

**Redis 내부 저장 구조:**
```
Key: "Product"
  Field: "1"  → Value: {"@class":"com.example.redis.model.Product","id":"1","name":"노트북","price":1500000}
  Field: "2"  → Value: {"@class":"com.example.redis.model.Product","id":"2","name":"키보드","price":89000}
```

**API 엔드포인트:**

| Method | URL | 설명 |
|--------|-----|------|
| POST | `/api/products` | 상품 생성 |
| GET | `/api/products` | 전체 조회 |
| GET | `/api/products/{id}` | 단건 조회 |
| DELETE | `/api/products/{id}` | 삭제 |

---

### 4-2. 사용자 캐싱 — Spring Cache + Redis

DB 조회 결과를 Redis에 캐싱하여 반복 조회 시 DB 부하를 줄이는 패턴이다.

```java
// service/UserService.java
@Service
@Slf4j
public class UserService {

    // 첫 호출: DB 조회 후 캐시 저장 / 이후 호출: 캐시에서 즉시 반환
    @Cacheable(value = "users", key = "#id")
    public User findById(Long id) {
        log.info("DB 조회 실행: id={}", id);  // 캐시 히트 시 이 로그가 출력되지 않음
        simulateSlowQuery();  // 2초 지연으로 DB 조회 시뮬레이션
        return new User(id, "User" + id, "user" + id + "@test.com");
    }

    // 업데이트 후 캐시도 갱신 (Cache-Aside 패턴의 write-through)
    @CachePut(value = "users", key = "#user.id")
    public User update(User user) {
        log.info("업데이트 + 캐시 갱신: {}", user);
        return user;
    }

    // 삭제 시 캐시에서도 제거
    @CacheEvict(value = "users", key = "#id")
    public void delete(Long id) {
        log.info("삭제 + 캐시 제거: id={}", id);
    }

    // 전체 캐시 초기화
    @CacheEvict(value = "users", allEntries = true)
    public void clearCache() {
        log.info("전체 캐시 초기화");
    }

    private void simulateSlowQuery() {
        try {
            Thread.sleep(2000);  // 2초 지연
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

**캐시 동작 흐름:**
1. `GET /api/users/1` → 첫 호출: 2초 소요 (DB 시뮬레이션) → Redis에 `users::1` 키로 캐시 저장
2. `GET /api/users/1` → 두 번째 호출: 즉시 반환 (Redis 캐시 히트)
3. 60초 후 → TTL 만료 → 다시 DB 조회

**Spring Cache 어노테이션 정리:**

| 어노테이션 | 동작 |
|-----------|------|
| `@Cacheable` | 캐시 있으면 반환, 없으면 메서드 실행 후 캐시 저장 |
| `@CachePut` | 항상 메서드 실행 + 결과를 캐시에 덮어쓰기 |
| `@CacheEvict` | 캐시에서 해당 키 제거 |

---

### 4-3. 리더보드 — Redis Sorted Set (ZSet)

**Sorted Set**은 각 멤버에 score(점수)가 부여되어 자동 정렬되는 자료구조이다. 랭킹 시스템에 최적화되어 있다.

```java
// service/LeaderboardService.java
@Service
public class LeaderboardService {

    private static final String KEY = "game:leaderboard";

    @Autowired
    private RedisTemplate<String, Object> redisTemplate;

    // 점수 등록: ZADD game:leaderboard {score} {player}
    public void addScore(String player, double score) {
        redisTemplate.opsForZSet().add(KEY, player, score);
    }

    // 상위 N명 조회 (점수 내림차순): ZREVRANGE game:leaderboard 0 {n-1} WITHSCORES
    public Set<ZSetOperations.TypedTuple<Object>> getTopN(int n) {
        return redisTemplate.opsForZSet().reverseRangeWithScores(KEY, 0, n - 1);
    }

    // 특정 플레이어 순위 조회 (0-based): ZREVRANK game:leaderboard {player}
    public Long getRank(String player) {
        return redisTemplate.opsForZSet().reverseRank(KEY, player);
    }

    // 점수 증감: ZINCRBY game:leaderboard {delta} {player}
    public Double incrementScore(String player, double delta) {
        return redisTemplate.opsForZSet().incrementScore(KEY, player, delta);
    }
}
```

**사용 예시:**
```
POST /api/leaderboard/alice/1500   → alice = 1500점
POST /api/leaderboard/bob/2000     → bob = 2000점
POST /api/leaderboard/charlie/1800 → charlie = 1800점
GET  /api/leaderboard/top/3        → [bob:2000, charlie:1800, alice:1500]
GET  /api/leaderboard/rank/alice   → 2 (0-based, 즉 3등)
POST /api/leaderboard/increment/alice/700 → alice = 2200점 (1등으로 올라감)
```

**Sorted Set의 시간 복잡도:**
- `ZADD`, `ZREVRANK`, `ZINCRBY`: O(log N)
- `ZREVRANGE`: O(log N + M) (M = 반환 개수)
- RDB로 구현하면 `ORDER BY score DESC LIMIT N` → 전체 테이블 스캔 가능성

---

### 4-4. 알림 Pub/Sub — 메시지 발행/구독

Redis Pub/Sub은 채널 기반의 실시간 메시지 브로드캐스팅 시스템이다.

```java
// service/NotificationPublisher.java — 발행자
@Service
public class NotificationPublisher {

    @Autowired
    private RedisTemplate<String, Object> redisTemplate;

    @Autowired
    private ChannelTopic topic;

    // PUBLISH notification {message}
    public void publish(String message) {
        redisTemplate.convertAndSend(topic.getTopic(), message);
    }
}
```

```java
// subscriber/NotificationSubscriber.java — 구독자
@Slf4j
public class NotificationSubscriber implements MessageListener {

    @Override
    public void onMessage(Message message, byte[] pattern) {
        String msg = new String(message.getBody());
        log.info("수신된 메시지: {}", msg);  // 메시지 수신 시 로그 출력
    }
}
```

**동작 흐름:**
```
POST /api/notify?msg=안녕하세요
  → NotificationPublisher.publish("안녕하세요")
    → Redis PUBLISH "notification" "안녕하세요"
      → NotificationSubscriber.onMessage() → 로그: "수신된 메시지: 안녕하세요"
```

**Pub/Sub 특성:**
- Fire-and-forget: 메시지가 영속화되지 않음 (구독자가 없으면 메시지 소실)
- 1:N 브로드캐스트: 여러 구독자가 동일 채널을 구독하면 모두 수신
- 메시지 큐가 필요하면 Redis Streams 사용 권장

**ChannelTopic의 채널 정보는 어디에 저장되는가?**

```java
@Bean
public ChannelTopic topic() {
    return new ChannelTopic("notification");
}
```

**둘 다 아니다 — 채널은 "저장"되지 않는다.**

Redis Pub/Sub의 채널은 Key-Value처럼 Redis에 데이터로 저장되는 것이 아니다. 채널은 **구독자가 있을 때만 존재하는 가상의 통로**이다.

| 구분 | 저장 여부 | 설명 |
|------|----------|------|
| `ChannelTopic` Java 객체 | Spring 애플리케이션 메모리 (JVM 힙) | 채널 이름 `"notification"` 문자열을 갖고 있는 단순 Java 객체 |
| Redis 서버의 채널 | 저장되지 않음 | 구독자가 `SUBSCRIBE notification` 하면 Redis가 내부적으로 구독 목록에 등록. 구독자가 0명이 되면 채널 자체가 사라짐 |

동작 순서:
```
1. Spring 앱 시작
2. RedisMessageListenerContainer가 Redis에 "SUBSCRIBE notification" 명령 전송
3. Redis 서버가 내부 구독 목록에 이 연결을 등록 (디스크에 저장 X, 메모리에만 유지)
4. PUBLISH 명령이 오면 구독 목록을 보고 메시지 전달
5. 앱 종료 → 연결 끊김 → 구독 자동 해제 → 구독자 0명이면 채널 소멸
```

즉, `ChannelTopic("notification")`은 **Spring 측에서 채널 이름을 관리하기 위한 Java 객체**일 뿐이고, Redis 측에서 채널은 **구독 연결이 살아있는 동안에만 존재하는 런타임 개념**이다. AOF나 RDB 스냅샷에도 저장되지 않는다.

---

### 4-5. 분산 락 — SETNX + Lua Script

여러 서버(인스턴스)에서 동시에 같은 리소스에 접근할 때 하나만 처리되도록 보장하는 패턴이다.

```java
// service/DistributedLockService.java
@Service
@Slf4j
public class DistributedLockService {

    @Autowired
    private StringRedisTemplate redisTemplate;

    // 락 획득: SET {key} {value} NX PX {timeoutMs}
    public boolean acquireLock(String key, String value, long timeoutMs) {
        Boolean result = redisTemplate.opsForValue()
                .setIfAbsent(key, value, Duration.ofMillis(timeoutMs));
        return Boolean.TRUE.equals(result);
    }

    // 락 해제: Lua 스크립트로 원자적 비교+삭제
    public boolean releaseLock(String key, String value) {
        String script =
                "if redis.call('get', KEYS[1]) == ARGV[1] " +  // 내가 건 락인지 확인
                "then return redis.call('del', KEYS[1]) " +     // 맞으면 삭제
                "else return 0 end";                             // 아니면 무시
        Long result = redisTemplate.execute(
                new DefaultRedisScript<>(script, Long.class),
                List.of(key), value);
        return result != null && result == 1;
    }

    // 실제 사용 패턴: try-finally로 반드시 해제
    public String processWithLock(String resourceId) {
        String lockKey = "lock:" + resourceId;
        String lockValue = UUID.randomUUID().toString();  // 고유값으로 소유권 식별

        if (acquireLock(lockKey, lockValue, 5000)) {  // 5초 TTL
            try {
                log.info("락 획득 성공: {}", resourceId);
                Thread.sleep(1000);  // 비즈니스 로직 시뮬레이션
                return "처리 완료: " + resourceId;
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                return "처리 중 인터럽트 발생";
            } finally {
                releaseLock(lockKey, lockValue);  // 반드시 해제
                log.info("락 해제: {}", resourceId);
            }
        } else {
            return "락 획득 실패 - 다른 프로세스가 처리 중";
        }
    }
}
```

**왜 Lua Script로 해제하는가?**
```
// 위험한 방식 (race condition 발생 가능)
if (redis.get(key) == myValue) {   // ← 이 사이에 TTL 만료 + 다른 프로세스가 락 획득 가능
    redis.del(key);                // ← 다른 프로세스의 락을 삭제해버림!
}

// 안전한 방식 (Lua Script = 원자적 실행)
if redis.call('get', KEYS[1]) == ARGV[1] then
    return redis.call('del', KEYS[1])    -- GET + DEL이 하나의 원자적 연산
end
```

---

## 5. 프로젝트 아키텍처 요약

```
┌─────────────────────────────────────────────────┐
│                  REST API Layer                   │
│  ProductController  UserController  Leaderboard  │
│  NotificationController   LockController          │
├─────────────────────────────────────────────────┤
│               Service / Repository                │
│  ProductRepository    UserService(@Cacheable)     │
│  LeaderboardService   NotificationPublisher       │
│  DistributedLockService                           │
├─────────────────────────────────────────────────┤
│              Redis Config Layer                    │
│  RedisConfig(Template)  CacheConfig  PubSubConfig │
├─────────────────────────────────────────────────┤
│              Redis 7.4 (Docker)                   │
│  Hash | String+TTL | Sorted Set | Pub/Sub | Lua  │
└─────────────────────────────────────────────────┘
```

## 6. 의존성 구성 (build.gradle)

```groovy
dependencies {
    implementation 'org.springframework.boot:spring-boot-starter-web'        // REST API
    implementation 'org.springframework.boot:spring-boot-starter-data-redis' // Redis 연동
    implementation 'org.springframework.boot:spring-boot-starter-cache'      // Spring Cache 추상화
    implementation 'com.fasterxml.jackson.core:jackson-databind'             // JSON 직렬화
    compileOnly 'org.projectlombok:lombok'                                   // 보일러플레이트 제거
    annotationProcessor 'org.projectlombok:lombok'
}
```

## 7. 실행 방법

```bash
# 1. Redis 실행
docker-compose up -d

# 2. 애플리케이션 실행
./gradlew bootRun

# 3. API 테스트 예시
curl -X POST http://localhost:8080/api/products \
  -H "Content-Type: application/json" \
  -d '{"id":"1","name":"노트북","price":1500000}'

curl http://localhost:8080/api/users/1          # 첫 호출: 2초 / 재호출: 즉시

curl -X POST http://localhost:8080/api/leaderboard/alice/1500
curl http://localhost:8080/api/leaderboard/top/10

curl -X POST "http://localhost:8080/api/notify?msg=hello"

curl -X POST http://localhost:8080/api/lock/order-123
```

## 8. 학습 포인트 정리

| 주제 | 배운 것 | Redis 명령어 |
|------|---------|-------------|
| Hash CRUD | `opsForHash()` → 객체를 field-value로 저장 | `HSET`, `HGET`, `HVALS`, `HDEL` |
| Spring Cache | 어노테이션만으로 캐시 적용 가능 | `SET`, `GET`, `DEL` (내부) |
| Sorted Set | 실시간 랭킹을 O(log N)으로 처리 | `ZADD`, `ZREVRANGE`, `ZREVRANK`, `ZINCRBY` |
| Pub/Sub | 채널 기반 실시간 메시지 브로드캐스트 | `PUBLISH`, `SUBSCRIBE` |
| 분산 락 | SETNX + Lua Script로 원자적 락 관리 | `SET NX PX`, Lua `GET`+`DEL` |
