# Инструкция по развёртыванию на VPS (РФ)

Полное руководство по запуску **Гид PRO ГОСТ ISO/IEC 17025-2019** на сервере в России.

## Требования к серверу

| Параметр | Минимум |
|----------|---------|
| ОС | Ubuntu 22.04 / Debian 12 |
| RAM | 2 ГБ |
| CPU | 1 ядро |
| Диск | 20 ГБ |
| ПО | Node.js 20+, PostgreSQL 16, Nginx, PM2 |

Все сервисы работают на территории РФ без VPN:
- PostgreSQL — локально на сервере
- ЮKassa — российский платёжный агрегатор
- Файлы — локальное хранилище на диске сервера

---

## 1. Подготовка сервера

```bash
# Обновление системы
sudo apt update && sudo apt upgrade -y

# Node.js 20
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# PostgreSQL
sudo apt install -y postgresql postgresql-contrib

# Nginx и PM2
sudo apt install -y nginx
sudo npm install -g pm2
```

---

## 2. База данных PostgreSQL

```bash
sudo -u postgres psql
```

```sql
CREATE USER gost_user WITH PASSWORD 'надёжный_пароль';
CREATE DATABASE gost_guide_pro OWNER gost_user;
GRANT ALL PRIVILEGES ON DATABASE gost_guide_pro TO gost_user;
\q
```

---

## 3. Загрузка проекта

```bash
cd /var/www
sudo mkdir gost-guide-pro
sudo chown $USER:$USER gost-guide-pro
cd gost-guide-pro

# Скопируйте файлы проекта (git clone, scp, rsync)
git clone <ваш-репозиторий> .
# или: scp -r ./new_chat_1/* user@server:/var/www/gost-guide-pro/
```

---

## 4. Переменные окружения

Создайте файл `server/.env` на основе `server/.env.example`:

```bash
cp server/.env.example server/.env
nano server/.env
```

### Обязательные переменные

| Переменная | Описание | Пример |
|------------|----------|--------|
| `PORT` | Порт Node.js API | `3001` |
| `NODE_ENV` | Режим работы | `production` |
| `JWT_SECRET` | Секрет для JWT-токенов (мин. 32 символа) | `a8f3k9...случайная_строка` |
| `CLIENT_URL` | Публичный URL сайта | `https://gost-guide.ru` |
| `DATABASE_URL` | Строка подключения PostgreSQL | `postgresql://gost_user:пароль@localhost:5432/gost_guide_pro` |

### ЮKassa

| Переменная | Описание | Где получить |
|------------|----------|--------------|
| `YOOKASSA_SHOP_ID` | Идентификатор магазина | [Личный кабинет ЮKassa](https://yookassa.ru/) → Настройки → shopId |
| `YOOKASSA_SECRET_KEY` | Секретный ключ API | ЮKassa → Интеграция → Секретный ключ |

> Для тестирования используйте тестовый магазин ЮKassa. В тестовом режиме оплата проходит без реальных списаний.

### Администратор (создаётся при seed)

| Переменная | Описание | По умолчанию |
|------------|----------|--------------|
| `ADMIN_EMAIL` | Email администратора | `admin@gost-guide.ru` |
| `ADMIN_PASSWORD` | Пароль администратора | `Admin123!` |

> **Обязательно смените пароль администратора после первого входа!**

### Файлы

| Переменная | Описание | По умолчанию |
|------------|----------|--------------|
| `UPLOAD_DIR` | Папка для загруженных файлов | `uploads` |

---

## 5. Установка и сборка

```bash
# Установка зависимостей
npm run install:all

# Миграции и начальные данные
npm run db:migrate
npm run db:seed

# Сборка фронтенда (PWA)
npm run build
```

---

## 6. Запуск через PM2

```bash
# Запуск сервера (отдаёт API + собранный фронтенд)
pm2 start ecosystem.config.cjs
pm2 save
pm2 startup
```

Проверка:
```bash
curl http://localhost:3001/api/health
```

---

## 7. Nginx (обратный прокси + HTTPS)

```bash
sudo nano /etc/nginx/sites-available/gost-guide
```

```nginx
server {
    listen 80;
    server_name gost-guide.ru www.gost-guide.ru;
    return 301 https://$server_name$request_uri;
}

server {
    listen 443 ssl http2;
    server_name gost-guide.ru www.gost-guide.ru;

    ssl_certificate /etc/letsencrypt/live/gost-guide.ru/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/gost-guide.ru/privkey.pem;

    client_max_body_size 50M;

    location / {
        proxy_pass http://127.0.0.1:3001;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_cache_bypass $http_upgrade;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/gost-guide /etc/nginx/sites-enabled/
sudo certbot --nginx -d gost-guide.ru -d www.gost-guide.ru
sudo nginx -t && sudo systemctl reload nginx
```

---

## 8. Настройка ЮKassa

1. Зарегистрируйтесь на [yookassa.ru](https://yookassa.ru/)
2. Создайте магазин и получите `shopId` и `secretKey`
3. В настройках магазина укажите URL возврата: `https://ваш-домен.ru/payment/return`
4. Заполните `YOOKASSA_SHOP_ID` и `YOOKASSA_SECRET_KEY` в `server/.env`
5. Перезапустите сервер: `pm2 restart gost-guide-pro`

### Логика оплаты

- **Цифровой товар** — после оплаты файл доступен для скачивания в личном кабинете
- **Подписка PRO** — после оплаты автоматически присваивается роль `pro` на указанный срок
- **Ручная выдача PRO** — администратор может выдать/закрыть PRO в админ-панели

---

## 9. PWA — установка на телефон

После развёртывания на HTTPS-домене:

- **Android (Chrome):** меню → «Установить приложение» / «Добавить на главный экран»
- **iPhone (Safari):** кнопка «Поделиться» → «На экран Домой»

PWA работает в обычном браузере и как установленное приложение.

---

## 10. Резервное копирование

```bash
# База данных
pg_dump -U gost_user gost_guide_pro > backup_$(date +%Y%m%d).sql

# Файлы
tar -czf uploads_backup.tar.gz server/uploads/
```

---

## 11. Обновление приложения

```bash
cd /var/www/gost-guide-pro
git pull
npm run install:all
npm run db:migrate
npm run build
pm2 restart gost-guide-pro
```

---

## 12. Локальная разработка

```bash
# Запуск PostgreSQL через Docker
docker compose up -d

# Настройка
cp server/.env.example server/.env

# Установка
npm run install:all
npm run db:migrate
npm run db:seed

# Запуск (API :3001 + фронтенд :5173)
npm run dev
```

Откройте http://localhost:5173

**Вход администратора:** email и пароль из `ADMIN_EMAIL` / `ADMIN_PASSWORD`

---

## Роли пользователей

| Роль | Доступ |
|------|--------|
| Гость | Главная, магазин, регистрация, вход |
| Пользователь | + личный кабинет, корзина, покупки |
| PRO | + закрытые тематические чаты |
| Администратор | + полная админ-панель |

---

## Устранение неполадок

| Проблема | Решение |
|----------|---------|
| База недоступна | Проверьте `DATABASE_URL`, статус PostgreSQL: `sudo systemctl status postgresql` |
| Ошибка оплаты | Проверьте ключи ЮKassa, `CLIENT_URL` должен совпадать с доменом |
| Файлы не загружаются | Проверьте права на папку `server/uploads/`: `chmod 755 server/uploads` |
| PWA не устанавливается | Нужен HTTPS и корректный `manifest` (соберите фронтенд: `npm run build`) |
