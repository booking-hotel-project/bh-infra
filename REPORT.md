# Отчёт о реализации проекта Booking Hotel

Дата: 26.12.2026

## 1. Общее описание

Реализована микросервисная система бронирования гостиницы на Java 21 / Spring Boot 3.5, PostgreSQL, Apache Kafka, React + Vite и Docker Compose. Все сервисы и frontend запускаются локально одной командой; внешний вход — через API Gateway с JWT-аутентификацией и RBAC.

Единый Swagger: `http://localhost:8080/swagger-ui/index.html`  
Frontend: `http://localhost:5173`  
Kafka UI: `http://localhost:8090`

## 2. Архитектура и состав

| Компонент | Назначение | Внутренний порт | Host-порт | БД |
| --- | --- | --- | --- | --- |
| `bh-api-gateway` | Маршрутизация, JWT, RBAC, единый Swagger | 8080 | 8080 | — |
| `bh-user-service` | Пользователи, профили, роли, JWT | 8081 | 8081 | `bh_user` |
| `bh-inventory-rates-service` | Типы номеров, тарифы, цены, остатки, резервы, отчёты | 8082 | 8083 | `bh_inventory_rates` |
| `bh-booking-service` | Брони, перенос, отмена, check-in/out, возвраты, отчёты | 8084 | 8084 | `bh_booking` |
| `bh-payment-service` | Платежи, webhook, возвраты, mock-провайдер | 8085 | 8085 | `bh_payment` |
| `bh-notification-service` | Уведомления, шаблоны, журнал доставки | 8086 | 8086 | `bh_notification` |
| `bh-review-service` | Отзывы, модерация, рейтинг | 8087 | 8087 | `bh_review` |
| `bh-housekeeping-service` | Уборка, ремонт, out-of-service, Kafka→Inventory | 8088 | 8088 | `bh_housekeeping` |
| `bh-frontend` | React/Vite SPA, Nginx-прокси `/api` | 80 | 5173 | — |
| `postgres` | Общий PostgreSQL 17 (отдельные БД сервисов) | 5432 | 55433 | — |
| `kafka` | Apache Kafka 3.9 (KRaft) | 9092/9094 | 9094 | — |
| `kafka-ui` | Веб-интерфейс Kafka | 8080 | 8090 | — |

Взаимодействие: синхронные вызовы через Gateway (клиент) и внутренние REST-вызовы между сервисами (Booking↔Inventory, Review→Booking, Notification→User), асинхронные события через Kafka (`booking.*`, `payment.*`, `inventory.*`, `refund.*`, `room.*`).

## 3. Реализованные требования ПР.06

| Требование | Реализация | Статус |
| --- | --- | --- |
| Микросервисная архитектура в Docker | 7 сервисов + gateway + frontend + Postgres + Kafka + Kafka UI в `docker-compose.yml` | Выполнено |
| Единый Swagger | Только в `bh-api-gateway`, 7 спецификаций сервисов | Выполнено |
| User Service | Регистрация, вход, refresh, профили, роли, создание сотрудников, контакты для уведомлений | Выполнено |
| Inventory & Rates | Типы номеров, тарифы с политикой отмены, цены, остатки, резервы, перенос резерва, room units | Выполнено |
| Booking Service | Онлайн/walk-in брони, оплата, отмена, `PATCH /api/v1/booking/bookings/{bookingId}`, check-in/out, история статусов | Выполнено |
| Payment Service | Запрос платежа, webhook с проверкой секрета, возврат, ручной платёж | Выполнено |
| Notification Service | Kafka-события, шаблоны SMS/VOICE, mock-провайдер, журнал доставки, ручная отправка | Выполнено |
| Review Service | Отзывы только на `CHECKED_OUT` брони, модерация, рейтинг | Выполнено |
| Housekeeping & Maintenance | Уборка, ремонт, out-of-service, события в Inventory через Kafka | Выполнено |
| Возврат по тарифу | `free_cancellation_hours`, `late_cancellation_fee_pct`; полный/частичный возврат/без возврата | Выполнено |
| Excel-отчёты | Бронирования за период и загрузка номерного фонда (Apache POI) + вкладка «Отчёты» | Выполнено |
| Перенос брони в UI | Кнопка «Изменить даты» на странице брони для `AWAITING_PAYMENT`/`CONFIRMED` | Выполнено |
| Протокол действий пользователя (аудит) | `audit-proof` во всех 7 сервисах: хеш-цепочка, подписанные чекпоинты, API и UI | Выполнено |
| Централизованное логирование ELK | Не используется. Аудит действий — через `audit-proof`; технические логи — stdout/Docker logs | Альтернатива, описана в §5 |
| Тестирование | 118 модульных + 1 Testcontainers + 3 E2E; ручные проверки безопасности | Выполнено |

## 4. Аудит (audit-proof)

Стартер `audit-proof-spring-boot-starter:0.1.0` подключён в `user`, `inventory`, `booking`, `payment`, `notification`, `review`, `housekeeping`.

- События создаются декларативно через `@Audit` и `@AuditDetail` (Spring AOP); поля `actorId`, `targetId`, `details` вычисляются через SpEL (`#userId`, `#result.id`, `#request.bookingId`).
- Каждый сервис пишет события в собственную БД (таблицы `audit_chains`, `audit_events`, `audit_checkpoints`).
- События связаны SHA-256 хеш-цепочкой (`prev_hash` → `hash`, монотонный `sequence_no`).
- Фоново создаются подписанные Ed25519 контрольные точки.
- Чтение и проверка через gateway только для роли `ADMIN`:
  - `GET /api/v1/audit/{service}/events`
  - `GET /api/v1/audit/{service}/verify`
  - `GET /api/v1/audit/{service}/checkpoints`
- Во frontend добавлена вкладка «Аудит» (`/staff?tab=audit`).

Покрытие событий:

- **booking**: создание онлайн/walk-in, отмена, перенос, check-in, check-out;
- **payment**: запрос платежа, webhook, возврат, ручной платёж;
- **inventory**: типы номеров, тарифы, цены, остатки, room units, перенос резерва;
- **user**: регистрация, вход, профиль, создание сотрудника, назначение/снятие роли;
- **notification**: ручная отправка, попытка доставки, CRUD шаблонов;
- **review**: создание и модерация отзыва;
- **housekeeping**: статус уборки, отметка после выезда, ремонт, out-of-service.

Проверка после E2E: все 7 цепочек `valid=true`, события и подписанные чекпоинты присутствуют.

Ограничения локального режима: ключи Ed25519 генерируются автоматически в volume `audit_keys`, чекпоинты создаются каждые 10 секунд, автоматического архива/retention на 3 года нет. Для production рекомендуется PEM/секреты или Vault/AWS KMS, чекпоинты раз в час и настроенная политика хранения/бэкапов.

## 5. Логирование (без ELK)

Стек ELK (Elasticsearch/Logstash/Kibana) в проекте не используется.

1. **Аудит действий пользователей и сервисов** полностью обеспечивается стартером `audit-proof` (см. §4): кто, когда и что изменил.
2. **Обычные технические логи** (`INFO`, `WARN`, `ERROR`, стектрейсы, Kafka, старт сервисов) пишутся в stdout контейнеров и доступны через Docker:

```powershell
docker compose logs -f booking-service
docker compose logs --tail 200 notification-service
docker compose logs api-gateway
```

Дополнительно доступны `/actuator/health` и `/actuator/prometheus`. Централизованного сбора технических логов в отдельную БД или ELK нет — это осознанное упрощение для локального стенда.

## 6. Безопасность и RBAC

- JWT (HS256) выпускается User Service, проверяется gateway; `IdentityHeadersFilter` удаляет клиентские `X-User-Id`/`X-User-Roles` и подставляет их из JWT.
- Публичные endpoints: вход/регистрация/refresh, каталог номеров/тарифов/доступность, опубликованные отзывы/рейтинг, Swagger, health, webhook оплаты (защищён отдельным секретом `X-Provider-Secret`).
- `MANAGER`/`ADMIN`: отчёты, управление инвентарём, шаблоны/журнал уведомлений, модерация отзывов, создание сотрудников.
- `HOUSEKEEPING`/`MAINTENANCE`: соответствующие endpoints уборки/ремонта и статусы номеров.
- `ADMIN`: аудит (`/api/v1/audit/**`), создание сотрудников.
- Внутренние endpoints (`/api/v1/booking/internal/**`, `/api/v1/inventory/internal/**`) запрещены на gateway (`denyAll`) и доступны только сервис-сервис по внутренней сети.
- `GET /api/v1/reviews/my` требует аутентификации.

## 7. Тестирование

### Модульные и интеграционные тесты

| Модуль | Тестов | Результат |
| --- | ---: | --- |
| `bh-user-service` | 2 | 0 ошибок |
| `bh-inventory-rates-service` | 10 | 0 ошибок |
| `bh-booking-service` | 60 | 0 ошибок |
| `bh-payment-service` | 6 | 0 ошибок |
| `bh-notification-service` | 5 | 0 ошибок |
| `bh-review-service` | 27 модульных + 1 Testcontainers (`ReviewServiceIntegrationTest`, PostgreSQL) | 0 ошибок |
| `bh-housekeeping-service` | 7 | 0 ошибок |
| `bh-api-gateway` | 1 | 0 ошибок |
| **Итого** | **118 модульных + 1 интеграционный = 119** | **0 ошибок** |

### E2E-тесты (`bh-e2e-tests`, через gateway)

Результат: **3 теста, 0 ошибок** (`BookingFlowE2ETest`):

1. `bookingLifecycleReviewAndReportsWorkThroughGateway` — доступность → бронь → ожидание оплаты → webhook → подтверждение → перенос дат → check-in → check-out → отзыв → модерация → рейтинг → оба Excel-отчёта → проверка событий и цепочки аудита booking.
2. `refundPolicyAppliesOnCancellation` — возвратная бронь даёт `REFUNDED`, невозвратная остаётся `COMPLETED`.
3. `auditTrailRecordsUserActionsAndVerifiesSignedCheckpoints` — регистрация, вход, профиль, создание сотрудника, роли, ручное уведомление; проверка событий и акторов в `user` и `notification`, RBAC аудита, подписанные чекпоинты.

### Дополнительные проверки

- Frontend: `npm run build` — успешно (TypeScript + Vite).
- Проверки безопасности gateway: 10/10 PASS (внутренние endpoints — 403, аудит — 401/403/200 по ролям, `reviews/my` — 401 без токена и 200 с токеном, webhook без секрета — 400, с неверным секретом — 401).
- Аудит: все 7 цепочек `valid=true` после E2E.
- Health-check всех сервисов, gateway, frontend и Swagger — 200.
- Чистый прогон `docker compose down -v` → `docker compose up -d --build` выполнен; миграции и таблицы аудита создаются автоматически.

## 8. Ревью проекта: найденные замечания

### Исправлено в ходе ревью

1. **Доступ к внутренним endpoints через gateway (High).** Любой аутентифицированный пользователь мог вызвать `/api/v1/inventory/internal/reservations/{id}/reschedule` и `/api/v1/booking/internal/bookings/{id}` через gateway. Добавлен `denyAll()` для `/api/v1/booking/internal/**` и `/api/v1/inventory/internal/**`; проверено — 403 даже для `ADMIN`.
2. **`GET /api/v1/reviews/my` был в `permitAll`** из-за маски `/api/v1/reviews/*`. Вынесен в `.authenticated()`; проверено — 401 без токена, 200 с токеном.
3. **Webhook оплаты без заголовка `X-Provider-Secret` возвращал 500** (`MissingRequestHeaderException` попадал в общий обработчик). Добавлен в обработчик 400; неверный секрет возвращает 401.
4. **Гонка при создании брони (High).** `booking.requested` и `inventory.reserve_requested` публиковались до коммита транзакции; `inventory.reserved` мог прийти раньше, чем бронь появлялась в БД, и бронь зависала в `PENDING`. Публикация перенесена в `afterCommit`.
5. **Актор в аудите check-in/check-out.** Booking Service теперь получает ID сотрудника из `CurrentUserProvider` и передаёт его в сервис для аудита.
6. **Акторы в user/inventory/housekeeping/notification.** Добавлен `AuditActorProvider`, читающий `X-User-Id` из запроса; для регистрации/входа актор задаётся явно.
7. **Пустая цепочка аудита notification.** Добавлены `@Audit` на ручную отправку, доставку и CRUD шаблонов.
8. **Healthcheck PostgreSQL.** `pg_isready -U postgres` мог отработать до открытия TCP-порта; заменён на `pg_isready -h 127.0.0.1 -p 5432 -U postgres`.
9. **Недетерминированный E2E.** Фиксированные даты исчерпывали остатки Inventory; тесты переведены на случайные будущие даты и могут запускаться повторно.
10. **Документация и UI.** Добавлен UI переноса брони, актуализированы README и данный REPORT.

### Оставшиеся ограничения (не блокируют сдачу)

- **ELK не внедрён** — используется описанная в §5 альтернатива (аудит через стартер, технические логи в Docker). Формально это отклонение от §8 ПР.06 в части инструмента.
- **Аудит в demo-режиме** — auto-ключи в volume, чекпоинты каждые 10 секунд, нет автоматического архива/retention на 3 года.
- **Порты сервисов опубликованы на host** и сервисы не имеют собственной аутентификации (кроме проверки `X-User-Id`/ролей) — рассчитано на локальный стенд за gateway; в production порты нужно закрыть или добавить mTLS/сетевую изоляцию.
- **Секреты по умолчанию** (`JWT_SECRET`, пароль БД, webhook secret) заданы в compose для локального запуска.
- **Перенос брони** выполняет синхронный вызов Inventory до сохранения брони; при сбое БД Booking после успешного reschedule в Inventory нет компенсирующей транзакции (редкий edge-case, можно закрыть outbox/Saga).
- **Нет rate limiting** на login/register и нет refresh-token revocation-листа.
- **Notification Service** восстановлен декомпозицией из Docker-образа, а не из исходного Git-репозитория.

## 9. Запуск и проверка

```powershell
cd C:\booking-hotel\audit-proof
mvn -q -DskipTests install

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

cd C:\booking-hotel
docker compose up -d --build
```

E2E:

```powershell
cd C:\booking-hotel\bh-e2e-tests
mvn -o -q test -De2e=true
```

## 10. Вывод

Проект функционально завершён и готов к демонстрации/сдаче: все сервисы работают в Docker Compose, API соответствует требованиям, RBAC настроен, аудит охватывает все сервисы, тесты проходят, чистая сборка проверена. Ключевые отклонения от production-уровня (ELK, production-ключи аудита и регламент хранения 3 года, закрытие внутренних портов) явно описаны в отчёте и не влияют на работоспособность локального стенда.

## 11. Дополнение от 26.12.2026: профиль, mock-оплата, номер брони

- **Исправлен профиль пользователя.** Причина бага: frontend запрашивал профиль только для `MANAGER`/`ADMIN`, а обычному `USER` показывал `—`. Добавлены `GET /api/v1/user/me` и `PUT /api/v1/user/me` (текущий пользователь из `X-User-Id`), gateway пропускает их для любого аутентифицированного пользователя; страница профиля теперь загружает и редактирует собственные данные (email, телефон, дата создания, имя).
- **Добавлена mock-оплата во frontend и backend.** `POST /api/v1/payment/mock/bookings/{bookingId}/pay` проверяет, что плательщик — владелец брони или сотрудник, переводит платёж в `COMPLETED`, счёт в `PAID`, публикует `payment.completed`, после чего Booking переходит в `CONFIRMED`. Создаётся событие аудита `PAYMENT_MOCK_COMPLETED`. На странице брони в статусе `AWAITING_PAYMENT` появилась кнопка «Оплатить (mock)».
- **Добавлен человекочитаемый номер брони.** Внутренний UUID сохранён как технический ключ (FK, Kafka, аудит, URL), а в таблицу `booking` добавлено уникальное поле `booking_number BIGINT` из последовательности `booking_number_seq` (1, 2, 3, ...). Миграция `db.20261226-1_add_booking_number.yaml` пронумеровала существующие брони. `BookingResponse` отдаёт `bookingNumber`; добавлен `GET /api/v1/booking/bookings/number/{bookingNumber}`; frontend показывает «Бронь № N», ищет по номеру (или UUID) и хранит номер в локальном списке броней. Excel-отчёт также содержит колонку «Booking №».
- **Тесты:** E2E теперь 4 теста (добавлен `mockPaymentConfirmsBookingAndChecksOwnership`, проверяются номер брони, поиск по номеру, оплата mock, запрет оплаты чужой брони — 403, событие аудита). Все 4 проходят; юнит-тесты и Testcontainers без изменений — 0 ошибок. Все 7 цепочек аудита `valid=true`.
