# GRASP: информационный эксперт

## Правило
Ответственность назначается классу, у которого есть данные для её выполнения. Вычисления над данными объекта размещаются в самом объекте, а не в сервисе, который извлекает эти данные через геттеры (C. Larman).

## ✅ Правильно
```java
public record ScopeSet(Set<Scope> values) {
    public ScopeSet {
        values = Set.copyOf(values);
    }

    public boolean covers(ScopeSet requested) {
        return values.containsAll(requested.values);
    }

    public ScopeSet intersect(ScopeSet other) {
        var result = new HashSet<>(values);
        result.retainAll(other.values);
        return new ScopeSet(result);
    }
}

boolean allowed = client.allowedScopes().covers(requestedScopes);
```

## ❌ Неправильно
```java
@Service
class ScopeService {
    boolean covers(Set<String> allowed, Set<String> requested) {
        for (String scope : requested) {
            if (!allowed.contains(scope)) return false;
        }
        return true;
    }

    Set<String> intersect(Set<String> a, Set<String> b) { ... }
    // логика отделена от данных и дублируется в других сервисах
}
```
