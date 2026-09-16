# Только параметризованный SQL

## Правило
Значения передаются в SQL только через параметры (`:name` в `@Query`, `JdbcClient`, `NamedParameterJdbcTemplate`). Конкатенация пользовательских данных в SQL запрещена. Идентификаторы (колонки сортировки, имена таблиц) параметризовать нельзя, поэтому они выбираются из белого списка.

## ✅ Правильно
```java
interface ClientRepository extends ListCrudRepository<Client, String> {
    @Query("SELECT * FROM client WHERE name = :name")
    List<Client> findByName(String name);
}

private static final Map<String, String> SORT_COLUMNS =
        Map.of("created", "created_at", "name", "name");

List<AuditRow> find(String userId, String sort) {
    String column = SORT_COLUMNS.get(sort);
    if (column == null) {
        throw new IllegalArgumentException("Недопустимая сортировка: " + sort);
    }
    return jdbcClient.sql("SELECT * FROM audit WHERE user_id = :userId ORDER BY " + column)
            .param("userId", userId)
            .query(AuditRow.class)
            .list();
}
```

## ❌ Неправильно
```java
jdbcTemplate.query(
        "SELECT * FROM client WHERE name = '" + name + "'", rowMapper);   // SQL-инъекция

jdbcClient.sql("SELECT * FROM audit ORDER BY " + request.getParameter("sort"))  // инъекция через идентификатор
        .query(AuditRow.class)
        .list();
```
