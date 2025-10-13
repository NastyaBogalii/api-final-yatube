# API для Yatube

[![Python](https://img.shields.io/badge/-Python-lightgrey)](https://www.python.org/) [![Django](https://img.shields.io/badge/-Django-lightgrey)](https://www.djangoproject.com/) [![Django REST framework](https://img.shields.io/badge/-Django%20REST%20framework-lightgrey)](https://www.django-rest-framework.org/) [![Pytest](https://img.shields.io/badge/-Pytest-lightgrey)](https://docs.pytest.org/en/6.2.x/)[![Postman](https://img.shields.io/badge/-Postman-lightgrey)](https://www.postman.com/) [![JWT + Djoser](https://img.shields.io/badge/-JWT%20%2B%20Djoser-lightgrey)](https://djoser.readthedocs.io/en/latest/introduction.html)
___
## Описание
API для проекта социальной сети Yatube. Проект реализован с помощью DRF.

## Доступный функционал
* Для аутентификации используются JWT-токены.
* У неаутентифицированных пользователей доступ к API должен быть только на чтение. Исключение — эндпоинт ```/follow/```: доступ к нему должен предоставляться только аутентифицированным пользователям.
* API позволяет осуществлять:
    * подписку на пользователей;
    * просмотр, создание, изменение и удаление публикаций;
    * просмотр списка групп и информации о группе по её id;
    * возможность добавления, редактирования, удаления своих комментариев и просмотр чужих.
* Создана фильтрация по полям.
* Cоздать группу можно через админ-зону.
* Аутентифицированным пользователям разрешено изменение и удаление своего контента, в остальных случаях доступ предоставляется только для чтения.

## Документация к API

 После запуска dev-сервера документация к API доступна по адресу:
 <http://127.0.0.1:8000/redoc/>


## Установка

1. Клонировать репозиторий:
    - Через HTTPS:
       ```python
       git clone https://github.com/NastyaBogalii/api-final-yatube.git
       ```
    - Через SSH ключ:
        ```python
        git clone git@github.com:NastyaBogalii/api-final-yatube.git
        ```

2. Перейти в папку с проектом:

   ```python
   cd api_yatube/
   ```

3. Установить виртуальное окружение для проекта:

   ```python
   python -m venv venv
   ```

4. Активировать виртуальное окружение для проекта:

   ```python
   # для OS Lunix и MacOS
   source venv/bin/activate

   # для OS Windows
   source venv/Scripts/activate
   ```

5. Установить зависимости:

   ```python
   python3 -m pip install --upgrade pip
   pip install -r requirements.txt
   ```

6. Выполнить миграции на уровне проекта:

   ```python
   cd yatube
   python3 manage.py makemigrations
   python3 manage.py migrate
   ```


## Аутентификация

1. Выполнить POST-запрос к ручке `http://localhost:8000/api/v1/token/` передав поля `username` и `password`.

2. Получить от API JWT-токен в формате:

   ```json
   {
     "refresh": "xxx",
     "access": "xxx"
   }
   ```

3. В поле `access` вернётся токен. Данные в поле `refresh` будут необходимы для обновления токена.

4. При отправке запроcов передать токен в заголовке `Authorization: Bearer <токен>`.


## Примеры запросов

1. 
  - Запрос: ```[POST] http://127.0.0.1:8000/api/v1/posts/```

  - Тело запроса:

```json
{
    "text": "string",
    "image": "string",
    "group": 0
}
```
  - Тело ответа:

```json
{
    "id": 0,
    "author": "string",
    "text": "string",
    "pub_date": "2022-08-06T10:59:31.721673Z",
    "image": "string",
    "group": 0
}
```

2. 
  - Запрос: ```[GET] http://127.0.0.1:8000/api/v1/posts/?limit=2&offset=1```

  - Ответ:

```json
{
    "count": 5,
    "next": "http://127.0.0.1:8000/api/v1/posts/?limit=2&offset=3",
    "previous": "http://127.0.0.1:8000/api/v1/posts/?limit=2",
    "results": [
        {
            "id": 2,
            "author": "string",
            "text": "string",
            "pub_date": "2022-08-06T10:01:17.273956Z",
            "image": "string",
            "group": 0
        },
        {
            "id": 3,
            "author": "string",
            "text": "string",
            "pub_date": "2022-08-06T10:42:39.095878Z",
            "image": "string",
            "group": 0
        }
    ]
}
```

### Публикация и получение комментариев к постам

1. 
  - Запрос: ```[GET] http://127.0.0.1:8000/api/v1/posts/1/comments/```

  - Ответ:

```json
[
    {
        "id": 1,
        "author": "string",
        "post": 1,
        "text": "string",
        "created": "2022-08-06T10:59:31.721673Z"
    }
]
```

2. 
  - Запрос: ```[POST] http://127.0.0.1:8000/api/v1/posts/1/comments/```

  - Тело запроса: 

```json
{
    "text": "1st comment"
}
```

  - Ответ:

```json
{
    "id": 1,
    "author": "string",
    "post": 1,
    "text": "string",
    "created": "2022-08-06T10:59:31.721673Z"
}
```

## Автор

 Богалий Анастасия (djessika1213@gmail.com)
