# Статические фабричные методы

## Правило
Для создания объектов предпочтительны статические фабрики с говорящими именами: у них есть имя, они могут кэшировать экземпляры, возвращать подтип и проверять данные. Используются общепринятые имена: `of`, `from`, `valueOf`, `parse`, `getInstance`, `newInstance`, `create` (Effective Java, Item 1).

## ✅ Правильно
```java
public final class ScopeSet {
    private static final ScopeSet EMPTY = new ScopeSet(Set.of());

    private ScopeSet(Set<Scope> values) { ... }

    public static ScopeSet empty() { return EMPTY; }                    // кэшированный экземпляр

    public static ScopeSet of(Scope... scopes) { ... }

    public static ScopeSet parse(String raw) { ... }                    // "openid profile"
}

var token = OpaqueToken.newAccessToken(random);
var refresh = OpaqueToken.newRefreshToken(random);
```

## ❌ Неправильно
```java
public final class OpaqueToken {
    public OpaqueToken(String value, boolean refresh) { ... }
    public OpaqueToken(String value, Instant expiresAt) { ... }
}

new OpaqueToken(value, true);   // смысл аргумента не ясен без чтения конструктора
```
