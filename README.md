# ustoz.uz

Платформа поиска репетиторов (маркетплейс в стиле Preply). Готовый дизайн лендинга + **SQLite** + **Express API**.

## Быстрый старт

```bash
cd c:\Users\user\Desktop\ustoz.uz
npm install
copy .env.example .env
npm start
```

Откройте в браузере: **http://localhost:3000**

> Не открывайте `index.html` напрямую через `file://` — формы и статистика работают только через сервер.

## Структура

```
ustoz.uz/
├── server/
│   ├── index.js        # Запуск сервера
│   ├── app.js          # API + раздача статики
│   ├── db.js           # SQLite схема
│   ├── seed.js         # Начальные репетиторы
│   └── translations.js # i18n для API
├── data/ustoz.db       # База (создаётся автоматически)
├── ustoz.uz/           # Фронтенд (готовый дизайн)
│   ├── index.html
│   └── assets/js/
│       ├── api.js          # Клиент API
│       └── registration.js # Опросник + отправка на сервер
└── package.json
```

## База данных (SQLite)

| Таблица | Назначение |
|---------|------------|
| `users` | Пользователи (JWT auth) |
| `student_applications` | Анкеты учеников из модального опроса |
| `tutor_applications` | Анкеты репетиторов |
| `tutors` | Каталог репетиторов |
| `bookings` | Бронирования уроков |
| `reviews` | Отзывы |
| `messages` | Обращения с формы контакта |
| `subscribers` | Email-рассылка |

Пересоздать seed репетиторов: удалите `data/ustoz.db` и перезапустите `npm start`.

## API (основное)

| Метод | Путь | Описание |
|-------|------|----------|
| GET | `/health` | Статус сервера и БД |
| GET | `/api/stats` | Статистика для блока на главной |
| POST | `/api/applications/student` | Анкета ученика |
| POST | `/api/applications/tutor` | Анкета репетитора |
| POST | `/api/newsletter/subscribe` | Подписка в футере |
| GET | `/api/tutors` | Каталог с фильтрами |
| POST | `/api/tutors/match` | Подбор по опросу (язык, цель, бюджет, время) |
| GET | `/api/tutors/:id` | Профиль репетитора |
| POST | `/api/auth/register` | Регистрация |
| POST | `/api/auth/login` | Вход |
| POST | `/api/bookings` | Бронь (Bearer token) |
| POST | `/api/reviews` | Отзыв (Bearer token) |

### Пример: подбор репетиторов после опроса

```http
POST /api/tutors/match
Content-Type: application/json

{
  "language": "Ingliz tili",
  "goal": "Imtihonga tayyorgarlik",
  "budget": "50 000–100 000 so'm",
  "time": "Ertalab (8:00–12:00)"
}
```

## Переменные окружения (.env)

```
PORT=3000
JWT_SECRET=your_long_random_secret
ALLOWED_ORIGIN=http://localhost:3000
DB_PATH=./data/ustoz.db
```

## Связка с EduTech

Проект `EduTech` на рабочем столе — прототип каталога/календаря на чистом HTML.  
`ustoz.uz` — production-ready лендинг с тем же бизнес-логикой, но данные уже в БД и API.

Для страниц `tutor.html` / `dashboard.html` можно подключить `ustoz.uz/assets/js/api.js` и те же эндпоинты.
