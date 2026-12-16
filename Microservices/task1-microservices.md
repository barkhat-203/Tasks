# ДЗ №1. Разбиение приложения на микросервисы

**Система:** приложение доставки пиццы 

| # | Сервис | Зона ответственности | Какие данные хранит |
|---|--------|----------------------|---------------------|
| 1 | **Catalog Service** | Меню, пиццы, ингредиенты, цены, доступность в конкретной пиццерии | `products`, `categories`, `ingredients`, `prices`, `availability` |
| 2 | **Order Service** | Корзина, оформление заказа, статусы (включая `COOKING`), история | `carts`, `orders`, `order_items`, `order_status_history` |
| 3 | **Payment Service** | Платежи, возвраты, идемпотентность платежей | `payments`, `refunds`, `idempotency_keys` |
| 4 | **Delivery Service** | Назначение курьеров, маршруты, трекинг доставки | `couriers_on_shift`, `deliveries`, `routes`, `courier_location` |
| 5 | **Notification Service** | Push/SMS/email, факт отправки, подписки | `notifications`, `subscriptions` |
| 6 | **Profile Service** | Профили клиентов и курьеров, адреса, предпочтения | `customers`, `couriers`, `addresses`, `preferences` |
