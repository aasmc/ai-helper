# Направление зависимостей между слоями

## Правило
Зависимости направлены внутрь: web → application → domain, а инфраструктурные адаптеры реализуют порты ядра. Контроллер вызывает сценарий прикладного слоя и не обращается к репозиторию напрямую, а домен не знает о web-DTO и адаптерах. Правило проверяется тестами ArchUnit.

## ✅ Правильно
```java
@RestController
class ConsentController {
    private final RevokeConsentUseCase revokeConsent;

    @DeleteMapping("/consents/{id}")
    ResponseEntity<Void> revoke(@PathVariable String id) {
        revokeConsent.revoke(new ConsentId(id));
        return ResponseEntity.noContent().build();
    }
}
```

## ❌ Неправильно
```java
@RestController
class ConsentController {
    private final ConsentRepository consents;          // web обходит прикладной слой

    @DeleteMapping("/consents/{id}")
    void revoke(@PathVariable String id) {
        consents.deleteById(Long.valueOf(id));         // бизнес-правила отзыва пропущены
    }
}

// domain
public class Consent {
    public ConsentResponseDto toResponse() { ... }     // домен зависит от web-слоя
}
```
