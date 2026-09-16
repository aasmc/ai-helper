# Нет удалённых вызовов внутри транзакции БД

## Правило
Внутри транзакции БД не выполняются HTTP-вызовы, отправка сообщений в Kafka и другие удалённые операции. Такой вызов удерживает соединение из пула на время сетевого ожидания и не откатывается вместе с транзакцией: сообщение может уйти, а данные — не зафиксироваться. Для гарантированной публикации используется outbox, для реакций после фиксации — `@TransactionalEventListener`.

## ✅ Правильно
```java
@Transactional
public void register(NewUser newUser) {
    var user = users.save(User.register(newUser));
    outbox.save(OutboxRecord.of("user-events", user.id(), new UserRegistered(user.id())));
    // публикацию в Kafka выполнит relay после фиксации транзакции
}
```

## ❌ Неправильно
```java
@Transactional
public void register(NewUser newUser) {
    var user = users.save(User.register(newUser));
    kafkaTemplate.send("user-events", user.id(), new UserRegistered(user.id()));
    // сообщение уйдёт, даже если транзакция затем откатится
    smsClient.sendWelcome(newUser.phone());
    // соединение с БД удерживается на время HTTP-вызова
}
```
