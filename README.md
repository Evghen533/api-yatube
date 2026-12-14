# Yatube API

REST API для социальной сети Yatube, позволяющий управлять публикациями, сообществами (группами) и комментариями через HTTP-запросы. Аутентификация пользователей реализована на базе токенов (`TokenAuthentication`).

## Технологии
* Python 3.11
* Django 3.2
* Django REST Framework 3.12

## Запуск проекта локально

1. Клонируйте репозиторий и перейдите в директорию проекта:
```bash
git clone https://github.com/Evghen533/api_yatube.git
cd api_yatube
```

2. Создайте и активируйте виртуальное окружение:
```bash
python -m venv venv
source venv/Scripts/activate  # для Windows (Git Bash)
# source venv/bin/activate    # для Linux/macOS
```

3. Установите зависимости из файла `requirements.txt`:
```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

4. Перейдите в папку с `manage.py`, выполните миграции и запустите сервер:
```bash
cd yatube_api
python manage.py migrate
python manage.py runserver
```

После запуска API будет доступно по адресу `http://127.0.0`.

## Примеры запросов к API

### Получение токена
Отправьте `POST`-запрос на `/api/v1/api-token-auth/` с логином и паролем существующего пользователя:

**Запрос:**
```json
{
    "username": "ivan_ivanov",
    "password": "MySecretPassword123"
}
```

**Ответ (`200 OK`):**
```json
{
    "token": "9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b"
}
```
*Полученный токен необходимо передавать в заголовке каждого последующего запроса: `Authorization: Token 9944b09199c62bcf9418ad846dd0e4bbdfc6ee4b`.*

---

### Создание новой публикации
`POST /api/v1/posts/`

**Запрос:**
```json
{
    "text": "Тестовая запись через API Yatube",
    "group": 1
}
```

**Ответ (`201 Created`):**
```json
{
    "id": 1,
    "text": "Тестовая запись через API Yatube",
    "author": "ivan_ivanov",
    "image": null,
    "group": 1,
    "pub_date": "2026-12-14T11:30:00.123456Z"
}
```

---

### Получение списка комментариев к посту
`GET /api/v1/posts/1/comments/`

**Ответ (`200 OK`):**
```json
[
    {
        "id": 1,
        "author": "ivan_ivanov",
        "post": 1,
        "text": "Отличный пост!",
        "created": "2026-12-14T11:35:10.654321Z"
    }
]
```

## Основные эндпоинты
* `POST /api/v1/api-token-auth/` — получение токена аутентификации.
* `GET, POST /api/v1/posts/` — получение списка постов или создание нового.
* `GET, PUT, PATCH, DELETE /api/v1/posts/{id}/` — работа с конкретным постом.
* `GET /api/v1/groups/` — список всех доступных групп.
* `GET /api/v1/groups/{id}/` — информация о конкретной группе.
* `GET, POST /api/v1/posts/{post_id}/comments/` — список комментариев поста или добавление нового.
* `GET, PUT, PATCH, DELETE /api/v1/posts/{post_id}/comments/{id}/` — работа с конкретным комментарием.

## Автор
[Evghen Sokolov]
