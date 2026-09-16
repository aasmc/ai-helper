# Executors вместо Thread и wait/notify

## Правило
Потоки не создаются вручную через `new Thread`: задачи выполняются через `ExecutorService` или управляемый Spring `AsyncTaskExecutor`. Для координации используются утилиты `java.util.concurrent` (`CountDownLatch`, `Semaphore`, `BlockingQueue`, `CompletableFuture`), а не `wait`/`notify`. `ExecutorService` закрывается через try-with-resources (Effective Java, Items 80–81).

## ✅ Правильно
```java
@Service
class AuditExportService {
    private final AsyncTaskExecutor executor;

    AuditExportService(@Qualifier("applicationTaskExecutor") AsyncTaskExecutor executor) {
        this.executor = executor;                     // жизненным циклом управляет Spring
    }

    CompletableFuture<Void> exportAsync(ExportRequest request) {
        return CompletableFuture.runAsync(() -> export(request), executor);
    }
}

try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<Profile> profile = executor.submit(() -> profiles.load(userId));
    Future<List<Consent>> consents = executor.submit(() -> consentStore.findByUser(userId));
    return new Dashboard(profile.get(2, TimeUnit.SECONDS), consents.get(2, TimeUnit.SECONDS));
}
```

## ❌ Неправильно
```java
void exportAsync(ExportRequest request) {
    new Thread(() -> export(request)).start();    // неуправляемый поток на каждый вызов
}

synchronized (lock) {
    while (!ready) {
        lock.wait();                              // низкоуровневая координация
    }
}
```
