# Принцип наименьшего удивления

## Правило
Поведение метода соответствует его имени и ожиданиям читателя: `get`/`find`/`is` ничего не изменяют, `toString`/`equals`/`hashCode` не обращаются к внешним системам, а побочные эффекты отражены в имени (`getOrCreate`, `findAndLock`).

## ✅ Правильно
```java
public Optional<UserAccount> findByPhone(PhoneNumber phone) { ... }

public UserAccount getOrCreateByPhone(PhoneNumber phone) { ... }   // создание видно из имени

public boolean isExpired(Instant now) {
    return !now.isBefore(expiresAt);
}
```

## ❌ Неправильно
```java
public UserAccount getUser(PhoneNumber phone) {
    return accounts.findByPhone(phone)
            .orElseGet(() -> accounts.save(UserAccount.create(phone)));   // скрытое создание
}

public boolean isExpired(Instant now) {
    if (!now.isBefore(expiresAt)) {
        tokens.delete(this);                  // проверка неожиданно удаляет данные
        return true;
    }
    return false;
}

@Override
public String toString() {
    return "Client[" + clientRepository.countTokens(id) + "]";   // запрос к БД в toString
}
```
