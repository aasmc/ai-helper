# Без временной связанности

## Правило
Объект полностью готов к работе сразу после создания. Обязательные зависимости и состояние передаются в конструктор, а не устанавливаются последовательностью `set...()` и `init()`, которую нужно вызвать в правильном порядке. В Spring обязательное состояние формируется в конструкторе, а не в `@PostConstruct`.

## ✅ Правильно
```java
public final class JwsTokenSigner implements TokenSigner {
    private final PrivateKey key;
    private final String keyId;

    public JwsTokenSigner(PrivateKey key, String keyId) {
        this.key = Objects.requireNonNull(key, "key");
        this.keyId = Objects.requireNonNull(keyId, "keyId");
    }

    @Override
    public SignedToken sign(TokenClaims claims) { ... }
}
```

## ❌ Неправильно
```java
public class JwsTokenSigner implements TokenSigner {
    private PrivateKey key;
    private String keyId;
    private Signature signature;

    public void setKey(PrivateKey key) { this.key = key; }
    public void setKeyId(String keyId) { this.keyId = keyId; }
    public void init() { signature = ...; }        // обязательно вызвать после сеттеров

    @Override
    public SignedToken sign(TokenClaims claims) {
        return new SignedToken(signature...);      // NPE, если init() забыли вызвать
    }
}
```
