# Неизменяемость по умолчанию

## Правило
Классы проектируются неизменяемыми: все поля `private final`, сеттеров нет, «изменение» возвращает новый объект, изменяемые компоненты копируются. Неизменяемый объект потокобезопасен без синхронизации (Effective Java, Item 17).

## ✅ Правильно
```java
public final class Consent {
    private final String clientId;
    private final Set<String> scopes;

    public Consent(String clientId, Set<String> scopes) {
        this.clientId = Objects.requireNonNull(clientId, "clientId");
        this.scopes = Set.copyOf(scopes);
    }

    public Consent withScope(String scope) {
        var updated = new HashSet<>(scopes);
        updated.add(scope);
        return new Consent(clientId, updated);
    }

    public Set<String> scopes() { return scopes; }   // Set.copyOf уже неизменяем
}
```

## ❌ Неправильно
```java
public class Consent {
    private String clientId;
    private Set<String> scopes;                      // хранится внешняя изменяемая ссылка

    public void setClientId(String clientId) { this.clientId = clientId; }
    public void setScopes(Set<String> scopes) { this.scopes = scopes; }
    public Set<String> getScopes() { return scopes; } // вызывающий код может изменить состояние
}
```
