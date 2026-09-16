# Transactional Outbox вместо dual write

## Правило
Изменение данных в БД и публикация события в Kafka не выполняются двумя независимыми операциями (dual write). Событие записывается в таблицу outbox в той же транзакции, что и бизнес-изменение, а отдельный relay (polling с `FOR UPDATE SKIP LOCKED` или CDC, например Debezium) публикует его в Kafka. Relay даёт at-least-once, поэтому потребители должны быть идемпотентны.

## ✅ Правильно
```java
@Transactional
public void changePhone(UserId userId, PhoneNumber phone) {
    User user = users.findById(userId.value()).orElseThrow();
    users.save(user.changePhone(phone));
    outbox.save(OutboxRecord.of(
            "user-events",
            userId.value(),                               // ключ сообщения
            new PhoneChanged(userId.value())));
    // данные и событие фиксируются атомарно
}
```

## ❌ Неправильно
```java
@Transactional
public void changePhone(UserId userId, PhoneNumber phone) {
    User user = users.findById(userId.value()).orElseThrow();
    users.save(user.changePhone(phone));
    kafkaTemplate.send("user-events", userId.value(), new PhoneChanged(userId.value()));
    // откат транзакции → событие о несуществующем изменении;
    // падение Kafka или процесса после commit → изменение без события
}
```
