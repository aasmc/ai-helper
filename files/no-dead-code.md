# Без мёртвого кода

## Правило
Неиспользуемые классы, методы, параметры и переменные удаляются. Закомментированный код не хранится: история остаётся в Git. Временные feature-флаги удаляются после завершения переключения.

## ✅ Правильно
```java
public TokenResponse issue(TokenRequest request) {
    var client = clientAuthentication.authenticate(request);
    return tokenIssuer.issue(client, request);
}
```

## ❌ Неправильно
```java
public TokenResponse issue(TokenRequest request) {
    var client = clientAuthentication.authenticate(request);
    // var legacy = legacyIssuer.issue(request);
    // if (legacy != null) return legacy;
    if (false) {
        auditOld(request);                         // недостижимый код
    }
    return tokenIssuer.issue(client, request);
}

private String formatOldStyle(Token token) { ... } // нигде не вызывается
```
