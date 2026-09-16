# Tell, Don't Ask

## Правило
Объекту передаётся команда выполнить действие, а не извлекаются его данные, чтобы принять решение снаружи и записать результат обратно. Логика, работающая с состоянием объекта, находится в самом объекте.

## ✅ Правильно
```java
// сервис
UserAccount updated = account.registerFailedLogin(Instant.now(clock), lockoutPolicy);
accounts.save(updated);

// UserAccount
public UserAccount registerFailedLogin(Instant now, LockoutPolicy policy) {
    int attempts = failedAttempts + 1;
    Instant lockedUntil = policy.shouldLock(attempts) ? now.plus(policy.lockDuration()) : this.lockedUntil;
    return new UserAccount(id, attempts, lockedUntil);
}
```

## ❌ Неправильно
```java
// сервис принимает решение по чужим данным
if (account.getFailedAttempts() + 1 >= 5) {
    account.setLockedUntil(Instant.now().plus(Duration.ofMinutes(15)));
}
account.setFailedAttempts(account.getFailedAttempts() + 1);
accounts.save(account);
```
