# Django Project

## Описание

Это проект блога на Django.

## Функции

- Регистрация и авторизация
- Создание, редактирование и удаление постов
- Просмотр списка постов, деталей поста и поиск
- Редактирование профиля
- Возможность оставлять комментарии

## Установка и настройка

### Клонирование репозитория
``` bash
git clone https://github.com/project-name-link.git
cd django_SW
```

### Создание виртуального окружения
```bash
python -m venv venv
source venv/bin/activate
venv/Scripts/activate # Для линукса
```
### Установка зависимостей
```bash
pip install -r requirement.txt
```

### Применение миграций
```bash
python manage.py migrate
```

### Создание суперпользователя
```bash
python manage.py createsupetuser
```
### Запуск сервера
```bash
python manage.py runserver
```
### Основные страницы

- Главная страница: http://127.0.0.1:8000/
- Детали поста: http://127.0.0.1:8000/detail/<id/>
- Создание поста: http://127.0.0.1:8000/create/
- Редактирование поста: http://127.0.0.1:8000/update/<id/>
- Профиль пользователя: http://127.0.0.1:8000/profile/

### Тестирование
``` bash
python manage.py test blog
```

### Тестирование