# Гид PRO ГОСТ ISO/IEC 17025-2019

Адаптивное PWA-приложение для экспертного сообщества испытательных лабораторий.

## Возможности

- Главная страница, регистрация, вход, личный кабинет
- 22 тематических чата по разделам ГОСТ ISO/IEC 17025-2019 (интерфейс в стиле Telegram)
- Магазин цифровых товаров и PRO-подписки
- Корзина и оплата через ЮKassa
- Админ-панель (пользователи, чаты, товары, заказы, платежи)
- PWA с установкой на главный экран телефона
- Адаптивный дизайн для ПК, планшетов, Android и iPhone

## Быстрый старт

```bash
# 1. PostgreSQL
docker compose up -d

# 2. Настройка
cp server/.env.example server/.env

# 3. Установка
npm run install:all
npm run db:migrate
npm run db:seed

# 4. Запуск
npm run dev
```

- Фронтенд: http://localhost:5173
- API: http://localhost:3001

## Переменные окружения

См. `server/.env.example` и подробную инструкцию в [DEPLOYMENT.md](./DEPLOYMENT.md).

| Группа | Переменные |
|--------|------------|
| Сервер | `PORT`, `NODE_ENV`, `JWT_SECRET`, `CLIENT_URL` |
| База данных | `DATABASE_URL` |
| ЮKassa | `YOOKASSA_SHOP_ID`, `YOOKASSA_SECRET_KEY` |
| Админ | `ADMIN_EMAIL`, `ADMIN_PASSWORD` |

## Развёртывание на VPS

Полная инструкция: **[DEPLOYMENT.md](./DEPLOYMENT.md)**

## Стек

- **Frontend:** React 18, Vite, PWA (vite-plugin-pwa)
- **Backend:** Node.js, Express
- **БД:** PostgreSQL
- **Оплата:** ЮKassa API
- **Файлы:** локальное хранилище (multer)

## Структура проекта

```
├── client/          # React PWA фронтенд
├── server/          # Express API
├── docker-compose.yml
├── ecosystem.config.cjs  # PM2
├── DEPLOYMENT.md    # Инструкция по деплою
└── README.md
```
