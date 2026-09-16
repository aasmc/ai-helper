# Оптимистическая блокировка через @Version

## Правило
Агрегаты, которые могут изменяться конкурентно, содержат поле `@Version`. При конфликте Spring Data JDBC бросает `OptimisticLockingFailureException`, и код явно обрабатывает его (повтор операции или ошибка клиенту). Схема «прочитать-изменить-сохранить» без версии приводит к потерянным обновлениям.

## ✅ Правильно
```java
@Table("client")
class Client {
    @Id private final String id;
    @Version private final Long version;   // null — новая сущность, далее увеличивается при каждом save
    private final String secretHash;
    // ...
}

void rotateSecret(ClientId clientId, String newHash) {
    Client client = clients.findById(clientId.value()).orElseThrow();
    try {
        clients.save(client.withSecretHash(newHash));
    } catch (OptimisticLockingFailureException e) {
        throw new ConcurrentClientUpdateException(clientId, e);
    }
}
```

## ❌ Неправильно
```java
@Table("client")
class Client {
    @Id private String id;
    private String secretHash;          // версии нет
}

// два администратора одновременно меняют клиента — изменения первого молча теряются
Client client = clients.findById(id).orElseThrow();
client.setRedirectUris(newUris);
clients.save(client);
```
