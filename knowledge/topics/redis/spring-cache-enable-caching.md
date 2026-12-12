---
title: Spring @EnableCaching 캐시 활성화 원리
tags: [spring, cache, redis, annotation]
created: 2026-12-12
updated: 2026-12-12
---

# @EnableCaching — 캐시 활성화란?

## 해당 코드

```java
@Configuration
@EnableCaching
public class CacheConfig {
}
```

클래스 내부에 아무 코드도 없는데 이것만으로 캐시가 동작한다. 왜?

## @EnableCaching이 하는 일

이 어노테이션 하나가 **Spring의 캐시 인프라 전체를 켜는 스위치**다.

구체적으로 다음을 활성화한다:

1. **캐시 프록시 생성** — `@Cacheable`, `@CachePut`, `@CacheEvict`가 붙은 메서드를 호출할 때 프록시가 가로채서 캐시 로직을 실행
2. **CacheManager 빈 등록** — 어떤 캐시 저장소를 쓸지 결정하는 매니저 자동 구성
3. **캐시 인터셉터 등록** — 메서드 실행 전후로 캐시 조회/저장/삭제를 처리

## 없으면 어떻게 되나?

```java
// @EnableCaching이 없는 상태
@Cacheable(value = "users", key = "#id")
public User findById(Long id) {
    // 이 어노테이션은 완전히 무시됨
    // 매번 이 메서드가 실행됨 (캐시 없음)
}
```

`@EnableCaching` 없이 `@Cacheable`을 아무리 붙여도 **아무 효과 없다**. 그냥 일반 메서드처럼 매번 실행된다.

## 캐시 저장소는 어떻게 Redis로 결정되나?

```yaml
# application.yml
spring:
  cache:
    type: redis          # ← 이 설정이 캐시 저장소를 Redis로 지정
    redis:
      time-to-live: 60000  # 캐시 TTL 60초 (60000ms)
```

**연결 고리:**

```
@EnableCaching (캐시 기능 ON)
    ↓
spring.cache.type: redis (저장소 = Redis)
    ↓
spring.data.redis.host/port/password (Redis 접속 정보)
    ↓
자동으로 RedisCacheManager 빈 생성
    ↓
@Cacheable 등의 어노테이션이 동작
```

`spring.cache.type`을 바꾸면 저장소가 바뀐다:

| 값 | 저장소 |
|----|--------|
| `redis` | Redis 서버 |
| `caffeine` | 로컬 인메모리 (Caffeine 라이브러리) |
| `simple` | ConcurrentHashMap (기본값, 로컬) |
| `none` | 캐시 비활성화 |

## 프록시 동작 흐름 (UserService 예시)

```
클라이언트 → GET /api/users/1
    ↓
UserController.getById(1)
    ↓
Spring 프록시가 가로챔 (AOP)
    ↓
Redis에서 "users::1" 키 조회
    ├─ 캐시 HIT  → Redis 값 즉시 반환 (메서드 실행 안 함)
    └─ 캐시 MISS → UserService.findById(1) 실행
                     → 결과를 Redis에 "users::1"로 저장 (TTL 60초)
                     → 결과 반환
```

## 핵심 정리

| 요소 | 역할 |
|------|------|
| `@EnableCaching` | 캐시 인프라 스위치 ON |
| `spring.cache.type: redis` | 캐시 저장소를 Redis로 지정 |
| `spring-boot-starter-data-redis` | Redis 연결 라이브러리 제공 |
| `spring-boot-starter-cache` | 캐시 추상화 라이브러리 제공 |

이 4가지가 조합되어 **어노테이션만 붙이면 Redis 캐싱이 동작**하는 구조가 완성된다.

---

## @Cacheable의 key = "#id" 란?

```java
@Cacheable(value = "users", key = "#id")
public User findById(Long id) { ... }
```

### `value = "users"` — 캐시 이름 (그룹)

Redis에 저장될 때 Key의 **접두사(prefix)** 가 된다. 논리적으로 캐시를 그룹핑하는 역할이다.

### `key = "#id"` — 캐시 키 (SpEL 표현식)

`#`은 **SpEL(Spring Expression Language)** 문법으로, 메서드 파라미터를 참조한다.

| 표현식 | 의미 |
|--------|------|
| `#id` | 메서드 파라미터 `id`의 값 |
| `#user.id` | 파라미터 `user` 객체의 `id` 필드 |
| `#p0` | 첫 번째 파라미터 (인덱스 기반) |
| `#root.methodName` | 메서드 이름 |

### 실제 Redis에 저장되는 Key

`value`와 `key`가 조합되어 Redis Key가 만들어진다. **`::` 구분자는 실제로 Redis에 그대로 저장된다.**

```
value::key
  ↓
users::1      ← findById(1) 호출 시
users::2      ← findById(2) 호출 시
users::100    ← findById(100) 호출 시
```

Redis CLI로 확인하면 실제로 이렇게 보인다:

```bash
redis> KEYS users*
1) "users::1"
2) "users::2"
3) "users::100"
```

`::` 는 Spring의 `RedisCacheManager`가 기본으로 사용하는 구분자이다. 이 구분자는 커스터마이징할 수 있지만 기본값이 `::`이므로 대부분의 Spring + Redis 프로젝트에서 이 형태로 저장된다.

### 다른 어노테이션에서의 key 사용

```java
// #user.id → 파라미터 객체의 필드 접근
@CachePut(value = "users", key = "#user.id")
public User update(User user) { ... }

// #id → 삭제할 캐시의 키 지정
@CacheEvict(value = "users", key = "#id")
public void delete(Long id) { ... }
```

### key를 생략하면?

```java
@Cacheable(value = "users")
public User findById(Long id) { ... }
```

파라미터 값 전체가 키로 사용된다. 파라미터가 하나면 그 값 자체, 여러 개면 `SimpleKey(param1, param2, ...)`로 조합된다. 명시적으로 `key`를 지정하는 것이 가독성과 의도 전달에 더 좋다.
