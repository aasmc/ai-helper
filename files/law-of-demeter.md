# Закон Деметры

## Правило
Метод обращается только к своему объекту, своим полям, параметрам и созданным им объектам, но не «ходит» по цепочке чужих внутренних структур (`a.getB().getC().doX()`). Нужное действие делегируется ближайшему объекту. Fluent API (builder, Stream) нарушением не является: там каждый вызов возвращает тот же объект или значение.

## ✅ Правильно
```java
if (!client.allowsRedirectTo(redirectUri)) {
    throw new InvalidRedirectUriException(redirectUri);
}

// внутри Client
public boolean allowsRedirectTo(RedirectUri uri) {
    return redirectUris.contains(uri);
}
```

## ❌ Неправильно
```java
if (!client.getSettings().getRedirectPolicy().getAllowedUris().contains(redirectUri)) {
    throw new InvalidRedirectUriException(redirectUri);
}
// вызывающий код знает внутреннее устройство Client, его настроек и политики
```
