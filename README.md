# Personal_App
## Установка и запуск проекта
### 1 Cкачать Python 3.10
```terminal
py install 3.10
```
### 2 Создать виртуальное окружение
```terminal
py -3.10 -m venv venv
venv\Scripts\activate
```
### Скачать все библиотеки из файла requirements.txt
```terminal
pip install -r requirements.txt
```
### Создать/Загрузить БД

#### Создать
Если нужна пустая база данных:
```terminal
python manage.py migrate
python manage.py createsuperuser
```
#### Загрузить
Вытащить из Zip-файла БД и медиа папку и перенести в корневую папку.
### Запуск сайта
Для того, чтобы сайт начал работать:
```terminal
python manage.py runserver
```
## Демонстрация сайта
### Вход на сайт
![mygif](https://github.com/user-attachments/assets/be851ecc-90d2-499a-8dc3-ec773fa31317)
### Новости
![mygif](https://github.com/user-attachments/assets/747182d7-f9cf-4a13-901b-ede81771b972)
### Мероприятия
![mygif](https://github.com/user-attachments/assets/a93e2221-4580-4cef-ae37-9daceacfa34c)
### Пользователи
![mygif](https://github.com/user-attachments/assets/837af00f-d22f-43c1-a368-ac15f441f1c6)
### Система добавления мероприятий
![mygif](https://github.com/user-attachments/assets/8670d9f5-5e38-45ca-a437-78ebd493a0d0)
___