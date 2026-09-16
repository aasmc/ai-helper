# Пустые коллекции вместо null

## Правило
Методы, возвращающие коллекции, массивы или `Map`, никогда не возвращают `null` — только пустой экземпляр (`List.of()`, `Map.of()` и т. п.). Это избавляет вызывающий код от лишних проверок и NPE (Effective Java, Item 54).

## ✅ Правильно
```java
public List<Consent> findConsents(UserId userId) {
    return consentRepository.findByUserId(userId.value());   // пустой список, если согласий нет
}

public Set<String> grantedScopes() {
    return scopes.isEmpty() ? Set.of() : Set.copyOf(scopes);
}

for (Consent consent : service.findConsents(userId)) { ... }  // проверка на null не нужна
```

## ❌ Неправильно
```java
public List<Consent> findConsents(UserId userId) {
    List<Consent> result = consentRepository.findByUserId(userId.value());
    return result.isEmpty() ? null : result;
}

List<Consent> consents = service.findConsents(userId);
if (consents != null) {                    // проверка, о которой легко забыть
    consents.forEach(this::revoke);
}
```
