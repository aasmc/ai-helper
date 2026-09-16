# Использование виртуальных потоков

## Правило
Виртуальные потоки создаются по одному на задачу и не объединяются в пулы. Конкурентный доступ к ограниченным ресурсам (пул соединений БД, внешний API) ограничивается `Semaphore`, а не размером пула потоков. Дорогие объекты не кэшируются в `ThreadLocal`, а для собственного контекстного значения используется `ScopedValue` (финализирован в Java 25). В Spring Boot виртуальные потоки включаются свойством `spring.threads.virtual.enabled=true`. Начиная с JDK 24, `synchronized` в большинстве случаев не закрепляет carrier-поток, поэтому массово заменять его на `ReentrantLock` ради виртуальных потоков не требуется.

## ✅ Правильно
```java
private final Semaphore partnerApiPermits = new Semaphore(20);   // ограничение нагрузки на партнёра

UserProfile fetch(String userId) throws InterruptedException {
    partnerApiPermits.acquire();
    try {
        return partnerClient.fetch(userId);
    } finally {
        partnerApiPermits.release();
    }
}

static final ScopedValue<String> CORRELATION_ID = ScopedValue.newInstance();

ScopedValue.where(CORRELATION_ID, correlationId).run(() -> handler.handle(request));
```

## ❌ Неправильно
```java
// пул виртуальных потоков: теряется смысл, ограничение нагрузки неявное
ExecutorService pool = Executors.newFixedThreadPool(20, Thread.ofVirtual().factory());

// кэш объекта в ThreadLocal: при миллионах виртуальных потоков кэш не переиспользуется
private static final ThreadLocal<SimpleDateFormat> FORMAT =
        ThreadLocal.withInitial(() -> new SimpleDateFormat("yyyy-MM-dd"));
```
