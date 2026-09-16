# YAGNI: не реализовывать «на будущее»

## Правило
Реализуется только то, что требуется сейчас. Функции, настройки, точки расширения и обобщения «на случай, если понадобится» не добавляются: они усложняют код и чаще всего не пригождаются в ожидаемом виде. Порты на границе домена (см. правило о гексагональной архитектуре) нарушением YAGNI не являются (K. Beck, R. Jeffries, Extreme Programming).

## ✅ Правильно
```java
@Service
class ConsentService {
    private final ConsentRepository consents;   // одно хранилище — одна реализация

    void grant(UserId userId, ClientId clientId, Set<Scope> scopes) { ... }
}
```

## ❌ Неправильно
```java
interface ConsentStorageStrategy { ... }        // единственная реализация «на случай перехода на Redis»
class ConsentStorageStrategyFactory { ... }

@ConfigurationProperties("consent")
record ConsentProperties(
        boolean multiTenantMode,                // не требуется
        String exportFormat,                    // не используется
        boolean enableExperimentalGraphApi) { } // не запрошено
```
