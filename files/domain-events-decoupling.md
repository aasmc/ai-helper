# Развязка внутри сервиса через события

## Правило
Побочные реакции на бизнес-событие (уведомления, аудит, метрики) отделяются от основного сценария публикацией события через `ApplicationEventPublisher`. Реакции, которые должны выполняться только после успешной фиксации, оформляются `@TransactionalEventListener` (по умолчанию фаза `AFTER_COMMIT`). Если такому слушателю нужна своя транзакция, используется `@Transactional(propagation = Propagation.REQUIRES_NEW)`. Для гарантированной доставки между сервисами применяется outbox.

## ✅ Правильно
```java
@Service
class UserRegistrationService {
    private final UserRepository users;
    private final ApplicationEventPublisher events;

    @Transactional
    public void register(NewUser newUser) {
        var user = users.save(User.register(newUser));
        events.publishEvent(new UserRegistered(user.id()));
    }
}

@Component
class WelcomeNotificationListener {
    @TransactionalEventListener      // выполнится только после commit регистрации
    void on(UserRegistered event) {
        notifications.sendWelcome(event.userId());
    }
}
```

## ❌ Неправильно
```java
@Service
class UserRegistrationService {
    private final NotificationService notifications;
    private final AuditService audit;
    private final AnalyticsService analytics;
    private final MarketingService marketing;       // каждая новая реакция — правка сценария

    @Transactional
    public void register(NewUser newUser) {
        var user = users.save(User.register(newUser));
        notifications.sendWelcome(user.id());       // уйдёт даже при откате
        audit.log(user);
        analytics.track(user);
        marketing.subscribe(user);
    }
}
```
