# SOLID: принцип открытости/закрытости (OCP)

## Правило
Новое поведение добавляется новой реализацией абстракции, а не правкой существующего `if`/`switch`. В Spring это достигается внедрением всех реализаций интерфейса (`List<T>`) и выбором нужной по ключу (B. Meyer, R. Martin).

## ✅ Правильно
```java
interface ClientAuthenticator {
    ClientAuthMethod method();                     // client_secret_basic, client_secret_post, ...
    AuthenticatedClient authenticate(TokenRequest request);
}

@Component
class ClientAuthentication {
    private final Map<ClientAuthMethod, ClientAuthenticator> byMethod;

    ClientAuthentication(List<ClientAuthenticator> authenticators) {
        this.byMethod = authenticators.stream()
                .collect(Collectors.toUnmodifiableMap(ClientAuthenticator::method, Function.identity()));
    }

    AuthenticatedClient authenticate(ClientAuthMethod method, TokenRequest request) {
        var authenticator = byMethod.get(method);
        if (authenticator == null) {
            throw new UnsupportedClientAuthMethodException(method);
        }
        return authenticator.authenticate(request);
    }
}
// новый метод (например, private_key_jwt) — новый @Component, существующий код не меняется
```

## ❌ Неправильно
```java
AuthenticatedClient authenticate(String method, TokenRequest request) {
    if ("client_secret_basic".equals(method)) { ... }
    else if ("client_secret_post".equals(method)) { ... }
    else if ("private_key_jwt".equals(method)) { ... }   // каждый новый метод — правка этого класса
    throw new IllegalArgumentException(method);
}
```
