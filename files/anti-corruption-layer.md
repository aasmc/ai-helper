# Антикоррупционный слой

## Правило
Модели и термины внешних систем не проникают в домен. Адаптер интеграции переводит внешние DTO, коды и ошибки в доменные типы, и изменения внешнего API затрагивают только этот слой (E. Evans, DDD).

## ✅ Правильно
```java
// adapter: модель внешней системы
record PartnerUserDto(String usr_id, String stat_cd, String ph_num) { }

@Component
class PartnerProfileTranslator {
    ExternalProfile toDomain(PartnerUserDto dto) {
        return new ExternalProfile(
                new ExternalUserId(dto.usr_id()),
                switch (dto.stat_cd()) {
                    case "A1" -> ProfileStatus.ACTIVE;
                    case "B7" -> ProfileStatus.BLOCKED;
                    default -> throw new UnknownPartnerStatusException(dto.stat_cd());
                },
                PhoneNumber.parse(dto.ph_num()));
    }
}
```

## ❌ Неправильно
```java
// domain использует внешнюю модель напрямую
public class LinkAccountService {
    void link(UserId userId, PartnerUserDto partner) {
        if ("A1".equals(partner.stat_cd())) {       // коды чужой системы в бизнес-логике
            ...
        }
    }
}
```
