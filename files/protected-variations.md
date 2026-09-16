# GRASP: защищённые изменения

## Правило
Точки вероятных изменений (внешние провайдеры, алгоритмы, форматы, протоколы) скрываются за стабильным интерфейсом. Изменение или замена реализации не затрагивает код, который её использует (C. Larman).

## ✅ Правильно
```java
public interface OtpDelivery {
    void send(PhoneNumber phone, OtpMessage message);
}

@Component
class SmsGatewayOtpDelivery implements OtpDelivery {
    // формат запроса, авторизация и коды ответа конкретного провайдера — только здесь
}

@Service
class OtpChallengeService {
    private final OtpDelivery delivery;       // не знает о провайдере
}
```

## ❌ Неправильно
```java
@Service
class OtpChallengeService {
    void start(PhoneNumber phone, String code) {
        var body = Map.of("msisdn", phone.value(), "txt", "Код: " + code, "sndr", "ID");
        restClient.post().uri("/v2/sms/send").body(body).retrieve();   // детали провайдера в бизнес-логике
        if (providerName.equals("B")) { ... }                          // ветвления по провайдеру
    }
}
```
