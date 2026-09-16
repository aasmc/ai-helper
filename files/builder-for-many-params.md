# Builder при большом числе параметров

## Правило
Если у конструктора или фабрики больше нескольких параметров, особенно необязательных, используется Builder: вызов становится читаемым, а обязательные поля и инварианты проверяются в `build()`. Телескопические конструкторы и длинные списки `null` не используются. Для небольших record Builder не нужен (Effective Java, Item 2).

## ✅ Правильно
```java
IdTokenClaims claims = IdTokenClaims.builder()
        .issuer(issuer)
        .subject(subject)
        .audience(clientId)
        .issuedAt(now)
        .expiresAt(now.plus(ttl))
        .nonce(nonce)              // необязательный
        .authTime(authTime)        // необязательный
        .build();                  // проверка обязательных iss, sub, aud, exp, iat
```

## ❌ Неправильно
```java
IdTokenClaims claims = new IdTokenClaims(
        issuer, subject, clientId, now, now.plus(ttl),
        null, null, authTime, null, true);   // какой null за что отвечает?

public IdTokenClaims(String iss, String sub) { ... }
public IdTokenClaims(String iss, String sub, String aud) { ... }
public IdTokenClaims(String iss, String sub, String aud, Instant exp) { ... }   // телескоп
```
