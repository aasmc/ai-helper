# DTO на границах сервиса

## Правило
REST-контроллеры принимают и возвращают отдельные DTO (`record`), а не доменные агрегаты или сущности хранения. Входные DTO проверяются через Jakarta Validation и `@Valid`. Это защищает от mass assignment, утечки внутренних полей (хэшей секретов, служебных флагов) и связывания API со схемой БД.

## ✅ Правильно
```java
public record CreateClientRequest(
        @NotBlank @Size(max = 100) String name,
        @NotEmpty List<@NotNull URI> redirectUris) {
}

public record ClientResponse(String clientId, String name) {
    static ClientResponse from(Client client) {
        return new ClientResponse(client.id().value(), client.name());
    }
}

@PostMapping("/clients")
ResponseEntity<ClientResponse> create(@Valid @RequestBody CreateClientRequest request) {
    Client client = registration.register(request.name(), request.redirectUris());
    return ResponseEntity.status(HttpStatus.CREATED).body(ClientResponse.from(client));
}
```

## ❌ Неправильно
```java
@PostMapping("/clients")
Client create(@RequestBody Client client) {    // клиент API может задать любое поле сущности
    return clientRepository.save(client);      // в ответ уходят clientSecretHash и служебные поля
}
```
