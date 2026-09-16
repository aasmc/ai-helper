# Record для носителей данных

## Правило
DTO, события и value objects объявляются как `record`. Инварианты проверяются в компактном конструкторе, коллекции копируются (record неизменяем только поверхностно). `toString()` record выводит все компоненты, поэтому для record с секретами он переопределяется.

## ✅ Правильно
```java
public record TokenIssuedEvent(String userId, String clientId, Set<String> scopes, Instant issuedAt) {
    public TokenIssuedEvent {
        Objects.requireNonNull(userId, "userId");
        Objects.requireNonNull(clientId, "clientId");
        Objects.requireNonNull(issuedAt, "issuedAt");
        scopes = Set.copyOf(scopes);
    }
}

public record ClientCredentials(String clientId, String clientSecret) {
    @Override
    public String toString() {
        return "ClientCredentials[clientId=" + clientId + ", clientSecret=***]";
    }
}
```

## ❌ Неправильно
```java
public class TokenIssuedEvent {                    // шаблонный код, изменяемость, нет hashCode
    private String userId;
    private List<String> scopes;
    public void setUserId(String userId) { this.userId = userId; }
    public List<String> getScopes() { return scopes; }
    @Override public boolean equals(Object o) { /* ... */ }
}

public record ClientCredentials(String clientId, String clientSecret) {}
// log.info("{}", credentials) выведет clientSecret в лог
```
