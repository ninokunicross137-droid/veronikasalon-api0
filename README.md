# Veronika Salon API

Backend сервиса онлайн-записи салона на **Node.js, Express и PostgreSQL**.

## Возможности

- REST API для записи клиентов.
- Проверка доступности времени и расписания.
- Хранение записей в PostgreSQL.
- Административный интерфейс по маршруту `/admin`.
- Защищённый доступ к списку записей через `ADMIN_TOKEN`.
- Email-уведомления о новых записях через Resend (при настройке ключа и отправителя).

## Стек

![Node.js](https://img.shields.io/badge/Node.js-22+-339933?logo=node.js&logoColor=white)
![Express](https://img.shields.io/badge/Express-4-000000?logo=express&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white)

## Запуск

Требуется Node.js 22+ и PostgreSQL.

```bash
npm install
npm start
```

Проверка синтаксиса:

```bash
npm run check
```

## Настройка окружения

Создайте переменные в панели хостинга:

- `DATABASE_URL` — строка подключения PostgreSQL.
- `ADMIN_TOKEN` — секретный ключ администратора длиной не менее 24 символов.
- `CLIENT_ORIGIN` — origin фронтенда, например `https://example.com`.
- `PORT` — порт приложения (если хостинг не задаёт его автоматически).
- `RESEND_API_KEY` — ключ API Resend для уведомлений.
- `EMAIL_FROM` — подтверждённый адрес отправителя.
- `BOOKING_EMAIL_TO` — адрес получения уведомлений (необязательно).

**Никогда не коммитьте секреты, пароли или реальные данные клиентов.**

## Проверка после деплоя

- `GET /api/health` — проверка сервера и PostgreSQL.
- `/admin` — административная панель.
- `GET /api/slots?date=YYYY-MM-DD&service=color` — свободные слоты.
- `POST /api/bookings` — создание записи.

Фронтенд размещается отдельно. В его `index.html` задайте `window.VERONIKA_API_URL` равным публичному адресу API без завершающего слэша.

## Примечание

Проект предназначен для разработки и обучения. Перед реальным запуском проверьте расписание, CORS, защиту персональных данных и настройки email-провайдера.
