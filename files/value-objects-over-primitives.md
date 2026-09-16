# Value objects вместо примитивов

## Правило
Доменные значения (идентификаторы, URI, номера телефонов, scope) представляются отдельными неизменяемыми типами (`record`) с валидацией в конструкторе, а не голыми `String`/`long` (запах Primitive Obsession). Компилятор перестаёт пропускать перепутанные аргументы, а проверка выполняется один раз при создании.

## ✅ Правильно
```java
public record RedirectUri(URI value) {
    public RedirectUri {
        Objects.requireNonNull(value, "value");
        if (!value.isAbsolute()) {                        // RFC 6749, п. 3.1.2
            throw new IllegalArgumentException("redirect_uri должен быть абсолютным URI");
        }
        if (value.getRawFragment() != null) {
            throw new IllegalArgumentException("redirect_uri не должен содержать фрагмент");
        }
    }
}

public record AuthorizationRequest(
        ClientId clientId,
        RedirectUri redirectUri,
        ScopeSet scopes,
        @Nullable State state) { }
```

## ❌ Неправильно
```java
public AuthorizationCode authorize(String clientId, String redirectUri, String scope, String state) {
    // аргументы легко перепутать местами, проверки разбросаны по коду
}

authorize(redirectUri, clientId, state, scope);   // компилируется
```
