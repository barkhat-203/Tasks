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
| status | varchar(32) | not null |
| version | integer | not null default 0 |
| total_cents | bigint | not null |
| created_at | timestamptz | not null |
| updated_at | timestamptz | not null |

### payments (Payment Service)

| Поле | Тип | Ограничения |
|------|-----|-------------|
| id | uuid | primary key |
| order_id | uuid | not null |
| amount_cents | bigint | not null |
| currency | varchar(3) | not null |
| status | varchar(32) | not null |
| version | integer | not null default 0 |
| idempotency_key | varchar(128) | not null, unique |
| created_at | timestamptz | not null |
| updated_at | timestamptz | not null |

## 3. Статусы сущности и условный UPDATE

### Статусы заказа

awaiting_payment, paid, cooking, delivering, done, cancelled, payment_failed.

Переход awaiting_payment → paid:

    UPDATE orders
    SET status = 'paid',
        version = version + 1,
        updated_at = now()
    WHERE id = :order_id
      AND status = 'awaiting_payment';

Если UPDATE вернул 0 строк, воркер не публикует событие повторно и выходит: переход уже выполнен другим воркером или заказ в другом статусе.

### Статусы платежа

authorized, captured, failed, refunded.

Переход authorized → captured:

    UPDATE payments
    SET status = 'captured',
        version = version + 1,
        updated_at = now()
    WHERE id = :payment_id
      AND status = 'authorized';

Если UPDATE вернул 0 строк, воркер проверяет текущий статус: при captured завершает идемпотентно, при failed инициирует компенсацию, повторно не списывает.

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
| created_at | timestamptz | время создания |
| published_at | timestamptz | время публикации |

Через outbox уходит событие OrderPaid.

### outbox (Payment Service)

| Колонка | Тип | Смысл |
|---------|-----|-------|
| id | bigserial | primary key |
| message_id | uuid | уникальный идентификатор события |
| aggregate_id | uuid | id платежа |
| type | varchar(64) | тип события |
| payload | jsonb | тело события |
| status | varchar(16) | pending / published |
| created_at | timestamptz | время создания |
| published_at | timestamptz | время публикации |

Через outbox уходит событие PaymentCaptured.
