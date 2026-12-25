# Booking Hotel

Микросервисная система бронирования гостиницы: Spring Boot 3.5 / Java 21, PostgreSQL, Kafka, React + Vite, единый API Gateway со Swagger, отчёты Excel, возвраты по тарифам и tamper-evident аудит на базе [`audit-proof`](https://github.com/SafoevDaler/audit-proof).

## Документация

- [REPORT.md](REPORT.md) — итоговый отчёт о реализации проекта и ревью.
- [RELEASE_PASSPORT_v0.1.0.md](RELEASE_PASSPORT_v0.1.0.md) — паспорт релиза/базовой линии v0.1.0.
- `docs/PR12_Reglament_Upravleniya_Izmeneniyami_Trebovaniy.docx` — регламент управления изменениями требований.
- `docs/PR13_Kanban_i_upravlenie_potokom_rabot.docx` — отчёт «Kanban и управление потоком работ».
- `docs/PR14_Upravlenie_konfiguraciey_i_bazovaya_liniya_v0.1.0.docx` — управление конфигурацией и базовая линия v0.1.0.

## Быстрый запуск

Требования: Docker Desktop, JDK 21, Maven 3.9+.

1. Установить стартер `audit-proof` в локальный Maven-репозиторий (один раз):

```powershell
cd C:\booking-hotel\audit-proof
mvn -q -DskipTests install
```

2. Собрать jar-файлы сервисов (Docker-образы Java-сервисов копируют уже собранные jar):

```powershell
$services = @(
  'bh-user-service', 'bh-inventory-rates-service', 'bh-booking-service',
  'bh-payment-service', 'bh-notification-service', 'bh-review-service',
  'bh-housekeeping-service', 'bh-api-gateway'
)
foreach ($s in $services) {
  Push-Location "C:\booking-hotel\$s"
  mvn -q -DskipTests package
  Pop-Location
}
```

3. Поднять стек:

```powershell
cd C:\booking-hotel
docker compose up -d --build
```

Если стек уже запускался и менялись миграции/код, пересоздайте контейнеры, чтобы одноразовые Liquibase-контейнеры применили новые changeset'ы:

```powershell
docker compose up -d --build --force-recreate
```

Полностью чистый прогон (удаляет все данные PostgreSQL и сгенерированные ключи аудита):

```powershell
docker compose down -v --remove-orphans
docker compose up -d --build
```

Первый холодный старт может занять несколько минут: 7 JVM-сервисов и Liquibase поднимаются одновременно. Перед запуском E2E дождитесь ответа `200` от `/actuator/health` всех сервисов.

Данные сохраняются в named volume `booking-hotel_postgres_data`, ключи аудита — в `audit_keys`. Если после пересоздания сервисов gateway отвечает `500` из-за устаревшего DNS-кэша:

```powershell
docker restart bh-api-gateway
```

## Адреса

| Компонент | Адрес |
| --- | --- |
| Frontend | http://localhost:5173 |
| Единый Swagger | http://localhost:8080/swagger-ui/index.html |
| Kafka UI | http://localhost:8090 |
| API Gateway | http://localhost:8080 |
| User Service | http://localhost:8081 (внутри сети `user-service:8081`) |
| Inventory & Rates | http://localhost:8083 (внутри сети `inventory-service:8082`) |
| Booking Service | http://localhost:8084 |
| Payment Service | http://localhost:8085 |
| Notification Service | http://localhost:8086 |
| Review Service | http://localhost:8087 |
| Housekeeping & Maintenance | http://localhost:8088 |

## Реализованная функциональность

- 7 бизнес-сервисов + API Gateway + React frontend в Docker Compose.
- JWT-аутентификация и RBAC в gateway (`USER`, `MANAGER`, `ADMIN`, `HOUSEKEEPING`, `MAINTENANCE`).
- Бронирование: создание онлайн и walk-in, оплата через mock-провайдера/webhook, отмена, **перенос дат** (`PATCH /api/v1/booking/bookings/{bookingId}`), check-in, check-out.
- Перенос брони доступен и в UI: на странице брони кнопка **«Изменить даты»** для статусов `AWAITING_PAYMENT` и `CONFIRMED`. Номер, тариф и стоимость не меняются; остаток на новые даты проверяется в Inventory через внутренний endpoint.
- Политика возврата по тарифу: `free_cancellation_hours` и `late_cancellation_fee_pct` в `rate_plan`; полный/частичный возврат/без возврата.
- Excel-отчёты для `MANAGER`/`ADMIN`: бронирования за период и загрузка номерного фонда; в UI — вкладка **«Отчёты»** (`/staff?tab=reports`).
- Review Service (отзывы только на завершённые брони, модерация, рейтинг) и Housekeeping & Maintenance Service (уборка, ремонт, out-of-service, Kafka-события в Inventory).
- Аудит на `audit-proof` (см. ниже) + вкладка **«Аудит»** в staff-панели для `ADMIN` (`/staff?tab=audit`).

## Аудит (audit-proof)

Стартер `audit-proof-spring-boot-starter:0.1.0` подключён в 7 сервисов: `user`, `inventory`, `booking`, `payment`, `notification`, `review`, `housekeeping`. Для каждого сервиса создаётся отдельная цепочка событий (`chain-id` = имя сервиса) в его БД:

- таблицы `audit_chains`, `audit_events`, `audit_checkpoints` (Liquibase changeset встроен в changelog каждого сервиса);
- события пишутся через `@Audit` / `@AuditDetail` (AOP) и `AuditTrail`;
- каждое событие содержит актора (`actorId`), объект (`targetId`), тип события, результат, детали, IP/user-agent, `prevHash` и `hash` (SHA-256 цепочка);
- фоновый планировщик (в локальном стенде каждые 10 секунд) создаёт подписанные Ed25519 контрольные точки;
- приватный ключ генерируется автоматически при первом старте в `/app/audit-keys/{service}` (volume `audit_keys`).

Записываемые действия:

- **booking**: создание онлайн/walk-in брони, отмена, перенос, check-in, check-out;
- **payment**: запрос платежа, webhook, возврат, ручной платёж сотрудника;
- **inventory**: создание/изменение/удаление типов номеров, тарифов, цен, остатков, номеров; смена статуса номера; перенос резерва;
- **user**: регистрация, вход, изменение профиля, создание сотрудника, назначение/снятие роли;
- **review**: создание отзыва, модерация;
- **housekeeping**: смена статуса уборки, отметка номера грязным после выезда, создание/смена статуса заявки на ремонт, вывод номера из эксплуатации.

- **notification**: ручная отправка уведомления, попытка доставки (статус/канал/попытка), создание/изменение/удаление шаблонов уведомлений.

Чтение аудита доступно только роли `ADMIN` через gateway (прямые порты сервисов предназначены для разработки):

```http
GET /api/v1/audit/{service}/events?page=0&size=50&eventType=...&actorId=...&targetId=...
GET /api/v1/audit/{service}/verify
GET /api/v1/audit/{service}/checkpoints
Authorization: Bearer <ADMIN access token>
```

`{service}`: `user`, `inventory`, `booking`, `payment`, `notification`, `review`, `housekeeping`.

### Текущий локальный режим и production-рекомендации

Сейчас для демонстрации используется:

- `keys.provider: auto` — ключ Ed25519 генерируется при старте в Docker volume `audit_keys` (подходит только для локального стенда);
- чекпоинты каждые 10 секунд (для быстрой проверки `/verify` в тестах и на демо);
- события и чекпоинты хранятся в PostgreSQL бессрочно; автоматического архивирования/pruning нет.

Для production нужно:

1. **Ключ подписи**: перейти на `provider: pem`/`env` с фиксированным Ed25519-ключом из Docker secrets или на `provider: vault` / `provider: aws-kms`. Приватный ключ не должен лежать в репозитории/БД; при ротации хранить старые публичные ключи в `public-keys`.
2. **Чекпоинты**: увеличить интервал до часа (`initial-delay: PT1M`, `fixed-delay: PT1H`).
3. **Хранение 3 года**: определить политику — либо хранить всё в PostgreSQL с ежедневными бэкапами и контролем объёма, либо подключить `AuditArchive` + `AuditRetentionService` из `audit-proof` и настроить архивирование фрагментов цепочки в WORM-хранилище (S3 Object Lock / файлы) и внешний якорь чекпоинтов (`audit-proof.anchor`). Сейчас эти компоненты не подключены.

## Логирование и аудит (без ELK)

Стек ELK (Elasticsearch / Logstash / Kibana) в проекте **не используется**. Логирование разделено на два уровня:

1. **Аудит действий пользователей и сервисов** — его полностью берёт на себя стартер `audit-proof`:
   - `@Audit` / `@AuditDetail` на бизнес-методах сервисов;
   - события «кто, когда и что сделал» (создал/отменил/перенёс бронь, сменил роль, изменил тариф, отправил уведомление и т.д.) пишутся в БД соответствующего сервиса;
   - события связаны SHA-256 цепочкой, периодически создаются подписанные Ed25519 контрольные точки;
   - чтение и проверка — через `GET /api/v1/audit/{service}/events|verify|checkpoints` (только `ADMIN`) и вкладку **«Аудит»** во frontend.

2. **Обычные технические логи приложений** (`INFO`, `WARN`, `ERROR`, стектрейсы, работа Kafka, старт сервисов) пишутся в `stdout` контейнеров и доступны стандартными средствами Docker:

```powershell
docker compose logs -f booking-service
docker compose logs --tail 200 notification-service
docker compose logs api-gateway
```

Также доступны метрики/health через Actuator и Prometheus (`/actuator/health`, `/actuator/prometheus`). Централизованного сбора технических логов в отдельную БД или ELK нет — это осознанное упрощение для локального стенда; аудит действий при этом полностью покрыт стартером `audit-proof`.

## Mock-оплата и номер брони

- На странице брони в статусе `AWAITING_PAYMENT` доступна кнопка **«Оплатить (mock)»** (`POST /api/v1/payment/mock/bookings/{bookingId}/pay`): имитирует успешное подтверждение провайдера, после чего бронь переходит в `CONFIRMED`.
- Каждая бронь получает человекочитаемый номер **1, 2, 3, ...** (`bookingNumber`, последовательность `booking_number_seq`); внутренний UUID остаётся техническим ключом. Поиск по номеру: `GET /api/v1/booking/bookings/number/{bookingNumber}`. В интерфейсе отображается «Бронь № N», поиск работает по номеру или UUID.
- Профиль пользователя доступен через `GET /api/v1/user/me` и `PUT /api/v1/user/me` (email, телефон, имя, дата регистрации).

## Тесты

Модульные тесты сервисов:

```powershell
foreach ($s in @('bh-user-service','bh-inventory-rates-service','bh-booking-service',
                 'bh-payment-service','bh-notification-service','bh-review-service',
                 'bh-housekeeping-service','bh-api-gateway')) {
  Push-Location "C:\booking-hotel\$s"
  mvn -o -q test
  Pop-Location
}
```

Testcontainers-интеграционный тест Review (нужен запущенный Docker, используется PostgreSQL-контейнер):

```powershell
cd C:\booking-hotel\bh-review-service
mvn -o -q -Dtest=ReviewServiceIntegrationTest test
```

E2E-тесты через gateway (нужен поднятый стек):

```powershell
cd C:\booking-hotel\bh-e2e-tests
mvn -o -q test -De2e=true
```

E2E проверяют полный цикл брони/оплаты/переноса/check-in/check-out, отзывы, Excel-отчёты, возвраты по тарифам и аудит (события, акторов, подписанные чекпоинты, RBAC). Используются случайные будущие даты, поэтому тесты можно запускать повторно.
