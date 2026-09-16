# Обработка InterruptedException

## Правило
`InterruptedException` не проглатывается. Код либо пробрасывает его дальше, либо восстанавливает флаг прерывания через `Thread.currentThread().interrupt()` и прекращает работу. Прерывание — это запрос на отмену, который должен дойти до владельца потока (Java Concurrency in Practice, гл. 7).

## ✅ Правильно
```java
UserProfile fetchWithPermit(String userId) {
    try {
        permits.acquire();
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();              // флаг восстановлен
        throw new IllegalStateException("Ожидание разрешения прервано", e);
    }
    try {
        return partnerClient.fetch(userId);
    } finally {
        permits.release();
    }
}
```

## ❌ Неправильно
```java
while (running) {
    try {
        Event event = queue.take();
        handle(event);
    } catch (InterruptedException e) {
        log.warn("Interrupted");                         // флаг сброшен, цикл продолжается,
    }                                                    // поток невозможно остановить
}
```
