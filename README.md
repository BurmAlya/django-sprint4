# Блогикум — Django, спринт 4

Публикации, категории, профили, комментарии, изображения, пагинация и авторизация.

## Запуск (Python 3.12)
1. Создать виртуальное окружение и активировать его.
2. Установить зависимости: `python -m pip install -r requirements.txt`.
3. Выполнить миграции: `python blogicum/manage.py migrate`.
4. При необходимости загрузить демонстрационные данные: `python blogicum/manage.py loaddata db.json`.
5. Запустить сервер: `python blogicum/manage.py runserver`.

Проверка: `python -m pytest`, `python -m flake8 blogicum`.

Настройки предназначены для локальной учебной разработки, не для production.
