# Идемпотентный consumer

## Правило
Kafka гарантирует доставку at-least-once, поэтому обработчик сообщений идемпотентен: повторная доставка того же события не меняет результат. Для этого фиксируется идентификатор обработанного события (уникальное ограничение) в той же транзакции, что и бизнес-изменение. `enable.idempotence` на producer защищает только от дублей при ретраях отправки, а не от повторной обработки на consumer.

## ✅ Правильно
```java
@KafkaListener(topics = "user-events", groupId = "consent-service")
@Transactional
public void on(UserDeleted event) {
    int inserted = jdbcClient.sql("""
            INSERT INTO processed_event (event_id, processed_at)
            VALUES (:eventId, now())
            ON CONFLICT (event_id) DO NOTHING
            """)
            .param("eventId", event.eventId())
            .update();
    if (inserted == 0) {
        return;                                   // дубликат: событие уже обработано
    }
    consentService.revokeAllForUser(event.userId());
}
```

## ❌ Неправильно
```java
@KafkaListener(topics = "user-events", groupId = "notification-service")
public void on(UserRegistered event) {
    smsClient.sendWelcome(event.phone());         // при повторной доставке SMS уйдёт повторно
    statistics.incrementRegistrations();          // счётчик задвоится
}
```
