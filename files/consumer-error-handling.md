# Обработка ошибок consumer: ретраи и DLT

## Правило
Ошибки обработки сообщений обрабатываются `DefaultErrorHandler` с ограниченным числом повторов с паузой, после чего сообщение отправляется в dead letter topic через `DeadLetterPublishingRecoverer`. Неповторяемые ошибки (невалидное событие) исключаются из ретраев. Ошибки десериализации перехватываются `ErrorHandlingDeserializer`. Бесконечный цикл повторов в listener запрещён: «ядовитое» сообщение блокирует партицию. Без настройки `DefaultErrorHandler` делает 10 попыток без паузы, после чего только логирует ошибку.

## ✅ Правильно
```java
@Bean
DefaultErrorHandler kafkaErrorHandler(KafkaOperations<?, ?> template) {
    var recoverer = new DeadLetterPublishingRecoverer(template);
    var handler = new DefaultErrorHandler(recoverer, new FixedBackOff(1_000L, 3));
    handler.addNotRetryableExceptions(InvalidEventException.class);
    return handler;       // Spring Boot подключает бин CommonErrorHandler к контейнерам listener
}
```
```yaml
spring:
  kafka:
    consumer:
      value-deserializer: org.springframework.kafka.support.serializer.ErrorHandlingDeserializer
      properties:
        spring.deserializer.value.delegate.class: <класс десериализатора событий>
```

## ❌ Неправильно
```java
@KafkaListener(topics = "user-events")
void on(UserEvent event) {
    while (true) {
        try {
            handle(event);
            return;
        } catch (Exception e) {
            log.warn("Повтор обработки", e);   // «ядовитое» сообщение блокирует партицию навсегда
        }
    }
}
```
