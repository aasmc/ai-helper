# try-with-resources для AutoCloseable

## Правило
Любой ресурс, реализующий `AutoCloseable` (потоки ввода-вывода, `Stream`, открытый поверх курсора БД, `ExecutorService`), закрывается через try-with-resources. `finally` с ручным `close()` не используется: он теряет исключения и легко пишется с ошибкой (Effective Java, Item 9).

## ✅ Правильно
```java
// Stream из JdbcClient держит соединение с БД, пока не будет закрыт
try (Stream<Long> expiredIds = jdbcClient
        .sql("SELECT id FROM refresh_token WHERE expires_at < :now")
        .param("now", OffsetDateTime.now(clock))
        .query(Long.class)
        .stream()) {
    expiredIds.forEach(cleanup::remove);
}

try (InputStream in = Files.newInputStream(keyPath)) {
    return keyLoader.load(in);
}
```

## ❌ Неправильно
```java
jdbcClient.sql("SELECT id FROM refresh_token WHERE expires_at < :now")
        .param("now", OffsetDateTime.now(clock))
        .query(Long.class)
        .stream()
        .forEach(cleanup::remove);          // стрим не закрыт — утечка соединения

InputStream in = Files.newInputStream(keyPath);
return keyLoader.load(in);                  // поток не закрывается никогда
```
