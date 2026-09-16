# Осознанный выбор ключа сообщения

## Правило
Kafka гарантирует порядок только внутри партиции. События, порядок которых важен (все события одного пользователя, клиента, сессии), отправляются с одинаковым ключом: стандартный partitioner направляет одинаковые ключи в одну партицию, пока не изменится число партиций. Сообщения без ключа или со случайным ключом распределяются по партициям без гарантии порядка.

## ✅ Правильно
```java
void publish(UserEvent event) {
    kafkaTemplate.send("user-events", event.userId(), event);   // все события пользователя по порядку
}
```

## ❌ Неправильно
```java
void publish(UserEvent event) {
    kafkaTemplate.send("user-events", event);   // без ключа: UserBlocked может быть
                                                // обработан раньше UserRegistered
}

void publishWithRandomKey(UserEvent event) {
    kafkaTemplate.send("user-events", UUID.randomUUID().toString(), event);  // ключ бесполезен
}
```
