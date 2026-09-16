# Атомарные составные действия

## Правило
Составные операции «проверить-затем-действовать» и «прочитать-изменить-записать» выполняются атомарно: через `ConcurrentHashMap.compute*`/`merge`/`putIfAbsent` или классы `Atomic*`. Потокобезопасная коллекция не делает атомарной последовательность вызовов, а `volatile` не делает атомарным `++`. Инварианты, общие для нескольких экземпляров сервиса, обеспечиваются в БД (уникальные ограничения, `INSERT ... ON CONFLICT`, `SELECT ... FOR UPDATE`), а не в памяти (Java Concurrency in Practice, гл. 2, 5).

## ✅ Правильно
```java
@Component
class LoginFailureCounter {
    private final ConcurrentMap<String, Integer> failures = new ConcurrentHashMap<>();
    private final AtomicLong total = new AtomicLong();

    int registerFailure(String login) {
        total.incrementAndGet();
        return failures.merge(login, 1, Integer::sum);   // атомарно
    }
}
```

## ❌ Неправильно
```java
@Component
class LoginFailureCounter {
    private final Map<String, Integer> failures = new ConcurrentHashMap<>();
    private volatile long total;

    int registerFailure(String login) {
        total++;                                          // гонка: ++ не атомарен
        Integer current = failures.get(login);            // check
        int next = current == null ? 1 : current + 1;
        failures.put(login, next);                        // then act — потерянные обновления
        return next;
    }
}
```
