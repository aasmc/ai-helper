# Сравнение секретов за постоянное время

## Правило
Секретные значения (хэши токенов, подписи, HMAC) сравниваются через `MessageDigest.isEqual`, время работы которого не зависит от содержимого. `String.equals` и `Arrays.equals` завершаются на первом несовпадении, что открывает timing-атаку. Пароли и `client_secret` хранятся в виде хэша и проверяются через `PasswordEncoder.matches`.

## ✅ Правильно
```java
boolean refreshTokenMatches(String presentedToken, byte[] storedSha256) {
    byte[] presentedSha256 = sha256(presentedToken.getBytes(StandardCharsets.UTF_8));
    return MessageDigest.isEqual(presentedSha256, storedSha256);   // одинаковая длина, постоянное время
}

boolean clientSecretMatches(String presentedSecret, Client client) {
    return passwordEncoder.matches(presentedSecret, client.secretHash());
}
```

## ❌ Неправильно
```java
boolean refreshTokenMatches(String presentedToken, String storedToken) {
    return presentedToken.equals(storedToken);        // ранний выход раскрывает совпадающий префикс
}

boolean signatureValid(byte[] expected, byte[] actual) {
    return Arrays.equals(expected, actual);           // то же самое для массивов
}
```
