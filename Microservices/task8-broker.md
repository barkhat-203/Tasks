# ДЗ №8. Выбор брокера и схема пути события

Все три события системы — бизнес-события. Для них выбран Kafka.

| Событие | Брокер | Ключ партиционирования | Обоснование |
|---------|--------|------------------------|-------------|
| OrderPaid | Kafka | order_id | Поток бизнес-событий для нескольких независимых подписчиков; нужен порядок событий одного заказа |
| CourierAssigned | Kafka | order_id | Событие статуса доставки для Order и Notification; порядок по заказу |
| OrderCancelled | Kafka | order_id | Событие отмены для Payment, Delivery и Notification; порядок относительно других событий заказа |

Ключ партиционирования = id агрегата (order_id). События одного заказа всегда попадают в одну партицию, поэтому в пределах партиции сохраняется строгий порядок: OrderPaid, CourierAssigned, OrderCancelled для одного order_id не могут обогнать друг друга. Порядок между разными заказами не гарантируется.

## Схема пути события OrderPaid (издатель → два подписчика)

    [Order Service]
        │  publish(key = order_id)
        ▼
    Kafka topic "orders.paid"
        ├─ Partition 0
        ├─ Partition 1
        └─ Partition 2   (order_id → hash % 3)
               │
               ├── consumer group "delivery"     ──► Delivery Service
               │       (processed_events по message_id)
               │
               └── consumer group "notification" ──► Notification Service
                       (processed_events по message_id)

## Обработка дубликата

Каждый подписчик хранит processed_events(message_id PRIMARY KEY, processed_at). При повторной доставке OrderPaid с уже известным message_id действие не выполняется, offset коммитится, дубликат игнорируется.
