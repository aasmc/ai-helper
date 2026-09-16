# Явные таймауты

## Правило
Каждый внешний вызов (HTTP, БД, Kafka, другой сервис) и каждое блокирующее ожидание (`Future.get`, `tryLock`, `poll`) имеет явный таймаут. Бесконечное ожидание одной зависимости исчерпывает потоки и соединения и роняет весь сервис каскадом (M. Nygard, «Release It!»).

## ✅ Правильно
```java
@Bean
RestClient partnerRestClient(RestClient.Builder builder) {
    var httpClient = HttpClient.newBuilder()
            .connectTimeout(Duration.ofSeconds(2))
            .build();
    var requestFactory = new JdkClientHttpRequestFactory(httpClient);
    requestFactory.setReadTimeout(Duration.ofSeconds(3));
    return builder
            .requestFactory(requestFactory)
            .baseUrl("https://partner.example.com")
            .build();
}

Profile profile = future.get(3, TimeUnit.SECONDS);

if (lock.tryLock(100, TimeUnit.MILLISECONDS)) { ... }
```

## ❌ Неправильно
```java
RestClient client = RestClient.create("https://partner.example.com");  // таймауты не заданы

Profile profile = future.get();     // ждёт бесконечно

lock.lock();                        // ждёт бесконечно
```
