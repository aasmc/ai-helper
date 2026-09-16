# java.time и инжектируемый Clock

## Правило
Время представляется типами `java.time`: моменты — `Instant`, длительности — `Duration`; `Date`, `Calendar` и `SimpleDateFormat` не используются. Текущее время получается только из инжектируемого `Clock` (`Instant.now(clock)`), чтобы логику истечения токенов и кодов можно было детерминированно протестировать. В PostgreSQL моменты хранятся в `timestamptz`.

## ✅ Правильно
```java
@Configuration
class TimeConfig {
    @Bean
    Clock clock() {
        return Clock.systemUTC();
    }
}

@Service
class AuthorizationCodeValidator {
    private final Clock clock;

    AuthorizationCodeValidator(Clock clock) {
        this.clock = clock;
    }

    boolean isExpired(AuthorizationCode code) {
        return !Instant.now(clock).isBefore(code.expiresAt());
    }
}

// в тесте
var clock = Clock.fixed(Instant.parse("2026-01-01T00:00:00Z"), ZoneOffset.UTC);
```

## ❌ Неправильно
```java
boolean isExpired(AuthorizationCode code) {
    return new Date().after(code.getExpiresAt());          // устаревший API, нельзя подменить время
}

long expiresAt = System.currentTimeMillis() + 600000;      // миллисекунды в long без типа
LocalDateTime issuedAt = LocalDateTime.now();              // момент без часового пояса
```
