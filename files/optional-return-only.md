# Optional только как тип возврата

## Правило
`Optional` используется только как тип возврата метода, у которого результата может не быть. Он не применяется для полей, параметров и элементов коллекций, не оборачивает коллекции, а метод с таким типом никогда не возвращает `null`. Значение извлекается через `orElseThrow`, `map` и `orElse`, но не через `get()` без проверки (Effective Java, Item 55).

## ✅ Правильно
```java
public Optional<Client> findClient(ClientId id) {
    return clientRepository.findById(id.value());
}

Client client = findClient(id)
        .orElseThrow(() -> new ClientNotFoundException(id));

String logo = findClient(id)
        .map(Client::logoUri)
        .orElse(DEFAULT_LOGO);
```

## ❌ Неправильно
```java
public class Client {
    private Optional<String> logoUri;                     // Optional как поле
    public void rename(Optional<String> name) { ... }     // Optional как параметр
}

public Optional<List<Consent>> findConsents(UserId id) { ... }  // нужно вернуть пустой список

public Optional<Client> findClient(ClientId id) {
    return null;                                          // нарушен смысл Optional
}

String name = findClient(id).get().name();                // get() без проверки
```
