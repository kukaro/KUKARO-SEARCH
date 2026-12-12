---
title: RedisTemplate<String, Object> 제네릭 타입 의미
tags: [redis, spring, java, generic]
created: 2026-12-12
updated: 2026-12-12
---

# RedisTemplate<String, Object>의 의미

## 코드

```java
RedisTemplate<String, Object> template = new RedisTemplate<>();
```

## 제네릭 타입 파라미터

`RedisTemplate<K, V>`는 두 개의 제네릭 타입을 받는다.

| 파라미터 | 위치 | 이 코드에서의 타입 | 의미 |
|---------|------|------------------|------|
| `K` | 첫 번째 | `String` | Redis **Key**의 Java 타입 |
| `V` | 두 번째 | `Object` | Redis **Value**의 Java 타입 |

즉, **"Key는 String으로, Value는 Object(어떤 객체든)로 다루겠다"** 는 선언이다.

## 왜 Key는 String인가?

Redis의 Key는 본질적으로 문자열이다. `user:1`, `Product`, `game:leaderboard` 등 사람이 읽을 수 있는 문자열을 Key로 쓰는 것이 관례이고 디버깅에도 유리하다.

## 왜 Value는 Object인가?

Value를 `Object`로 지정하면 어떤 타입이든 저장할 수 있다:

```java
// Product 객체 저장
template.opsForHash().put("Product", "1", new Product("1", "노트북", 1500000));

// User 객체 저장
template.opsForValue().set("user:1", new User(1L, "홍길동", "hong@test.com"));

// 단순 문자열 저장
template.opsForValue().set("greeting", "hello");
```

만약 `RedisTemplate<String, Product>`로 선언하면 `Product` 타입만 저장할 수 있어 범용성이 떨어진다.

## `<>` (다이아몬드 연산자)

```java
new RedisTemplate<>();  // Java 7+ 다이아몬드 연산자
```

`new RedisTemplate<String, Object>()`와 동일하다. 왼쪽의 타입 선언에서 이미 `<String, Object>`를 명시했기 때문에 오른쪽은 `<>`만 써도 컴파일러가 타입을 추론한다.

```java
// 이 두 줄은 완전히 같다
RedisTemplate<String, Object> template = new RedisTemplate<String, Object>();  // 명시적
RedisTemplate<String, Object> template = new RedisTemplate<>();                // 타입 추론
```

## 실제 동작 흐름

```
Java 객체 (Product, User 등)
    ↓ Serializer (GenericJackson2JsonRedisSerializer)
JSON 문자열 (바이트 배열)
    ↓ RedisTemplate
Redis 서버에 저장
```

`RedisTemplate`은 직접 객체를 Redis에 넣는 것이 아니라, 설정된 **Serializer**를 통해 직렬화한 뒤 저장한다. `Object` 타입으로 선언해도 실제 직렬화/역직렬화는 Serializer가 처리하므로 타입 안전성은 Serializer 설정에 의존한다.

---

## Serializer 설정 — Key/Value vs HashKey/HashValue

RedisTemplate에는 **4개의 Serializer**를 각각 설정할 수 있다.

```java
// 일반 Key-Value용
template.setKeySerializer(new StringRedisSerializer());
template.setValueSerializer(new GenericJackson2JsonRedisSerializer());

// Hash 전용
template.setHashKeySerializer(new StringRedisSerializer());
template.setHashValueSerializer(new GenericJackson2JsonRedisSerializer());
```

### 왜 Key/Value와 HashKey/HashValue가 따로 있는가?

Redis에는 **일반 Key-Value**와 **Hash** 두 가지 저장 방식이 있고, 각각 직렬화 대상이 다르다.

**일반 Key-Value** (`opsForValue()` 사용 시):

```
Redis Key          Redis Value
─────────          ───────────
"user:1"     →     {"id":1,"name":"홍길동"}
  ↑                    ↑
KeySerializer      ValueSerializer
```

**Hash** (`opsForHash()` 사용 시):

```
Redis Key       Hash Field       Hash Value
─────────       ──────────       ──────────
"Product"  →    "1"         →    {"id":"1","name":"노트북","price":1500000}
  ↑               ↑                  ↑
KeySerializer   HashKeySerializer  HashValueSerializer
```

Hash는 하나의 Redis Key 안에 여러 field-value 쌍이 들어가므로, field와 value 각각에 대한 Serializer가 별도로 필요하다.

### 이 프로젝트에서의 적용

```java
// ProductRepository에서 Hash 사용
template.opsForHash().put("Product", product.getId(), product);
//                         ↑ Key        ↑ HashKey       ↑ HashValue
//                    KeySerializer  HashKeySerializer  HashValueSerializer
//                    (String)       (String)           (JSON)
```

| Serializer | 적용 대상 | 이 프로젝트 설정 | 결과 |
|-----------|----------|----------------|------|
| `KeySerializer` | Redis Key (`"Product"`, `"user:1"`) | `StringRedisSerializer` | 사람이 읽을 수 있는 문자열 |
| `ValueSerializer` | 일반 Value | `GenericJackson2JsonRedisSerializer` | JSON 형태 |
| `HashKeySerializer` | Hash의 Field (`"1"`, `"2"`) | `StringRedisSerializer` | 사람이 읽을 수 있는 문자열 |
| `HashValueSerializer` | Hash의 Value (Product 객체 등) | `GenericJackson2JsonRedisSerializer` | JSON 형태 |

### 설정하지 않으면?

기본값은 `JdkSerializationRedisSerializer`로, 객체를 Java 바이너리로 직렬화한다. Redis CLI에서 보면 이렇게 된다:

```bash
# 기본 Serializer (읽을 수 없음)
"\xac\xed\x00\x05t\x00\x07Product"

# StringRedisSerializer + JSON Serializer (읽을 수 있음)
"Product" → {"id":"1","name":"노트북","price":1500000}
```

그래서 명시적으로 Serializer를 설정하는 것이 디버깅과 운영에 유리하다.

---

## Hash 조회 시 Key와 HashKey(Field) 둘 다 필요한가?

**그렇다.** Hash는 2단계 구조이므로 조회할 때도 항상 Redis Key + Field 두 개를 지정해야 한다.

```java
// 저장: Key("Product") + Field("1") + Value(product)
template.opsForHash().put("Product", "1", product);

// 단건 조회: Key("Product") + Field("1") → 둘 다 필요
Product p = (Product) template.opsForHash().get("Product", "1");

// 삭제: 마찬가지로 둘 다 필요
template.opsForHash().delete("Product", "1");
```

Redis CLI 명령어와 대응시키면:

```bash
HSET Product 1 '{"name":"노트북"}'   # put(key, field, value)
HGET Product 1                        # get(key, field)
HDEL Product 1                        # delete(key, field)
```

### Key만으로 전체 조회하는 경우

Field 없이 Key만 쓰면 해당 Hash의 **모든 항목**을 가져온다:

```java
// Key("Product")의 모든 Value 조회 — Field 불필요
List<Object> all = template.opsForHash().values("Product");

// Key("Product")의 모든 Field-Value 쌍 조회
Map<Object, Object> entries = template.opsForHash().entries("Product");
```

```bash
HVALS Product     # values(key) — 모든 Value
HGETALL Product   # entries(key) — 모든 Field + Value
```

### 일반 Key-Value와 비교

```java
// 일반 Key-Value: Key 하나만으로 조회
template.opsForValue().get("user:1");

// Hash: Key + Field 두 개로 조회
template.opsForHash().get("Product", "1");
```

이것이 Hash의 장점이자 특성이다. 하나의 Key 안에 여러 항목을 묶어 관리하므로 **관련 데이터를 그룹으로 다룰 수 있다.**
