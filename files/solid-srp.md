# SOLID: принцип единственной ответственности (SRP)

## Правило
У класса одна причина для изменения: он отвечает за одну задачу одного актора. Валидация, хранение, уведомления, форматирование отчётов и интеграции разносятся по разным классам (R. Martin).

## ✅ Правильно
```java
@Service
class ClientRegistrationService {                 // только сценарий регистрации
    private final ClientRepository clients;
    private final ClientSecretGenerator secrets;
    private final ClientRegistrationNotifier notifier;

    RegisteredClient register(NewClient newClient) {
        var secret = secrets.generate();
        var client = clients.save(Client.register(newClient, secret.hash()));
        notifier.clientRegistered(client);
        return new RegisteredClient(client.id(), secret.plainText());
    }
}
```

## ❌ Неправильно
```java
@Service
class ClientService {
    RegisteredClient register(NewClient c) { ... }
    boolean validateRedirectUri(String uri) { ... }   // правила валидации
    String hashSecret(String secret) { ... }          // криптография
    void sendEmailToOwner(Client c) { ... }           // уведомления
    byte[] buildMonthlyPdfReport() { ... }            // отчётность
    void syncWithPartnerCatalog() { ... }             // интеграция
}
```
