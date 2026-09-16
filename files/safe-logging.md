# Безопасное логирование

## Правило
Логирование выполняется через SLF4J с параметрами `{}`, без конкатенации строк; исключение передаётся последним аргументом. В логи никогда не попадают access, refresh и ID-токены, authorization code, `client_secret`, пароли, OTP, `code_verifier`, заголовок `Authorization` и персональные данные (152-ФЗ). При необходимости используются внутренние идентификаторы или маскирование.

## ✅ Правильно
```java
log.info("Выданы токены: clientId={}, userId={}, scopes={}", clientId, userId, scopes);

log.warn("Отклонён запрос к /token: clientId={}, error={}", clientId, error, ex);

log.debug("Проверка OTP: userId={}, phone={}", userId, mask(phone));   // +7******4567
```

## ❌ Неправильно
```java
log.info("Выдан токен " + accessToken + " для " + phone);      // конкатенация, секрет, ПДн

log.debug("Заголовки запроса: {}", request.getHeader("Authorization"));

log.error("Ошибка: " + e.getMessage());                         // stack trace потерян
```
