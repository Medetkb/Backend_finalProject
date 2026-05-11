# LeanStock — Система управления инвентарём

## Что это за проект

LeanStock — это backend API для управления складским инвентарём с поддержкой нескольких
арендаторов (multi-tenancy). Проект написан как финальное задание курса Backend.

Система позволяет нескольким компаниям (тенантам) независимо управлять своими складами,
товарами и перемещениями инвентаря через единый API. Данные каждой компании полностью
изолированы друг от друга.

---

## Стек технологий

| Технология | Версия | Зачем |
|-----------|--------|-------|
| Node.js | 20 LTS | Серверная платформа. Event loop отлично справляется с большим количеством одновременных запросов к БД и Redis |
| Express.js | 4.18 | HTTP-фреймворк. Простой и гибкий — каждый middleware это одна строка в цепочке |
| Prisma ORM | 5.7 | Работа с базой данных. Полная безопасность типов, никакого сырого SQL, встроенные транзакции |
| PostgreSQL | 15 | База данных. ACID-транзакции обязательны для финансовых и складских операций |
| Redis | 7 | Два назначения: 1) Redlock — распределённые блокировки при перемещении товаров, 2) Rate limiting — ограничение запросов |
| Docker Compose | 2.x | Запускает PostgreSQL и Redis одной командой на любом компьютере |
| Zod | 3.22 | Валидация входящих данных и переменных окружения при старте сервера |
| jsonwebtoken | 9.0 | JWT токены — access (15 мин) и refresh (7 дней) |
| bcrypt | 5.1 | Хеширование паролей. Медленный алгоритм специально — защита от перебора |
| node-cron | 3.0 | Фоновые задачи по расписанию — применение скидок на залежавшийся товар |
| swagger-ui-express | 5.0 | Интерактивная документация API в браузере |

---

## Структура проекта

```
BackendFinalproject/
│
├── specs/                          ← Техническая спецификация (Задание 1)
│   ├── features-specification.txt  ← Роли, функции, бизнес-процессы
│   ├── architecture.txt            ← Архитектура, обоснование технологий
│   ├── database-schema.txt         ← ERD диаграмма, Prisma schema, стратегия миграций
│   ├── openapi.yaml                ← Полная документация API в формате OpenAPI 3.0
│   ├── security-analysis.txt       ← STRIDE анализ угроз, JWT, rate limiting, RBAC
│   └── project-structure.txt       ← Структура папок с описанием
│
├── leanstock/                      ← Код проекта (Задание 2)
│   ├── src/
│   │   ├── server.js               ← Точка входа: загружает .env, проверяет переменные, запускает сервер
│   │   ├── app.js                  ← Express приложение: middleware, роуты, Swagger UI
│   │   │
│   │   ├── config/
│   │   │   ├── database.js         ← Подключение к PostgreSQL через Prisma (singleton)
│   │   │   ├── redis.js            ← Подключение к Redis + создание Redlock
│   │   │   └── env.js              ← Zod валидация переменных окружения при старте
│   │   │
│   │   ├── middleware/
│   │   │   ├── auth.js             ← Проверяет JWT токен в заголовке Authorization
│   │   │   ├── rbac.js             ← requireRole() — проверяет роль пользователя
│   │   │   ├── rateLimiter.js      ← Redis sliding window: 5 запросов/мин на auth
│   │   │   ├── tenantIsolation.js  ← Берёт tenantId из токена, записывает в req
│   │   │   └── errorHandler.js     ← Централизованная обработка ошибок → JSON ответ
│   │   │
│   │   ├── routes/                 ← Определение URL маршрутов
│   │   ├── controllers/            ← HTTP слой: разбирает запрос, вызывает сервис
│   │   ├── services/               ← Бизнес-логика (вся логика здесь, без HTTP)
│   │   ├── validators/             ← Zod схемы для валидации тела запроса
│   │   ├── utils/                  ← Вспомогательные функции
│   │   └── jobs/
│   │       └── deadStockDecay.js   ← Cron-задача: каждый час применяет скидки
│   │
│   ├── prisma/
│   │   ├── schema.prisma           ← Схема базы данных (источник правды)
│   │   ├── migrations/             ← История изменений БД (авто-генерируется)
│   │   └── seed.js                 ← Начальные тестовые данные
│   │
│   ├── tests/
│   │   ├── unit/                   ← Тесты чистой логики (без БД)
│   │   └── integration/            ← Тесты через HTTP с реальной БД
│   │
│   ├── docker-compose.yml          ← PostgreSQL + Redis
│   ├── .env                        ← Секреты (не коммитится в git)
│   ├── .env.example                ← Шаблон переменных
│   └── package.json
│
├── LeanStock.postman_collection.json ← Импортируй в Postman для тестирования
├── CHECKLIST.txt                     ← Чеклист требований
└── CHANGELOG.md                      ← Отклонения от спецификации
```

---

## База данных — что хранится

Всего 10 таблиц. Вот их назначение:

### tenants — арендаторы (компании)
```
id, name, slug, isActive
```
Каждая компания — это тенант. Все данные других таблиц принадлежат конкретному тенанту.
Например: "Acme Warehouse Co." с slug "acme-warehouse".

### users — пользователи
```
id, tenantId, email, passwordHash, role, isActive
```
Роли: SUPER_ADMIN, TENANT_ADMIN, WAREHOUSE_MANAGER, VIEWER.
Пароль хранится только в виде bcrypt хеша — никогда в открытом виде.

### refresh_tokens — токены обновления
```
id, userId, token, isRevoked, expiresAt
```
Хранит refresh токены в базе данных. При logout — помечается isRevoked=true.
Это позволяет отзывать сессии даже если токен ещё не истёк.

### products — товары
```
id, tenantId, sku, name, basePrice, unit, isActive
```
Каталог товаров тенанта. SKU уникален в рамках одного тенанта.
basePrice — базовая цена в формате Decimal(10,2), а не Float, чтобы избежать ошибок округления.

### locations — склады/локации
```
id, tenantId, name, address, lat, lng, isActive
```
Физические места хранения товаров. lat/lng для геолокации (поиск ближайшего склада).

### inventory_items — позиции инвентаря
```
id, tenantId, productId, locationId,
quantity, reservedQty, currentPrice, discountPct,
status, arrivedAt, lastDecayAt
```
Основная таблица — сколько какого товара находится на каком складе.
- quantity: реальное количество
- reservedQty: зарезервировано для активных трансферов
- availableQty = quantity - reservedQty (вычисляется в коде)
- currentPrice: может быть меньше basePrice если применялась скидка
- arrivedAt: когда товар поступил на склад (нужно для расчёта "залежавшегося" товара)

### transfers — перемещения
```
id, tenantId, fromLocationId, toLocationId, status, notes
```
Статусы: PENDING → IN_PROGRESS → COMPLETED (или CANCELLED/FAILED).
Каждое перемещение состоит из нескольких позиций (transfer_items).

### transfer_items — позиции перемещения
```
id, transferId, productId, quantity
```
Что именно и сколько перемещается в рамках одного Transfer.

### dead_stock_rules — правила скидок
```
id, tenantId, daysThreshold, decayPct, intervalHours, maxDiscountPct
```
Конфигурируемые правила для автоматического снижения цен:
- daysThreshold: через сколько дней начинается decay (по умолчанию 30)
- decayPct: на сколько процентов снижать каждый раз (по умолчанию 10%)
- intervalHours: как часто применять (по умолчанию раз в 72 часа)
- maxDiscountPct: максимальная скидка (по умолчанию 80%)

### audit_logs — журнал действий
```
id, tenantId, userId, action, entityType, entityId, oldData, newData, ipAddress
```
Append-only таблица — записи только добавляются, никогда не удаляются.
Фиксирует кто, что и когда изменил. Нужно для аудита и разбора инцидентов.

---

## Роли и права доступа

```
SUPER_ADMIN       — управляет тенантами (создание, деактивация)
    └── не привязан к тенанту

TENANT_ADMIN      — управляет своим тенантом
    ├── создаёт/обновляет продукты
    ├── приглашает пользователей
    ├── настраивает правила скидок
    └── видит все отчёты

WAREHOUSE_MANAGER — операционный сотрудник склада
    ├── создаёт и выполняет перемещения
    ├── корректирует количество инвентаря
    └── видит все данные склада (только чтение продуктов)

VIEWER            — только чтение
    └── видит продукты, инвентарь, трансферы, отчёты
```

Middleware `requireRole('TENANT_ADMIN', 'SUPER_ADMIN')` применяется на уровне роутов.
Если роль не совпадает — возвращается 403 Forbidden (не 401).

---

## Как работает аутентификация

```
Клиент                        Сервер                         БД
  │                              │                             │
  │  POST /auth/login            │                             │
  │  { email, password }  ──────►│                             │
  │                              │  SELECT user WHERE email    │
  │                              │ ───────────────────────────►│
  │                              │◄─────────────────── user ───│
  │                              │                             │
  │                              │  bcrypt.compare(password,   │
  │                              │    user.passwordHash)       │
  │                              │                             │
  │                              │  INSERT refresh_token       │
  │                              │ ───────────────────────────►│
  │                              │                             │
  │◄──── { accessToken (15м),    │
  │        refreshToken (7д) } ──│
  │                              │
  │  GET /products               │
  │  Authorization: Bearer <at> ►│
  │                              │  jwt.verify(token)
  │                              │  → { userId, role, tenantId }
  │                              │
  │◄──── { data: [...] } ────────│
```

**Access token** — живёт 15 минут, не хранится в базе, проверяется только подписью.

**Refresh token** — живёт 7 дней, хранится в таблице `refresh_tokens`.
При использовании старый отзывается, выдаётся новый (ротация токенов).
При logout — помечается `isRevoked = true`.

---

## Как работает атомарное перемещение товаров

Это самая сложная часть проекта. Проблема: если два менеджера одновременно
пытаются перевезти товар с одного склада, без защиты оба прочитают
`quantity = 100`, оба решат что можно перевезти 80 единиц, и итоге
на складе окажется -60 единиц. Это называется race condition.

**Решение — Redis Redlock + Prisma SERIALIZABLE транзакция:**

```
Запрос 1                    Redis                    PostgreSQL
    │                          │                          │
    │  LOCK loc001 (10 сек)    │                          │
    │ ─────────────────────── ►│                          │
    │◄──── lock acquired ──────│                          │
    │                          │                          │
    │  BEGIN TRANSACTION (SERIALIZABLE)                   │
    │ ──────────────────────────────────────────────────► │
    │                          │                          │
    │  SELECT inventory WHERE productId=X, locationId=loc001
    │ ──────────────────────────────────────────────────► │
    │◄────────── { quantity: 100, reservedQty: 0 } ───────│
    │                          │                          │
    │  availableQty = 100 - 0 = 100                       │
    │  requested = 80 → OK                                │
    │                          │                          │
    │  UPDATE SET reservedQty += 80                       │
    │  INSERT transfer (status=PENDING)                   │
    │ ──────────────────────────────────────────────────► │
    │                          │                          │
    │  COMMIT                                             │
    │ ──────────────────────────────────────────────────► │
    │                          │                          │
    │  UNLOCK loc001           │                          │
    │ ─────────────────────── ►│                          │
```

Пока Запрос 1 держит lock, Запрос 2 ждёт у Redis. Как только lock освободится,
Запрос 2 читает актуальные данные: `reservedQty = 80`, `availableQty = 20`.
Если запрашивает больше 20 — получает ошибку 409.

Код находится в файле `src/services/transferService.js`, помечен комментарием
`// COMPLEXITY_REQ_1`.

---

## Как работает автоматическое снижение цен (Dead Stock Decay)

Каждый час запускается фоновая задача (node-cron). Она ищет товары,
которые слишком долго лежат на складе, и снижает их цену.

**Алгоритм:**
```
Каждый час:
  Для каждого тенанта с активным DeadStockRule:
    Найти InventoryItems WHERE:
      - arrivedAt <= сегодня - daysThreshold (например, 30 дней)
      - lastDecayAt <= сейчас - intervalHours (например, 72 часа назад)

    Для каждого такого товара:
      newDiscountPct = min(currentDiscountPct + decayPct, maxDiscountPct)
      newPrice = basePrice × (1 - newDiscountPct / 100)

      Если newDiscountPct >= maxDiscountPct:
        status = 'DEAD_STOCK'

      Обновить: discountPct, currentPrice, lastDecayAt, status
      Записать в audit_log
```

**Пример для товара BOX-001 (basePrice = 800 тг):**
```
День 30:  discountPct = 0%  → цена 800.00 тг
День 30:  первый decay → discountPct = 10% → цена 720.00 тг
День 33:  второй decay → discountPct = 20% → цена 640.00 тг
День 36:  третий decay → discountPct = 30% → цена 560.00 тг
...
День 57:  discountPct = 80% (макс) → цена 160.00 тг → status = DEAD_STOCK
```

Правила конфигурируются через таблицу `dead_stock_rules` — не захардкожены.
Код: `src/services/deadStockService.js`, помечен `// COMPLEXITY_REQ_2`.

---

## Как работает мультиарендность (multi-tenancy)

Все данные хранятся в одной базе данных. Изоляция реализована через
поле `tenantId` в каждой таблице.

**Защита на уровне middleware:**
```javascript
// src/middleware/tenantIsolation.js
// tenantId берётся из JWT токена — клиент не может подделать
req.tenantId = req.user.tenantId;
```

**Защита на уровне сервиса:**
```javascript
// Каждый запрос к БД включает tenantId фильтр
// COMPLEXITY_REQ_3: tenant isolation
await prisma.product.findMany({
  where: {
    tenantId: tenantId,  // ← всегда присутствует
    isActive: true,
  }
});
```

Даже если пользователь угадает ID продукта из другого тенанта,
сервис не найдёт его — потому что `tenantId` не совпадёт.

---

## Как работает пагинация (cursor-based)

Вместо стандартного OFFSET используется курсор. Почему:

```
OFFSET пагинация (плохо):
  SELECT * FROM products LIMIT 20 OFFSET 10000
  → PostgreSQL сканирует 10020 строк, возвращает 20
  → На складе с 500 000 товаров — очень медленно

Cursor пагинация (хорошо):
  SELECT * FROM products
  WHERE (createdAt, id) < ('2024-01-15', 'clr123...')
  ORDER BY createdAt DESC, id DESC
  LIMIT 20
  → PostgreSQL прыгает сразу к нужной позиции по индексу
  → Одинаково быстро на любой странице
```

**Как это выглядит в API:**
```
Первый запрос:
GET /products?limit=20
→ { data: [...20 товаров], meta: { hasMore: true, nextCursor: "eyJpZ..." } }

Второй запрос (следующая страница):
GET /products?limit=20&cursor=eyJpZ...
→ { data: [...следующие 20], meta: { hasMore: false, nextCursor: null } }
```

Курсор — это base64 строка, внутри которой зашифровано `{ id, createdAt }` последнего элемента.

---

## Безопасность

### JWT и токены
- Access token живёт 15 минут — короткое время снижает риск кражи
- Refresh token хранится в БД — можно отозвать мгновенно
- При использовании refresh token он ротируется — нельзя использовать дважды
- Секреты JWT минимум 32 символа, проверяются при старте сервера

### Защита паролей
- Пароль никогда не хранится в открытом виде
- bcrypt с cost factor 12 — ~250мс на хеширование
- Это делает брутфорс практически невозможным

### Rate Limiting
- Auth endpoints (login, register): максимум 5 запросов в минуту с одного IP
- Реализован через Redis sorted set (скользящее окно)
- При превышении → 429 Too Many Requests с полем retryAfterSeconds

### RBAC (контроль доступа по ролям)
```
Слой 1: authMiddleware     — 401 если нет/невалидный JWT
Слой 2: requireRole(...)   — 403 если роль недостаточна
Слой 3: tenantIsolation    — 403 если нет tenantId в токене
Слой 4: сервис             — 404 если ресурс не найден в этом тенанте
```

### Нет SQL инъекций
Весь доступ к БД через Prisma ORM. Prisma использует prepared statements —
пользовательский ввод никогда не подставляется в SQL строку напрямую.

---

## Запуск проекта

### Требования
- Node.js 20+
- Docker Desktop

### Шаги

```bash
# 1. Перейти в папку проекта
cd /Users/medetbekkozhakhmetov/Desktop/BackendFinalproject/leanstock

# 2. Запустить PostgreSQL и Redis
docker compose up -d

# 3. Установить зависимости
npm install

# 4. Сгенерировать Prisma клиент
npm run prisma:generate

# 5. Создать таблицы в БД (введи имя: initial_schema)
npm run migrate

# 6. Заполнить тестовыми данными
node prisma/seed.js

# 7. Запустить сервер
npm run dev
```

### Что появится в терминале
```
PostgreSQL connected
Redis connected
LeanStock API running on port 3000 [development]
Swagger UI: http://localhost:3000/api/docs
[DeadStockDecay] Cron job registered — runs every hour at :00
```

### Полезные адреса
- **API**: `http://localhost:3000/api/v1`
- **Swagger UI**: `http://localhost:3000/api/docs`
- **Prisma Studio** (просмотр БД): `npx prisma studio` → `http://localhost:5555`
- **Health check**: `http://localhost:3000/health`

---

## Тестирование

### Unit тесты (без базы данных)
```bash
npm run test:unit
```
Проверяют:
- Формулу расчёта скидки `calculateDecay()`
- Кодирование/декодирование cursor для пагинации

### Интеграционные тесты (с реальной БД)
```bash
npm run test:integration
```
Проверяют:
- Полный цикл аутентификации (register → login → refresh → logout)
- Невозможность oversell — два одновременных запроса не могут продать больше, чем есть
- Атомарное перемещение инвентаря
- Tenant isolation — тенант B не видит данные тенанта A
- RBAC — 403 для неправильной роли, 401 без токена

---

## Тестовые данные (после seed)

| Роль | Email | Пароль |
|------|-------|--------|
| TenantAdmin | admin@acme.com | Secure#Admin1 |
| WarehouseManager | manager@acme.com | Secure#Pass1 |
| Viewer | viewer@acme.com | Secure#View1 |

| Склад | ID |
|-------|-----|
| Главный склад | loc001 |
| Филиал | loc002 |

| Товар | SKU | Количество | Примечание |
|-------|-----|-----------|------------|
| Стеллаж стальной | SHELF-001 | 100 шт на loc001 | Свежий |
| Паллет деревянный | PALLET-001 | 200 шт на loc001 | Свежий |
| Коробка картонная | BOX-001 | 50 шт на loc001 | 45 дней на складе, уже со скидкой 30% |

Коробки специально созданы с arrivedAt = 45 дней назад и discountPct = 30%,
чтобы сразу был виден результат dead stock decay в отчёте.

---

## Postman коллекция

Файл `LeanStock.postman_collection.json` в корне проекта.

**Импорт**: Postman → Import → перетащить файл.

Запросы выполнять по порядку сверху вниз внутри каждой папки.
Токены и ID сохраняются автоматически через Test Scripts.

---

## Задания

### Задание 1 — Техническая спецификация (папка specs/)
Написана до кода как "чертёж" проекта. 6 документов:
1. features-specification.txt — что делает система
2. architecture.txt — как она устроена
3. database-schema.txt — схема БД
4. openapi.yaml — документация всех API эндпоинтов
5. security-analysis.txt — анализ угроз безопасности
6. project-structure.txt — структура файлов

### Задание 2 — Реализация Sprint 1 (папка leanstock/)
Реализованы обязательные требования:
- Полная аутентификация (register/login/logout/refresh + RBAC + rate limiting)
- Мультитенантный каталог продуктов с cursor пагинацией
- Атомарное перемещение инвентаря (Redis Redlock + SERIALIZABLE транзакция)
- Автоматическое снижение цен залежавшихся товаров (node-cron + конфигурируемые правила)
- Swagger UI с документацией
- Unit и интеграционные тесты
- CI/CD pipeline (GitHub Actions)
