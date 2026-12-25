# Паспорт релиза Booking Hotel v0.1.0

- **Версия:** `v0.1.0`
- **Дата фиксации:** 26.12.2026
- **Назначение:** учебный/демонстрационный релиз микросервисной системы бронирования гостиницы (7 бизнес-сервисов, API Gateway, React frontend, PostgreSQL, Kafka, аудит на `audit-proof`).

## 1. Идентификатор версии и commit

| Компонент | Тег | Commit |
| --- | --- | --- |
| `bh-user-service` | `v0.1.0` | `28d7214faf1ec9109f58996cff180fbeaded3563` |
| `bh-inventory-rates-service` | `v0.1.0` | `339b822d1082915f3aa25043bd9416fc6565f9d2` |
| `bh-booking-service` | `v0.1.0` | `d3e1be233afa2a572688a6a2dbd2a39281879fac` |
| `bh-payment-service` | `v0.1.0` | `f169b545c74628ad6180d570e09a44988250d8eb` |
| `bh-notification-service` | `v0.1.0` | `ddc143df8351a891094e3e248d69ff40a921663c` |
| `bh-review-service` | `v0.1.0` | `3e93ea6241f4ec423761268482a4d41b92350361` |
| `bh-housekeeping-service` | `v0.1.0` | `56c18ba17fa32078a67715285be85b3ef26e75e1` |
| `bh-api-gateway` | `v0.1.0` | `3ad667e48b6aa0f9718230f7c2735cd05b45a236` |
| `bh-frontend` | `v0.1.0` | `207b80749be9155995f4b690ba285cb915b57275` |
| `bh-e2e-tests` | `v0.1.0` | `33490f9ec22dca2d9cf60ce69fb238f034f08511` |
| `audit-proof` (внешняя зависимость) | `v0.1.0` | `d0eabe11405c4479551efef8a60e7786112b3eed` |
| `bh-infra` (инфраструктура и документация) | `v0.1.0` | фиксируется аннотированным тегом `v0.1.0` в репозитории `bh-infra` |

GitHub-организация: `booking-hotel-project` (репозитории `bh-user-service`, `bh-inventory-rates-service`, `bh-booking-service`, `bh-payment-service`, `bh-notification-service`, `bh-review-service`, `bh-housekeeping-service`, `bh-api-gateway`, `bh-frontend`, `bh-e2e-tests`, `bh-infra`, `audit-proof`).

## 2. Состав компонентов и зависимости

| Компонент | Назначение | Основные зависимости |
| --- | --- | --- |
| `bh-user-service` | Пользователи, профили, роли, JWT (`/api/v1/user/me`, `/api/v1/user/users/**`, `/api/v1/user/auth/**`), контакты | PostgreSQL `bh_user`, `audit-proof` |
| `bh-inventory-rates-service` | Типы номеров, тарифы, политика отмены, цены, остатки, резервы, room units, Excel-отчёт загрузки | PostgreSQL `bh_inventory_rates`, Kafka, `audit-proof`; вызывается Booking по internal API |
| `bh-booking-service` | Онлайн/walk-in брони, перенос дат, отмена, возврат по тарифу, check-in/out, Excel-отчёт, `booking_number` | PostgreSQL `bh_booking`, Kafka, Inventory internal API, Payment (события), `audit-proof` |
| `bh-payment-service` | Платежи, webhook, mock-оплата, ручные платежи, возвраты, счета | PostgreSQL `bh_payment`, Kafka, `audit-proof` |
| `bh-notification-service` | Уведомления, шаблоны, журнал доставки, ручная отправка | PostgreSQL `bh_notification`, Kafka, User Service (контакты), `audit-proof` |
| `bh-review-service` | Отзывы, модерация, рейтинг | PostgreSQL `bh_review`, Booking internal API, `audit-proof` |
| `bh-housekeeping-service` | Уборка, ремонт, out-of-service, события в Inventory | PostgreSQL `bh_housekeeping`, Kafka, `audit-proof` |
| `bh-api-gateway` | Маршрутизация `/api/**`, JWT/RBAC, Swagger, `/api/v1/audit/**` | Все сервисы, `JWT_SECRET` |
| `bh-frontend` | React SPA, Nginx-прокси `/api` на Gateway | Gateway, контракты API |
| `bh-e2e-tests` | E2E-проверки через Gateway (4 теста) | Запущенный стек Docker Compose |
| `audit-proof` | Стартер tamper-evident аудита (hash-chain, Ed25519 checkpoints) | Подключается во все 7 бизнес-сервисов |

## 3. Параметры настройки и переменные окружения

| Параметр | Значение v0.1.0 | Где используется |
| --- | --- | --- |
| `POSTGRES_DB` | `bh_inventory_rates` | PostgreSQL |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` | `postgres` / `233122` | PostgreSQL, db-init, Liquibase |
| `SPRING_DATASOURCE_URL` | `jdbc:postgresql://postgres:5432/<db>` | Все сервисы |
| `SPRING_DATASOURCE_USERNAME` / `SPRING_DATASOURCE_PASSWORD` | `postgres` / `233122` | Все сервисы |
| `KAFKA_BOOTSTRAP_SERVERS` | `kafka:9092` | Inventory, Booking, Payment, Notification, Housekeeping |
| `JWT_SECRET` | `change-me-in-production-0123456789abcdef` (локально) | User Service и Gateway |
| `PAYMENT_WEBHOOK_SECRET` | `mock-webhook-secret` | Payment Service (`X-Provider-Secret`) |
| `*_SERVICE_URI` | `http://<service>:<port>` | Gateway |
| `INVENTORY_SERVICE_URL` | `http://inventory-service:8082` | Booking Service |
| `BOOKING_SERVICE_URL` | `http://booking-service:8084` | Review Service |
| `USER_SERVICE_URL` | `http://user-service:8081` | Notification Service |
| Порты host | Gateway 8080, User 8081, Inventory 8083, Booking 8084, Payment 8085, Notification 8086, Review 8087, Housekeeping 8088, Frontend 5173, PostgreSQL 55433, Kafka 9094, Kafka UI 8090 | Docker Compose |
| `audit-proof.chain-id` | `user`, `inventory`, `booking`, `payment`, `notification`, `review`, `housekeeping` | Каждый сервис |
| `audit-proof.keys.provider` / `algorithm` | `auto` / `Ed25519` | Локальный стенд |
| `audit-proof.keys.auto.directory` | `/app/audit-keys/<service>` (volume `audit_keys`) | Все сервисы |
| `audit-proof.checkpoints.initial-delay` / `fixed-delay` | `PT5S` / `PT10S` | Все сервисы |
| `app.notification.scheduler-delay-ms` | `30000` | Notification Service |
| `spring.liquibase.change-log` | `classpath:db/changelog/db.changelog-master.yaml` | Notification, Review, Housekeeping |
| Nginx `/api/` | `proxy_pass http://api-gateway:8080` | Frontend |

Секреты в compose — локальные значения для стенда; для production их необходимо вынести в секрет-хранилище.

## 4. Порядок запуска

1. `cd audit-proof && mvn -q -DskipTests install` — установить стартер `audit-proof` в локальный Maven-репозиторий.
2. Собрать jar-файлы: в каждом из `bh-user-service`, `bh-inventory-rates-service`, `bh-booking-service`, `bh-payment-service`, `bh-notification-service`, `bh-review-service`, `bh-housekeeping-service`, `bh-api-gateway` выполнить `mvn -q -DskipTests package`.
3. `docker compose up -d --build`.
4. Автоматический порядок: `postgres` (healthy) → `*-db-init` → `*-liquibase`; `kafka` → сервисы с Kafka; `review-service` после `booking-service`; `notification-service` после `user-service`; `api-gateway` после всех сервисов; `frontend` после `api-gateway`.
5. Дождаться `200` от `/actuator/health` всех сервисов (первый холодный старт может занять несколько минут). При DNS-ошибке Gateway после пересоздания сервисов — `docker restart bh-api-gateway`.

## 5. Проверка успешного запуска

- `docker compose ps` — все контейнеры приложения запущены, одноразовые `*-db-init` и `*-liquibase` завершились с кодом 0.
- `http://localhost:8080/actuator/health`, порты 8081, 8083–8088 — HTTP 200 `{"status":"UP"}`.
- `http://localhost:8080/swagger-ui/index.html` — HTTP 200, 7 спецификаций, `servers: "/"`, `bearerAuth`.
- `http://localhost:5173/` — HTTP 200.
- Модульные/интеграционные тесты: 118 модульных + 1 Testcontainers (`ReviewServiceIntegrationTest`) — 0 ошибок.
- E2E: `cd bh-e2e-tests && mvn -o -q test -De2e=true` — 4 теста, 0 ошибок.
- Аудит: `GET /api/v1/audit/{service}/verify` (ADMIN) или `/audit/verify?chainId=<service>` — все 7 цепочек `valid=true`.
- `GET /api/v1/user/me` с токеном — возвращает `email`, `phone`, `createdAt`, `roles`.

## 6. Известные ограничения

1. ELK не внедрён: аудит действий — `audit-proof`, технические логи — stdout/Docker (`docker compose logs`); централизованного сбора логов и 90-дневного retention нет.
2. Аудит в локальном режиме: `provider: auto`, ключи в volume `audit_keys`, чекпоинты каждые 10 секунд; автоматического архива/retention на 3 года нет. Для production — PEM/секреты или Vault/AWS KMS и политика хранения.
3. Порты сервисов опубликованы на host, сервисы используют заголовки `X-User-Id`/`X-User-Roles` от Gateway; в production нужна сетевая изоляция/mTLS. Секреты в compose — локальные.
4. Перенос брони: синхронный вызов Inventory до сохранения брони; при сбое БД Booking нет компенсирующей транзакции (Saga/outbox для production).
5. Нет rate limiting на login/register и revocation-листа refresh-токенов.
6. Notification Service восстановлен декомпозицией Docker-образа, а не из исходного Git-репозитория.
7. Внутренние endpoints `/api/v1/booking/internal/**` и `/api/v1/inventory/internal/**` запрещены на Gateway (403) и доступны только сервис-сервис по внутренней сети.
8. Холодный старт занимает несколько минут; перед E2E нужно дождаться готовности health-check всех сервисов.

## 7. Восстановление и откат

- Исходное состояние компонента: `git checkout v0.1.0` в соответствующем репозитории.
- Сброс стенда без потери данных: `docker compose down`; полный чистый прогон: `docker compose down -v --remove-orphans && docker compose up -d --build`.
- Данные PostgreSQL — volume `booking-hotel_postgres_data`, ключи аудита — `booking-hotel_audit_keys`; перед обновлением baseline делать резервную копию БД и ключей.
- Откат приложения — переключение на тег предыдущей версии, пересборка образов, применение обратно совместимых миграций; rollback миграций Liquibase — только по согласованию.
