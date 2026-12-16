# ДЗ №9. Хранилища, статусы, условный UPDATE и outbox

## 1. Тип хранилища для двух главных сервисов

Order Service — PostgreSQL. Нужны ACID-транзакции, строгая схема и условный UPDATE по статусу.

Payment Service — PostgreSQL. Деньги требуют транзакций, строгой схемы и уникального ключа идемпотентности.

## 2. Таблица основной сущности

### orders (Order Service)

| Поле | Тип | Ограничения |
|------|-----|-------------|
| id | uuid | primary key |
| customer_id | uuid | not null |
| pizzeria_id | uuid | not null |
| address_id | uuid | null; ссылка на адрес в Customer Service |
| address_snapshot | jsonb | not null; снимок адреса на момент оформления |
| status | varchar(32) | not null; значения lowercase: created, awaiting_payment, paid, cooking, delivering, done, cancelled, payment_failed |
| version | integer | not null default 0 |
| total_cents | bigint | not null |
| payment_id | uuid | null; заполняется по PaymentCaptured, связь с Payment |
| ready_at | timestamptz | null; плановое время готовности |
| created_at | timestamptz | not null |
| updated_at | timestamptz | not null |
| payment_deadline_at | timestamptz | null; крайний срок окна reconciliation (проставляется как +15 мин при старте оплаты / переходе в payment_failed) |


### payments (Payment Service)

| Поле | Тип | Ограничения |
|------|-----|-------------|
| id | uuid | primary key |
| order_id | uuid | not null |
| amount_cents | bigint | not null |
| currency | varchar(3) | not null |
| status | varchar(32) | not null; значения lowercase: authorized, captured, failed, refunded |
| version | integer | not null default 0 |
| idempotency_key | varchar(128) | not null, unique |
| created_at | timestamptz | not null |
| updated_at | timestamptz | not null |

## 3. Статусы сущности и условный UPDATE

### Статусы заказа

created, awaiting_payment, paid, cooking, delivering, done, cancelled, payment_failed.

Статус `payment_failed` не является терминальным в течение 15-минутного окна reconciliation (возможен переход `payment_failed → paid` при позднем подтверждении платежа); после истечения 15 минут статус становится терминальным.

Переход awaiting_payment / payment_failed → paid (по `PaymentCaptured` в окне reconciliation):

    UPDATE orders
    SET status = 'paid',
        payment_id = :payment_id,
        version = version + 1,
        updated_at = now()
    WHERE id = :order_id
      AND status IN ('awaiting_payment', 'payment_failed')
      AND payment_deadline_at >= now()
      AND version = :expected_version;

Воркер при 0 строк: переход уже выполнен другим воркером, окно reconciliation истекло или заказ в другом статусе; повторно событие `OrderPaid` не публикуется, воркер выходит (если платёж пришёл после окна 15 минут — создаётся задача на ручной возврат/разбор).

### Статусы платежа

authorized, captured, failed, refunded.

Переход authorized → captured:

    UPDATE payments
    SET status = 'captured',
        version = version + 1,
        updated_at = now()
    WHERE id = :payment_id
      AND status = 'authorized'
      AND version = :expected_version;

Воркер при 0 строк: проверяет текущий статус; при captured завершает идемпотентно, при failed инициирует компенсацию.

## 4. Outbox-таблица

### outbox (Order Service)

| Колонка | Тип | Смысл |
|---------|-----|-------|
| id | bigserial | primary key |
| message_id | uuid | уникальный идентификатор события для дедупликации |
| aggregate_id | uuid | id заказа |
| type | varchar(64) | тип события |
| payload | jsonb | тело события |
| status | varchar(16) | pending / published |
| retry_count | integer | not null default 0 |
| last_error | text | последняя ошибка публикации |
| next_attempt_at | timestamptz | время следующей попытки |
| created_at | timestamptz | время создания |
| published_at | timestamptz | время публикации |

Индекс: `(status, next_attempt_at, created_at)` для выборки pending-сообщений.
Через outbox уходят события `OrderPaid` и `OrderCancelled`.

### outbox (Payment Service)

| Колонка | Тип | Смысл |
|---------|-----|-------|
| id | bigserial | primary key |
| message_id | uuid | уникальный идентификатор события |
| aggregate_id | uuid | id платежа |
| type | varchar(64) | тип события |
| payload | jsonb | тело события |
| status | varchar(16) | pending / published |
| retry_count | integer | not null default 0 |
| last_error | text | последняя ошибка публикации |
| next_attempt_at | timestamptz | время следующей попытки |
| created_at | timestamptz | время создания |
| published_at | timestamptz | время публикации |

Индекс: `(status, next_attempt_at, created_at)`.
Через outbox уходит событие `PaymentCaptured`.
