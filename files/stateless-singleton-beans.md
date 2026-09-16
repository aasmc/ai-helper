# Синглтон-бины без изменяемого состояния

## Правило
Spring-бины со scope `singleton` (по умолчанию) одновременно используются всеми потоками, поэтому не хранят изменяемое состояние запроса в полях. Данные запроса передаются через параметры и локальные переменные. Объект без состояния всегда потокобезопасен (Java Concurrency in Practice, гл. 2).

## ✅ Правильно
```java
@Service
class TokenIssuer {
    private final TokenSigner signer;                     // неизменяемая зависимость
    private static final DateTimeFormatter FORMAT =
            DateTimeFormatter.ISO_INSTANT;                // потокобезопасен

    TokenIssuer(TokenSigner signer) {
        this.signer = signer;
    }

    AccessToken issue(TokenRequest request) {
        var claims = Claims.from(request);                // локальная переменная
        return signer.sign(claims);
    }
}
```

## ❌ Неправильно
```java
@Service
class TokenIssuer {
    private TokenRequest currentRequest;                  // общее для всех потоков
    private final SimpleDateFormat format =
            new SimpleDateFormat("yyyy-MM-dd");           // не потокобезопасен

    AccessToken issue(TokenRequest request) {
        this.currentRequest = request;                    // другой поток перезапишет значение
        return signer.sign(Claims.from(currentRequest));
    }
}
```
