# Внедрение зависимостей через конструктор

## Правило
Зависимости внедряются только через конструктор в `final`-поля. Если конструктор единственный, `@Autowired` не нужен. Field injection и setter injection для обязательных зависимостей не используются: они скрывают зависимости, мешают неизменяемости и тестированию без Spring. Слишком длинный конструктор сигнализирует о нарушении SRP.

## ✅ Правильно
```java
@Service
class ConsentService {
    private final ConsentRepository consents;
    private final Clock clock;

    ConsentService(ConsentRepository consents, Clock clock) {
        this.consents = consents;
        this.clock = clock;
    }
}

// в тесте без Spring
var service = new ConsentService(new InMemoryConsentRepository(), fixedClock);
```

## ❌ Неправильно
```java
@Service
class ConsentService {
    @Autowired
    private ConsentRepository consents;     // не final, скрытая зависимость

    @Autowired
    private Clock clock;                    // в тесте нужен Spring или рефлексия
}
```
