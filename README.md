<img width="1004" height="504" alt="image" src="https://github.com/user-attachments/assets/d4cbb7f8-eb53-4499-99b2-5d172b0f2916" />
<img width="960" height="475" alt="image" src="https://github.com/user-attachments/assets/979f08b4-2385-4073-ab15-0156e25eb9dc" />
<img width="894" height="448" alt="image" src="https://github.com/user-attachments/assets/4968aafd-3c95-4591-b2f4-b1de74767fef" />

# lab3_Dawam_A_K

**ИМЯ**: Давам Алгар Кабирул  
**ИСУ**: 408516  
**Группа**: N3346  
**Поток**: WebПрог_ТЗИ_N3 1.3  

# News API с Аутентификацией и Кэшированием Redis

FastAPI-платформа для новостей с аутентификацией пользователей, авторизацией и кэшированием Redis для повышения производительности.

## 🚀 Возможности

- **Аутентификация пользователей**: На основе JWT-токенов с refresh-токенами
- **Авторизация**: Контроль доступа на основе ролей (Админ/Пользователь)
- **Кэширование Redis**: Теплый кэш для новостей и данных пользователей
- **Интеграция OAuth**: Поддержка GitHub OAuth
- **RESTful API**: Чистые REST-эндпоинты для всех операций
- **Асинхронные операции**: Полностью асинхронные операции с базой данных
- **PostgreSQL**: Надежная база данных с SQLAlchemy ORM
- **Миграции Alembic**: Контроль версий базы данных

## 🛠️ Технологический стек

- **Фреймворк**: FastAPI
- **База данных**: PostgreSQL с SQLAlchemy
- **Кэш**: Redis
- **Аутентификация**: JWT + OAuth2
- **Миграции**: Alembic
- **Асинхронный драйвер**: asyncpg

## 📦 Установка

1. **Клонируйте репозиторий**
   git clone <repository-url>
   cd lab3_Dawam_A_K

2. **Создайте виртуальное окружение**
   python -m venv .venv
   source .venv/bin/activate  # На Windows: .venv\Scripts\activate

3. **Установите зависимости**
   pip install -r requirements.txt

4. **Настройка окружения**
   
   Создайте файл `.env`:
   ```env
   DATABASE_URL=postgresql://username:password@localhost:5432/news_db
   REDIS_URL=redis://localhost:6379/0
   SECRET_KEY=your-super-secret-key-change-in-production
   ALGORITHM=HS256
   ACCESS_TOKEN_EXPIRE_MINUTES=30
   REFRESH_TOKEN_EXPIRE_DAYS=7
   GITHUB_CLIENT_ID=your-github-client-id
   GITHUB_CLIENT_SECRET=your-github-client-secret
   ```

6. **Настройка базы данных**
   alembic upgrade head

7. **Запустите приложение**
   uvicorn app.main:app --reload --port 8000

## 🗄️ Схема базы данных

### Таблица Users
- id: Первичный ключ
- name: Полное имя пользователя
- email: Уникальный email адрес
- password_hash: Хешированный пароль (nullable для OAuth пользователей)
- is_admin: Флаг административных привилегий
- github_id: Уникальный GitHub ID для OAuth пользователей
- avatar: URL аватарки
- registered_at: Временная метка создания аккаунта

### Таблица News
- id: Первичный ключ
- title: Заголовок новости
- content: JSON-блоки контента
- author_id: Внешний ключ к таблице users
- published_at: Временная метка публикации
- cover: URL обложки

### Таблица Comments
- id: Первичный ключ
- text: Содержание комментария
- news_id: Внешний ключ к таблице news
- author_id: Внешний ключ к таблице users
- published_at: Временная метка комментария

## 🔐 API Эндпоинты

### Аутентификация
- POST /auth/register - Регистрация пользователя
- POST /auth/login - Вход пользователя
- POST /auth/refresh - Обновление access-токена
- POST /auth/logout - Выход пользователя
- GET /auth/sessions - Получение сессий пользователя
- GET /auth/github - Инициация GitHub OAuth
- GET /auth/github/callback - GitHub OAuth callback

### Пользователи
- GET /users/me - Получение информации о текущем пользователе
- GET /users/{user_id} - Получение пользователя по ID
- GET /users/ - Список пользователей (только для админов)
- POST /users/ - Создание пользователя (только для админов)
- PUT /users/{user_id} - Обновление пользователя
- DELETE /users/{user_id} - Удаление пользователя

### Новости
- GET /news/ - Список новостных статей
- GET /news/{news_id} - Получение новостной статьи
- POST /news/ - Создание новостной статьи
- PUT /news/{news_id} - Обновление новостной статьи
- DELETE /news/{news_id} - Удаление новостной статьи

### Комментарии
- GET /comments/ - Список комментариев
- GET /comments/{comment_id} - Получение комментария
- POST /comments/ - Создание комментария
- PUT /comments/{comment_id} - Обновление комментария
- DELETE /comments/{comment_id} - Удаление комментария

## 🗂️ Структура проекта

```
lab3_Dawam_A_K/
├── app/
│   ├── main.py                 # FastAPI приложение
│   ├── models.py               # SQLAlchemy модели
│   ├── schemas.py              # Pydantic схемы
│   ├── db.py                   # Конфигурация базы данных
│   ├── redis.py                # Redis клиент
│   ├── dependencies.py         # FastAPI зависимости
│   ├── config.py               # Конфигурация приложения
│   ├── cache.py                # Сервис кэширования
│   ├── auth_utils.py           # Утилиты аутентификации
│   ├── services/               # Слой бизнес-логики
│   │   ├── auth_service.py
│   │   ├── user_service.py
│   │   ├── news_service.py
│   │   └── comment_service.py
│   ├── crud/                   # Слой доступа к данным
│   │   ├── user.py
│   │   ├── news.py
│   │   └── comment.py
│   └── routers/                # API маршруты
│       ├── auth.py
│       ├── users.py
│       ├── news.py
│       └── comments.py
├── alembic/                    # Миграции базы данных
│   ├── versions/
│   └── env.py
├── docs/                       # Документация
│   ├── auth.md
│   └── db_redis.md
├── requirements.txt
└── alembic.ini
```

## 🧪 Тестирование

### Использование HTTPie или curl

1. **Регистрация нового пользователя**
   http POST http://localhost:8000/auth/register \
     name="John Doe" \
     email="john@example.com" \
     password="securepassword"

2. **Вход в систему**
   http POST http://localhost:8000/auth/login \
     email="john@example.com" \
     password="securepassword"

3. **Доступ к защищенному эндпоинту**
   http GET http://localhost:8000/users/me \
     "Authorization: Bearer <access_token>"

## 📊 Стратегия кэширования

- Кэш новостей: 5-минутный TTL с автоматической инвалидацией при обновлениях
- Кэш пользователей: 1-часовой TTL для часто запрашиваемых данных пользователей
- Кэш сессий: 7-дневный TTL для сессий refresh-токенов
- Read-Through: Промахи кэша автоматически заполняются из базы данных
- Write-Through: Обновления автоматически обновляют кэш

## 🔒 Функции безопасности

- Аутентификация на основе JWT-токенов
- Хеширование паролей с помощью Argon2
- Авторизация на основе ролей
- Защита CORS
- Валидация входных данных с Pydantic
- Требования к безопасности паролей

## 📈 Производительность

- Асинхронные операции с базой данных
- Кэширование Redis для частых запросов
- Пул соединений
- Эффективная оптимизация запросов

## 🚨 Обработка ошибок

- Стандартизированные ответы об ошибках
- Детальное логирование
- Graceful degradation
- Комплексная валидация

## 📝 Лицензия
Этот проект является учебной работой для ИТМО.
