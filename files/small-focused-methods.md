# Короткие методы с одной задачей

## Правило
Метод выполняет одно действие, и все его шаги находятся на одном уровне абстракции. Длинный метод разбивается на методы с говорящими именами, чтобы верхнеуровневый метод читался как описание сценария (R. Martin, «Clean Code»; K. Beck, Composed Method).

## ✅ Правильно
```java
public TokenResponse exchangeAuthorizationCode(TokenRequest request) {
    AuthenticatedClient client = authenticateClient(request);
    AuthorizationCode code = redeemCode(request.code(), client);
    verifyPkce(code, request.codeVerifier());
    return issueTokens(client, code);
}
```

## ❌ Неправильно
```java
public TokenResponse exchangeAuthorizationCode(HttpServletRequest request) {
    String header = request.getHeader("Authorization");
    String decoded = new String(Base64.getDecoder().decode(header.substring(6)));
    // ... 30 строк разбора и проверки клиента
    var rows = jdbcTemplate.queryForList("SELECT ... FROM authorization_code WHERE ...");
    // ... 40 строк проверки кода и PKCE
    // ... 50 строк сборки и подписи JWT
    // разные уровни абстракции перемешаны в одном методе
}
```
