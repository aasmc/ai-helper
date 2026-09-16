# Без флаговых аргументов

## Правило
Метод не принимает `boolean`-параметр, переключающий его поведение: такой метод делает две разные вещи, а вызов `issue(request, true, false)` нечитаем. Вместо флага объявляются отдельные методы с говорящими именами или используется `enum` (R. Martin, «Clean Code»).

## ✅ Правильно
```java
public TokenResponse issueAccessToken(TokenRequest request) { ... }

public TokenResponse issueAccessAndRefreshTokens(TokenRequest request) { ... }

tokenService.issueAccessAndRefreshTokens(request);
```

## ❌ Неправильно
```java
public TokenResponse issue(TokenRequest request, boolean withRefresh, boolean skipConsent) {
    if (withRefresh) { ... }
    if (!skipConsent) { ... }
    ...
}

tokenService.issue(request, true, false);   // что означают true и false?
```
