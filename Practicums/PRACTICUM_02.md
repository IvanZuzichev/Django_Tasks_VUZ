# Практическое занятие 2

## Тема: Маршрутизация и представления (Views). Структура Django-приложения

**Дисциплина:** Технологии разработки веб-приложений на Django  
**Стек курса:** см. [COURSE.md](COURSE.md) (Python 3.11+, Django 5.1.x)  
**Формат:** практическая работа (≈ 90–120 минут)  
**Результат:** Django-приложение с несколькими страницами, подключённое через `include()`

**Предварительно:** выполнена практическая работа 1.

**Канон URL:** монтируйте `pages` в **корень** (`path("", include("pages.urls"))`). Префикс `/pages/` — только по согласованию с преподавателем ([COURSE.md](COURSE.md)).

---

## 1. Цели занятия

После выполнения работы студент должен:

1. Объяснить, чем **проект (project)** отличается от **приложения (app)**.
2. Создать приложение `startapp` и зарегистрировать его в `INSTALLED_APPS`.
3. Организовать **function-based views** (FBV) и связать их с URL.
4. Использовать `include()` для URL приложения.
5. Задать **именованные маршруты** (`name=`) и применять `reverse()`.
6. Реализовать маршрут с **параметром в URL** (`<int:page_id>`).

---



## 2. Краткая теория и новые термины

> Сводный [GLOSSARY.md](GLOSSARY.md).

### 2.1. Проект и приложение


| Понятие     | Назначение                                                       |
| ----------- | ---------------------------------------------------------------- |
| **Project** | Конфигурация сайта: `settings.py`, корневой `urls.py`, WSGI/ASGI |
| **App**     | Модуль функциональности: страницы, блог, каталог                 |


Функциональность — в **app**, глобальные настройки — в **project**.

### 2.2. Цепочка обработки запроса

```text
HTTP-запрос → urls.py (проект) → urls.py (приложение) → view → HttpResponse
```



### 2.3. Function-Based View (FBV)

```python
def page(request):
    return HttpResponse("Текст ответа")
```

Аргумент `request` обязателен: метод GET/POST, параметры, пользователь и т.д.

### 2.4. Маршруты

```python
path("about/", views.about, name="about")
path("info/<int:page_id>/", views.info_page, name="info_page")
```

- `name="about"` — логическое имя маршрута (не путь к файлу).
- `<int:page_id>` — параметр из URL передаётся во view как `page_id`.



### 2.5. Именованные маршруты и функция `reverse`



#### Зачем нужны имена маршрутов (`name=`)

Имя маршрута позволяет ссылаться на URL **по логике**, а не по жёсткой строке:

1. **Не «зашивать» адреса в код.** Смена `"about/"` на `"o-proekte/"` в `urls.py` не ломает код, использующий имя `about`.
2. **Подготовка к шаблонам.** На практике 3: `{% url 'about' %}` — та же идея, что и `reverse`.
3. **Параметрические URL.** Для `info_page` адрес зависит от `page_id`; имя + `kwargs` однозначно задают путь.

Жёсткая запись `<a href="/about/">` на учебном проекте допустима, но при смене префикса (`/pages/`) все такие ссылки придётся править вручную.

#### Что такое `reverse`

`reverse` — функция из `django.urls`, которая по **имени маршрута** (и при необходимости **аргументам**) **строит строку URL**.

```python
from django.urls import reverse

reverse("about")                                    # например: "/about/"
reverse("info_page", kwargs={"page_id": 2})         # например: "/info/2/"
```


| Направление          | Вход           | Выход               |
| -------------------- | -------------- | ------------------- |
| Запрос в браузере    | Путь `/about/` | Django находит view |
| `reverse` **в коде** | Имя `"about"`  | Строка `/about/`    |


**Синтаксис:**

- без параметров: `reverse("about")`;
- с параметрами path: `reverse("info_page", kwargs={"page_id": 5})`.

При опечатке в имени или пропущенных `kwargs` Django выбросит `NoReverseMatch`.

#### Связь с `redirect`

```python
from django.shortcuts import redirect

return redirect("about")
```

`redirect("about")` использует тот же механизм имён маршрутов, что и `reverse`.

**Для отчёта (краткий ответ):**

> `reverse` — функция Django, которая по имени маршрута (`name` из `path`) строит строку URL. Она нужна, чтобы не прописывать пути вручную: при изменении URL в `urls.py` ссылки через имя маршрута остаются корректными. Для маршрутов с параметрами в `reverse` передают `kwargs` (например, `page_id=2` для `info_page`).

---



## 3. Исходное состояние

После практики 1:

```text
django-course/
├── venv/
├── manage.py
├── course_project/
│   ├── settings.py
│   ├── urls.py
│   └── views.py          # страница /about/ — переносим в app
└── requirements.txt
```

Логику из `course_project/views.py` переносят в новое приложение `pages`.

---



## 4. Пошаговое выполнение



### Шаг 0. Подготовка окружения

```bash
cd ~/django-course
source venv/bin/activate    # Windows: venv\Scripts\Activate.ps1
python manage.py check
```



### Шаг 1. Создать приложение `pages`

```bash
python manage.py startapp pages
```

Структура:

```text
pages/
├── __init__.py
├── admin.py
├── apps.py
├── models.py
├── tests.py
├── views.py
└── migrations/
    └── __init__.py
```



### Шаг 2. Зарегистрировать в `INSTALLED_APPS`

В `course_project/settings.py`:

```python
INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    "pages",
]
```

```bash
python manage.py check
```



### Шаг 3. Views в `pages/views.py`

```python
from django.http import HttpResponse
from django.urls import reverse


def index(request):
    about_url = reverse("about")
    info_url = reverse("info_page", kwargs={"page_id": 2})

    html = f"""
    <h1>Главная</h1>
    <p>Курс: Технологии разработки веб-приложений на Django.</p>
    <p><a href="{about_url}">О проекте</a> (ссылка через reverse)</p>
    <p><a href="{info_url}">Инфо #2</a> (reverse + kwargs)</p>
    <ul>
        <li><a href="/">Главная</a></li>
        <li><a href="/about/">О проекте</a></li>
        <li><a href="/contacts/">Контакты</a></li>
        <li><a href="/info/1/">Инфо #1</a></li>
    </ul>
    """
    return HttpResponse(html)


def about(request):
    html = """
    <h1>О проекте</h1>
    <p><strong>ФИО:</strong> Иванов Иван Иванович</p>
    <p><strong>Группа:</strong> ИВТ-401</p>
    <p>Учебный проект по Django. Практика 2: маршрутизация и views.</p>
    <p><a href="/">На главную</a></p>
    """
    return HttpResponse(html)


def contacts(request):
    html = """
    <h1>Контакты</h1>
    <p>Email: student@example.edu</p>
    <p>Telegram: @student_example</p>
    <p><a href="/">На главную</a></p>
    """
    return HttpResponse(html)


def info_page(request, page_id):
    html = f"""
    <h1>Информационная страница #{page_id}</h1>
    <p>Параметр <code>page_id={page_id}</code>.</p>
    <p><a href="/">На главную</a></p>
    """
    return HttpResponse(html)
```

Подставьте свои ФИО и группу в `about`.

### Шаг 4. Создать `pages/urls.py`

```python
from django.urls import path

from . import views

urlpatterns = [
    path("", views.index, name="index"),
    path("about/", views.about, name="about"),
    path("contacts/", views.contacts, name="contacts"),
    path("info/<int:page_id>/", views.info_page, name="info_page"),
]
```


| URL в браузере | path в app              | View        |
| -------------- | ----------------------- | ----------- |
| `/`            | `""`                    | `index`     |
| `/about/`      | `"about/"`              | `about`     |
| `/contacts/`   | `"contacts/"`           | `contacts`  |
| `/info/5/`     | `"info/<int:page_id>/"` | `info_page` |




### Шаг 5. Подключить в `course_project/urls.py`

```python
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("", include("pages.urls")),
]
```

Удалить старый маршрут `/about/` и импорт из `course_project.views` (практика 1). Файл `course_project/views.py` можно удалить.

**Не используйте** префикс `/pages/` без указания преподавателя — в курсе канон без префикса (см. [COURSE.md](COURSE.md)).

### Шаг 6. Запуск и тестирование

```bash
python manage.py runserver
```


| URL                                                                | Ожидание                        |
| ------------------------------------------------------------------ | ------------------------------- |
| [http://127.0.0.1:8000/](http://127.0.0.1:8000/)                   | Главная, ссылки через `reverse` |
| [http://127.0.0.1:8000/about/](http://127.0.0.1:8000/about/)       | О проекте                       |
| [http://127.0.0.1:8000/contacts/](http://127.0.0.1:8000/contacts/) | Контакты                        |
| [http://127.0.0.1:8000/info/1/](http://127.0.0.1:8000/info/1/)     | Страница #1                     |
| [http://127.0.0.1:8000/info/abc/](http://127.0.0.1:8000/info/abc/) | **404**                         |




### Шаг 7. Демонстрация `reverse` (обязательно)

На главной — минимум две ссылки через `reverse` (см. `index` в шаге 3):

1. маршрут без параметров — `about`;
2. с параметром — `info_page`, `kwargs={"page_id": 2}`.

**Проверка понимания:** смените в `urls.py` только `"about/"` на `"o-proekte/"` (имя `about` не менять). Ссылка через `reverse("about")` должна вести на новый адрес без правок в f-string, кроме уже использующего `reverse`.

В отчёте: чем ссылка через `reverse` отличается от `<a href="/about/">` (3–5 предложений).

---



## 5. Контрольные задания



### Задание A. Приложение и настройки

- [ ] `python manage.py startapp pages`
- [ ] `pages` в `INSTALLED_APPS`
- [ ] `python manage.py check` без ошибок



### Задание B. Страницы и views

- [ ] Главная, о проекте, контакты
- [ ] Логика в `pages/views.py`, ответы через `HttpResponse`



### Задание C. Маршрутизация

- [ ] `pages/urls.py` с `urlpatterns`
- [ ] `include("pages.urls")` в project `urls.py`
- [ ] У каждого `path` задано `name=`



### Задание D. Параметр в URL

- [ ] `info/<int:page_id>/` для целых чисел
- [ ] `/info/abc/` → 404



### Задание E. `reverse` и отчёт [REPORT_02.md](REPORT_TEMPLATE.md)

- [ ] На главной ссылки через `reverse` (с `kwargs` для `info_page`)
- [ ] Отчёт по [REPORT_TEMPLATE.md](REPORT_TEMPLATE.md):
  - дерево каталогов;
  - ответы: project vs app; `include()`; `name=`; `request`; **reverse** (§ 2.5);
  - скриншоты + 404 для `/info/abc/`;
  - таблица маршрутов:


| URL                    | name        | View                    | Назначение   |
| ---------------------- | ----------- | ----------------------- | ------------ |
| `/`                    | `index`     | `pages.views.index`     | Главная      |
| `/about/`              | `about`     | `pages.views.about`     | О проекте    |
| `/contacts/`           | `contacts`  | `pages.views.contacts`  | Контакты     |
| `/info/<int:page_id>/` | `info_page` | `pages.views.info_page` | Параметр URL |


---



## 6. Критерии оценки (пример)

| Критерий                              | Доля |
| ------------------------------------- | ---- |
| App, `INSTALLED_APPS`                 | 15%  |
| Три страницы, корректные views        | 25%  |
| `include()`, `pages/urls.py`, `name=` | 25%  |
| `info/<int:page_id>/`                 | 15%  |
| `reverse`, отчёт, скриншоты           | 20%  |


---



## 7. Типичные ошибки


| Проблема                  | Причина                         | Решение                                             |
| ------------------------- | ------------------------------- | --------------------------------------------------- |
| `No module named 'pages'` | Неверная папка                  | `startapp` из каталога с `manage.py`                |
| App не видно              | Нет в `INSTALLED_APPS`          | Добавить `"pages"`                                  |
| 404 на всех страницах     | Нет `include`                   | Проверить `course_project/urls.py`                  |
| `missing page_id`         | Имя ≠ аргумент view             | `<int:page_id>` и `def info_page(request, page_id)` |
| Дубль `/about/`           | Старый URL в project            | Убрать practicum 1 из `course_project/urls.py`      |
| `NoReverseMatch`          | Опечатка в `name`, нет `kwargs` | Сверить `urls.py` и `reverse(...)`                  |


---



## 8. Домашнее задание (опционально)

1. Страница `/version/` с `django.get_version()` в view.
2. `app_name = "pages"` и `reverse("pages:about")`.
3. Документация: [URL dispatcher](https://docs.djangoproject.com/en/stable/topics/http/urls/).

---



## 9. Шпаргалка команд

```bash
cd ~/django-course
source venv/bin/activate
python manage.py startapp pages
python manage.py check
python manage.py runserver
```

---



## 10. Связь с практикой 3

HTML из `HttpResponse` перенесёте в **шаблоны** (`render`, `base.html`), ссылки — на `{% url 'about' %}` вместо жёстких путей. Убедитесь, что в `course_project/urls.py` нет дубля `/about/` из практики 1.