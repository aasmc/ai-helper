# Проверка параметров

## Правило
Публичные методы и конструкторы проверяют аргументы в самом начале и сразу бросают `NullPointerException`, `IllegalArgumentException` или `IndexOutOfBoundsException` с понятным сообщением (fail-fast). Некорректное значение не должно дойти до БД или глубины вызовов (Effective Java, Item 49).

## ✅ Правильно
```java
public AuthorizationCode issue(ClientId clientId, RedirectUri redirectUri, Duration ttl) {
    Objects.requireNonNull(clientId, "clientId");
    Objects.requireNonNull(redirectUri, "redirectUri");
    Objects.requireNonNull(ttl, "ttl");
    if (!ttl.isPositive()) {
        throw new IllegalArgumentException("ttl must be positive: " + ttl);
    }
    return AuthorizationCode.create(clientId, redirectUri, Instant.now(clock).plus(ttl));
}
```

## ❌ Неправильно
```java
public AuthorizationCode issue(ClientId clientId, RedirectUri redirectUri, Duration ttl) {
    var code = AuthorizationCode.create(clientId, redirectUri, Instant.now(clock).plus(ttl));
    codes.save(code);     // null или отрицательный ttl обнаружится позже: в БД или при обмене кода
    return code;
}
```
