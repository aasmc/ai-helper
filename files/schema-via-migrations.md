# Изменение схемы только через миграции

## Правило
Схема БД меняется только версионированными миграциями (Flyway или Liquibase), которые хранятся в репозитории рядом с кодом. Применённая миграция никогда не редактируется: изменения вносятся новой миграцией. Spring Data JDBC не создаёт схему сам. Несовместимые изменения выполняются в несколько шагов (expand/contract), чтобы при поэтапном развёртывании продолжала работать предыдущая версия сервиса.

## ✅ Правильно
```
src/main/resources/db/migration/
├── V1__create_client.sql
├── V2__add_client_status.sql
└── V3__backfill_client_status.sql
```
```sql
-- V2__add_client_status.sql
ALTER TABLE client ADD COLUMN status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE';
```

## ❌ Неправильно
```sql
-- правка уже применённой V1__create_client.sql: контрольная сумма не совпадёт,
-- окружения разойдутся
CREATE TABLE client (id VARCHAR(64) PRIMARY KEY, name TEXT, status VARCHAR(20));
```
```yaml
spring:
  sql:
    init:
      mode: always        # schema.sql выполняется при каждом старте в продакшене
```
```sql
-- ручной ALTER на продакшене в обход миграций
ALTER TABLE client RENAME COLUMN name TO display_name;
```
