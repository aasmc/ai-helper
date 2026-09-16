# DRY: единственный источник истины

## Правило
Каждое бизнес-правило, константа и знание о системе описаны в одном месте. Дублированная логика со временем расходится, и одно и то же правило начинает проверяться по-разному в разных точках (A. Hunt, D. Thomas, «The Pragmatic Programmer»).

## ✅ Правильно
```java
public record RedirectUri(URI value) {
    public RedirectUri {
        // единственное место с правилами валидации redirect_uri
        if (!value.isAbsolute() || value.getRawFragment() != null) {
            throw new InvalidRedirectUriException(value);
        }
    }
}

// контроллер, административный API и сервис авторизации используют один тип
new RedirectUri(URI.create(rawUri));
```

## ❌ Неправильно
```java
// AuthorizeController
if (!uri.startsWith("https://")) throw new BadRequestException();

// AdminClientController
if (!uri.startsWith("http")) throw new BadRequestException();       // уже другое правило

// AuthorizationService
if (uri.contains("#")) throw new InvalidRequestException();         // третья, неполная версия
```
