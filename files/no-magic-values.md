# Без магических значений

## Правило
Числовые и строковые литералы с бизнес-смыслом заменяются именованными константами, `enum` или настройками `@ConfigurationProperties`. Имя объясняет смысл значения, а изменение делается в одном месте.

## ✅ Правильно
```java
private static final int MAX_FAILED_LOGIN_ATTEMPTS = 5;
private static final Duration AUTHORIZATION_CODE_TTL = Duration.ofMinutes(1);

if (attempts >= MAX_FAILED_LOGIN_ATTEMPTS) { ... }

Instant expiresAt = now.plus(AUTHORIZATION_CODE_TTL);

if (request.grantType() == GrantType.AUTHORIZATION_CODE) { ... }
```

## ❌ Неправильно
```java
if (attempts > 5) { ... }                        // 5 или больше? почему 5?

Instant expiresAt = now.plusSeconds(60);

if ("authorization_code".equals(grantType)) { ... }   // строка повторяется по всему коду
```
