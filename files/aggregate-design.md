# Проектирование агрегатов в Spring Data JDBC

## Правило
Репозиторий создаётся только для корня агрегата. Внутренние сущности сохраняются и удаляются вместе с корнем, а другие агрегаты указываются по идентификатору через `AggregateReference`, а не вложенным объектом. При сохранении существующего агрегата Spring Data JDBC по умолчанию удаляет и заново вставляет вложенные сущности, поэтому агрегаты должны быть небольшими.

## ✅ Правильно
```java
@Table("consent")
class Consent {
    @Id private final Long id;
    private final AggregateReference<UserAccount, Long> user;     // другой агрегат — по ID
    private final AggregateReference<Client, String> client;
    @MappedCollection(idColumn = "consent_id")
    private final Set<ConsentScope> scopes;                       // часть агрегата
    // конструктор и доменные методы опущены
}

interface ConsentRepository extends ListCrudRepository<Consent, Long> { }
```

## ❌ Неправильно
```java
@Table("consent")
class Consent {
    @Id private Long id;
    private UserAccount user;     // пользователь стал частью агрегата согласия и будет
                                  // сохраняться и удаляться вместе с ним
}

// репозиторий для внутренней сущности агрегата — обход инвариантов корня
interface ConsentScopeRepository extends CrudRepository<ConsentScope, Long> { }
```
