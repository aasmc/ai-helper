# SOLID: принцип подстановки Лисков (LSP)

## Правило
Подтип должен быть применим везде, где ожидается базовый тип: он не ужесточает предусловия, не ослабляет постусловия и не бросает `UnsupportedOperationException` вместо реализации контракта. Если реализация не может выполнить часть контракта, контракт нужно разделить (B. Liskov).

## ✅ Правильно
```java
interface ClientReader {
    Optional<Client> findById(ClientId id);
}

interface ClientStore extends ClientReader {
    Client save(Client client);
}

class CachedClientReader implements ClientReader { ... }   // только чтение — и контракт только на чтение
class JdbcClientStore implements ClientStore { ... }
```

## ❌ Неправильно
```java
interface ClientStore {
    Optional<Client> findById(ClientId id);
    Client save(Client client);
}

class CachedClientStore implements ClientStore {
    public Optional<Client> findById(ClientId id) { ... }

    public Client save(Client client) {
        throw new UnsupportedOperationException();   // код, ожидающий ClientStore, сломается
    }
}

class StrictClientStore extends JdbcClientStore {
    @Override
    public Optional<Client> findById(ClientId id) {
        if (!id.value().startsWith("app-")) {        // ужесточённое предусловие
            throw new IllegalArgumentException();
        }
        return super.findById(id);
    }
}
```
