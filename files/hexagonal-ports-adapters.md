# Гексагональная архитектура: порты и адаптеры

## Правило
Прикладное ядро взаимодействует с внешним миром только через порты — интерфейсы, объявленные в ядре в его терминах. Реализации портов (Kafka, HTTP-клиенты, JDBC) являются адаптерами и находятся во внешнем слое. Входящие адаптеры (REST-контроллеры, Kafka listeners) вызывают сценарии ядра (A. Cockburn).

## ✅ Правильно
```java
// application: порт
public interface UserEventPublisher {
    void publish(UserEvent event);
}

// application: сценарий
@Service
class BlockUserUseCase {
    private final UserEventPublisher events;
    ...
}

// adapter.kafka: реализация порта
@Component
class KafkaUserEventPublisher implements UserEventPublisher {
    private final KafkaTemplate<String, UserEvent> kafka;

    @Override
    public void publish(UserEvent event) {
        kafka.send("user-events", event.userId(), event);
    }
}
```

## ❌ Неправильно
```java
@Service
class BlockUserUseCase {
    private final KafkaTemplate<String, UserEvent> kafka;   // ядро зависит от Kafka

    void block(UserId userId) {
        ...
        kafka.send(new ProducerRecord<>("user-events", userId.value(), new UserBlocked(userId.value())));
    }
}
```
