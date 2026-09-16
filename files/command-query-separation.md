# Разделение команд и запросов (CQS)

## Правило
Метод либо изменяет состояние (команда, возвращает `void` или результат действия), либо возвращает данные (запрос, без побочных эффектов), но не то и другое одновременно. Исключение — операции, которые обязаны быть атомарными (`Queue.poll`, `AtomicLong.incrementAndGet`, `ConcurrentMap.putIfAbsent`) (B. Meyer).

## ✅ Правильно
```java
public boolean hasConsent(UserId userId, ClientId clientId, Set<Scope> scopes) {
    return consents.findActive(userId, clientId)
            .map(consent -> consent.covers(scopes))
            .orElse(false);                                   // только чтение
}

public void grantConsent(UserId userId, ClientId clientId, Set<Scope> scopes) {
    consents.save(Consent.grant(userId, clientId, scopes));   // только изменение
}
```

## ❌ Неправильно
```java
public boolean hasConsent(UserId userId, ClientId clientId, Set<Scope> scopes) {
    var consent = consents.findActive(userId, clientId);
    if (consent.isEmpty()) {
        consents.save(Consent.grant(userId, clientId, scopes));   // «проверка» молча выдаёт согласие
        return true;
    }
    return consent.get().covers(scopes);
}
```
