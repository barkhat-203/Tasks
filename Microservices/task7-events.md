# ДЗ №7. Проектирование трёх событий системы

## Событие 1. `OrderPaid`

- **Имя:** `OrderPaid`
- **Публикует:** Order Service
- **Подписчики:** Delivery Service, Notification Service (минимум два подписчика)
- **Payload:**
  - `message_id` — уникальный идентификатор события (UUID)
  - `occurred_at` — время события
  - `order_id`
  - `customer_id`
  - `pizzeria_id`
  - `items[]` (`product_id`, `quantity`, `price_cents`)
  - `total_cents`
  - `delivery_address` (`street`, `building`, `apartment`)
  - `customer_contact` (`phone`, `email`)
  - `ready_at` — плановое время готовности
- **Гарантия доставки:** at-least-once.
- **Обработка дубликата:** каждый подписчик хранит таблицу `processed_events(message_id primary key, processed_at)` и при повторной доставке пропускает уже обработанное событие, возвращая ack.

## Событие 2. `CourierAssigned`

- **Имя:** `CourierAssigned`
- **Публикует:** Delivery Service
- **Подписчики:** Order Service, Notification Service
- **Payload:**
  - `message_id`
  - `occurred_at`
  - `order_id`
  - `delivery_id`
  - `courier_id`
  - `courier_name`
  - `courier_phone`
  - `estimated_delivery_at`
  - `customer_contact` (`phone`)
- **Гарантия доставки:** at-least-once.
- **Обработка дубликата:** Order и Notification проверяют `message_id` в `processed_events`; повтор игнорируется с ack, статус заказа и уведомление не дублируются.

## Событие 3. `OrderCancelled`

- **Имя:** `OrderCancelled`
- **Публикует:** Order Service
- **Подписчики:** Payment Service, Delivery Service, Notification Service
- **Payload:**
  - `message_id`
  - `occurred_at`
  - `order_id`
  - `customer_id`
  - `reason`
  - `refund_amount_cents`
  - `payment_id`
  - `customer_contact` (`phone`, `email`)
- **Гарантия доставки:** at-least-once.
- **Обработка дубликата:** Payment проверяет `message_id` и `payment_id` в `processed_events`; повторный возврат не выполняется, возвращается ack. Delivery отменяет доставку идемпотентно по `order_id`.

## Чек-лист проектирования каждого события

### `OrderPaid`
1. Имя — факт в прошедшем времени? Да, `OrderPaid`.
2. В payload достаточно данных без синхронного похода? Да: состав заказа, сумма, адрес, контакт, время готовности.
3. Есть `message_id` и получатели готовы к дубликатам? Да, подписчики дедуплицируют по `message_id`.
4. Понятно, что при ошибке обработки: повторы и DLQ? Да, брокер повторяет, после N попыток — DLQ.
5. Схема события записана и версионируется как контракт? Да, версия в имени/пакете, поля только добавляются.

### `CourierAssigned`
1. Имя — факт в прошедшем времени? Да.
2. Payload самодостаточен? Да: курьер, телефон, оценка доставки, контакт клиента.
3. Есть `message_id` и готовность к дубликатам? Да.
4. Обработка ошибок: повторы и DLQ? Да.
5. Схема версионируется? Да.

### `OrderCancelled`
1. Имя — факт в прошедшем времени? Да.
2. Payload самодостаточен? Да: причина, сумма возврата, платёж, контакт.
3. Есть `message_id` и готовность к дубликатам? Да.
4. Обработка ошибок: повторы и DLQ? Да.
5. Схема версионируется? Да.
