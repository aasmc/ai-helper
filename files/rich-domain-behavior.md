# Поведение и инварианты внутри агрегата

## Правило
Инварианты агрегата проверяются его собственными методами, а изменение состояния возможно только через них. Анемичная модель (данные с сеттерами и логика в сервисах) позволяет обойти правила из любого места (M. Fowler, Anemic Domain Model; E. Evans).

## ✅ Правильно
```java
public final class AuthorizationCode {
    private final ClientId clientId;
    private final Instant expiresAt;
    private final boolean redeemed;

    // RFC 6749, п. 4.1.2 и 4.1.3: код одноразовый, короткоживущий и выдан конкретному клиенту
    public AuthorizationCode redeem(ClientId requester, Instant now) {
        if (redeemed) {
            throw new InvalidGrantException("Код уже использован");
        }
        if (!clientId.equals(requester)) {
            throw new InvalidGrantException("Код выдан другому клиенту");
        }
        if (!now.isBefore(expiresAt)) {
            throw new InvalidGrantException("Срок действия кода истёк");
        }
        return new AuthorizationCode(clientId, expiresAt, true);
    }
}
```

## ❌ Неправильно
```java
public class AuthorizationCode {
    private String clientId;
    private Instant expiresAt;
    private boolean redeemed;
    // только геттеры и сеттеры
}

// проверки в сервисе — в другом сервисе их можно забыть
if (code.getExpiresAt().isAfter(Instant.now())) {
    code.setRedeemed(true);
    codes.save(code);
}
```
