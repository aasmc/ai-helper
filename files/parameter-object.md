# Объект-параметр

## Правило
Группа параметров, которые всегда передаются вместе и описывают одно понятие, объединяется в объект (`record`) с собственной валидацией. Длинные списки однотипных параметров легко перепутать (M. Fowler, «Refactoring»: Introduce Parameter Object).

## ✅ Правильно
```java
public record TimeRange(Instant from, Instant to) {
    public TimeRange {
        if (!from.isBefore(to)) {
            throw new IllegalArgumentException("from must be before to");
        }
    }
}

public record PageRequest(int page, int size) { ... }

public List<AuditEvent> findEvents(UserId userId, TimeRange range, PageRequest page) { ... }
```

## ❌ Неправильно
```java
public List<AuditEvent> findEvents(String userId, String clientId,
                                   Instant from, Instant to,
                                   int page, int size, boolean desc) { ... }

findEvents(userId, clientId, to, from, size, page, true);   // перепутано, но компилируется
```
