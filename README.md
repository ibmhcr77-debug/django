# Блогикум. Часть 3. Доработка

Учебное Django-приложение с профилями, публикациями, изображениями и
комментариями. На главной, странице категории и в профиле вмещается до
10 публикаций. Автор может видеть свои отложенные и снятые с публикации записи.

## Запуск в Windows PowerShell

Выполните из корня проекта. Для зависимостей подходит Python 3.12.

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe blogicum\manage.py migrate
.\.venv\Scripts\python.exe blogicum\manage.py loaddata db.json
.\.venv\Scripts\python.exe blogicum\manage.py createsuperuser
.\.venv\Scripts\python.exe blogicum\manage.py runserver
```

Команда `loaddata` добавляет примеры для демонстрации. Выполняйте её один раз
на новой базе. На macOS и Linux создайте окружение через
`python3.12 -m venv .venv` и используйте `.venv/bin/python`.

Откройте ленту по адресу http://127.0.0.1:8000/ и админку по адресу
http://127.0.0.1:8000/admin/. Для проверки прав зарегистрируйте двух
пользователей и откройте их в разных браузерных профилях. Для первого поста
выберите категорию «Путешествия».

SQLite создаётся в `blogicum/db.sqlite3`. Загруженные изображения сохраняются
в `blogicum/media/`, письма для сброса пароля в `blogicum/sent_emails/`.
Эти локальные данные исключены из Git.

## Проверка

```powershell
.\.venv\Scripts\python.exe -m pytest
.\.venv\Scripts\python.exe blogicum\manage.py check
```

Встроенный сервер предназначен для локальной демонстрации. Результат
отправляется преподавателю ссылкой на репозиторий с исходниками.
