# @Transactional работает через прокси

## Правило
`@Transactional` в режиме по умолчанию применяется Spring-прокси, поэтому действует только при вызове метода извне бина. Вызов через `this` (self-invocation) транзакцию не открывает, а `private`-методы прокси не перехватывает. Транзакционный метод выносится в отдельный бин и вызывается через его ссылку.

## ✅ Правильно
```java
@Service
class ConsentBatchService {
    private final ConsentWriter writer;

    ConsentBatchService(ConsentWriter writer) {
        this.writer = writer;
    }

    void grantAll(List<ConsentRequest> requests) {
        requests.forEach(writer::grant);      // вызов через прокси: у каждого согласия своя транзакция
    }
}

@Service
class ConsentWriter {
    @Transactional
    public void grant(ConsentRequest request) { ... }
}
```

## ❌ Неправильно
```java
@Service
class ConsentBatchService {
    void grantAll(List<ConsentRequest> requests) {
        requests.forEach(this::grant);        // self-invocation: транзакция не открывается
    }

    @Transactional
    public void grant(ConsentRequest request) { ... }

    @Transactional
    private void revoke(ConsentId id) { ... } // private-метод прокси не перехватывает
}
```
