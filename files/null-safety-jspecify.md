# Явная nullability через JSpecify

## Правило
Nullability объявляется явно с помощью JSpecify, как в Spring Framework 7: пакет помечается `@NullMarked` (все типы по умолчанию non-null), а значения, которые могут отсутствовать, помечаются `org.jspecify.annotations.Nullable`. Устаревшие `org.springframework.lang.Nullable` и `javax.annotation.Nullable` не используются. Для проверки при сборке применяется статический анализатор (например, NullAway).

## ✅ Правильно
```java
// package-info.java
@NullMarked
package com.example.auth.authorization;

import org.jspecify.annotations.NullMarked;
```
```java
import org.jspecify.annotations.Nullable;

public final class AuthorizationResponses {
    // state в OAuth 2.0 необязателен, и это видно из сигнатуры
    public URI success(RedirectUri redirectUri, String code, @Nullable String state) {
        var builder = UriComponentsBuilder.fromUri(redirectUri.value()).queryParam("code", code);
        if (state != null) {
            builder.queryParam("state", state);
        }
        return builder.encode().build().toUri();
    }
}
```

## ❌ Неправильно
```java
import org.springframework.lang.Nullable;          // устаревшая аннотация

public URI success(RedirectUri redirectUri, String code, String state) {
    // из сигнатуры не видно, что state может быть null
    if (state.isBlank()) { ... }                    // NPE, если state не передан
}
```
