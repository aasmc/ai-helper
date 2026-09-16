# Контракт equals и hashCode

## Правило
`equals` и `hashCode` переопределяются только вместе: равные объекты обязаны иметь равный `hashCode`. `equals` рефлексивен, симметричен, транзитивен и согласован. Для value objects предпочтителен `record`, где оба метода генерируются (Effective Java, Items 10–11).

## ✅ Правильно
```java
public final class ClientId {
    private final String value;

    public ClientId(String value) { this.value = Objects.requireNonNull(value); }

    @Override
    public boolean equals(Object o) {
        return o instanceof ClientId other && value.equals(other.value);
    }

    @Override
    public int hashCode() {
        return value.hashCode();
    }
}

// ещё проще
public record ClientId(String value) {}
```

## ❌ Неправильно
```java
public final class ClientId {
    private final String value;

    @Override
    public boolean equals(Object o) {
        return o instanceof ClientId other && value.equals(other.value);
    }
    // hashCode не переопределён
}

var ids = new HashSet<>(List.of(new ClientId("app"), new ClientId("app")));
ids.size();   // 2: HashSet/HashMap работают некорректно
```
