# SecureRandom для секретных значений

## Правило
Токены, authorization code, `state`, `nonce`, `code_verifier` (PKCE), OTP и любые другие непредсказуемые значения генерируются только криптографически стойким `SecureRandom`. `Random`, `ThreadLocalRandom`, `Math.random()`, время и счётчики для этого непригодны. Экземпляр `SecureRandom` потокобезопасен и переиспользуется. Для `code_verifier` RFC 7636 рекомендует 32 случайных октета в base64url (43 символа).

## ✅ Правильно
```java
@Component
class OAuthRandomValues {
    private static final Base64.Encoder BASE64_URL = Base64.getUrlEncoder().withoutPadding();
    private final SecureRandom random = new SecureRandom();

    String newCodeVerifier() { return randomBase64Url(32); }

    String newState()        { return randomBase64Url(32); }

    private String randomBase64Url(int byteCount) {
        byte[] bytes = new byte[byteCount];
        random.nextBytes(bytes);
        return BASE64_URL.encodeToString(bytes);
    }
}
```

## ❌ Неправильно
```java
String state = String.valueOf(new Random().nextLong());                  // предсказуемо
String otp = String.format("%06d", ThreadLocalRandom.current().nextInt(1_000_000));
String code = Long.toHexString(System.nanoTime());                       // основано на времени
```
