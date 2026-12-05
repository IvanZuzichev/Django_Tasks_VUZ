# Практическое занятие 3

## Тема: Шаблоны Django и статические файлы

**Дисциплина:** Технологии разработки веб-приложений на Django  
**Стек курса:** см. [COURSE.md](COURSE.md)  
**Формат:** практическая работа (≈ 90–120 минут)  
**Результат:** страницы приложения `pages` на HTML-шаблонах с общим оформлением (шапка, меню, подвал) и подключённым CSS

**Предварительно:** выполнены практические работы 1 и 2 (проект, приложение `pages`, несколько views и URL).

---

## 1. Цели занятия

После выполнения работы студент должен:

1. Объяснить роль **шаблона (template)** в архитектуре MVT и чем он отличается от **view**.
2. Использовать функцию `render()` и передавать данные в шаблон через **контекст (context)**.
3. Применять **язык шаблонов Django (DTL)**: переменные, циклы, условия.
4. Организовать **наследование шаблонов** (`{% extends %}`, `{% block %}`) и базовый layout.
5. Строить ссылки в HTML через `{% url %}`, а не жёсткие пути.
6. Подключить **статические файлы** (CSS) через `{% static %}` и настройки проекта.

---



## 2. Краткая теория и новые термины

> Сводный [GLOSSARY.md](GLOSSARY.md).

### 2.1. Шаблон (template)

**Шаблон** — файл с HTML-разметкой (обычно расширение `.html`), в котором есть места для подстановки данных и управляющие конструкции DTL.

**Зачем отделять шаблон от view:**

- **View** решает, *что* показать и *какие данные* нужны (логика).
- **Шаблон** описывает, *как это выглядит* в браузере (представление).

Так проще менять дизайн без переписывания Python-кода и наоборот.

На практиках 1–2 HTML был внутри `HttpResponse(...)` — это допустимо для демо, но в реальных проектах разметка живёт в шаблонах.

### 2.2. Язык шаблонов Django (DTL)

**DTL** (Django Template Language) — синтаксис тегов и переменных в `.html` файлах.


| Конструкция         | Назначение                              | Пример                                 |
| ------------------- | --------------------------------------- | -------------------------------------- |
| `{{ variable }}`    | Вывод значения из контекста             | `{{ student_name }}`                   |
| `{% tag %}`         | Логика шаблона (цикл, условие, include) | `{% if %}`, `{% for %}`                |
| `{{ value           | filter }}`                              | **Фильтр** — преобразование при выводе |
| `{# комментарий #}` | Комментарий, не попадает в HTML         | `{# меню #}`                           |


**Важно:** в шаблонах не пишут «тяжёлую» бизнес-логику — только отображение. Сложные вычисления делают во view или в моделях.

### 2.3. Контекст (context)

**Контекст** — словарь «имя → значение», который view передаёт шаблону. В шаблоне ключи доступны как переменные: ключ `page_title` → `{{ page_title }}`.

Пример во view:

```python
context = {
    "page_title": "О проекте",
    "student_name": "Иванов И. И.",
}
return render(request, "pages/about.html", context)
```

Django автоматически создаёт объект контекста; можно передать и простой `dict`.

### 2.4. Функция `render()`

`render(request, template_name, context)` — сокращение для:

1. найти шаблон по имени;
2. «отрисовать» его с контекстом;
3. вернуть готовый `HttpResponse` с HTML.

Импорт:

```python
from django.shortcuts import render
```

После перехода на шаблоны view обычно **не** импортирует `HttpResponse` для страниц (кроме особых случаев).

**`render()` vs `HttpResponse` (практики 1–2):**

| | `HttpResponse(html_string)` | `render(..., template, context)` |
|---|---------------------------|----------------------------------|
| HTML | Внутри Python-строки | В файле `.html` |
| Изменение вёрстки | Править view | Править шаблон |
| Данные | f-string / конкатенация | **Контекст** + `{{ }}` |

**Цепочка MVT на этой практике:**

```text
URL → view → render() → шаблон + контекст → HTML → браузер
```



### 2.5. Где Django ищет шаблоны

В `course_project/settings.py` блок `TEMPLATES` (создаётся при `startproject`):

- `DIRS` — дополнительные каталоги шаблонов проекта (часто `BASE_DIR / "templates"`).
- `APP_DIRS: True` — Django ищет папку `templates/` внутри каждого приложения из `INSTALLED_APPS`.

**Соглашение курса:** шаблоны приложения `pages` кладём в:

```text
pages/templates/pages/
```

Вложенная папка `pages/` нужна, чтобы имена вроде `about.html` из разных apps не пересекались. В `render` указывают полный путь: `"pages/about.html"`.

### 2.6. Наследование шаблонов (template inheritance)

**Наследование шаблонов** — способ описать общий каркас сайта один раз и переопределять только нужные части на каждой странице.

- `{% extends "pages/base.html" %}` — «эта страница строится на базе другого шаблона» (обычно **первая** строка файла).
- `{% block имя %} ... {% endblock %}` — именованная область, которую дочерний шаблон может **переопределить**.

В `base.html` задают общую структуру: `<html>`, шапку, меню, подвал. В `about.html` переопределяют блок, например `content`.

**Переопределение** — дочерний шаблон подставляет свой HTML вместо пустого или дефолтного блока родителя.

### 2.7. Тег `{% url %}`

`{% url 'name' %}` — построение URL по **имени маршрута** (`name=` из `urls.py`), аналог `reverse()` в Python, но в HTML.

```html
<a href="{% url 'about' %}">О проекте</a>
<a href="{% url 'info_page' page_id=2 %}">Инфо #2</a>
```

Имена должны совпадать с `name` в `pages/urls.py`. Так меню не ломается при смене путей в `urls.py`.

### 2.8. Статические файлы (static files)

**Статика** — ресурсы, которые отдаются «как есть», без генерации HTML на сервере: **CSS**, JavaScript, изображения, шрифты.

Отличие от шаблонов:


|           | Шаблоны                         | Статика                         |
| --------- | ------------------------------- | ------------------------------- |
| Обработка | Django подставляет данные (DTL) | Файл отдаётся браузеру напрямую |
| Примеры   | `.html`                         | `.css`, `.js`, `.png`           |


`STATIC_URL` — префикс URL для статики в браузере (по умолчанию часто `"/static/"`).  
Файл `style.css` может быть доступен как `/static/css/style.css`.

`STATICFILES_DIRS` — список **дополнительных** каталогов на диске, откуда Django **собирает** статику в режиме разработки (когда `DEBUG = True`). Обычно указывают корневую папку проекта `static/`.

`{% load static %}` — подключение тега `{% static 'path' %}`, который подставляет правильный URL с учётом `STATIC_URL`:

```html
{% load static %}
<link rel="stylesheet" href="{% static 'css/style.css' %}">
```

Путь `'css/style.css'` — относительно каталогов статики (например, `static/css/style.css` в проекте).

На **продакшене** статику часто выкладывают на CDN или Nginx; для курса достаточно работы при `DEBUG = True` и `runserver`.

### 2.9. Разделение «шаблон проекта» и «шаблон приложения»

- **Проектный** `templates/` (через `DIRS`) — layout всего сайта, ошибки 404 (позже).
- `app/templates/app/` — страницы конкретного приложения.

На практике 3 достаточно структуры внутри `pages`.

---



## 3. Исходное состояние

После практики 2:

- приложение `pages` с views, возвращающими `HttpResponse` с HTML-строками;
- `pages/urls.py` с маршрутами `index`, `about`, `contacts`, `info_page`;
- на главной уже использовался `reverse()` в Python.

**Задача практики 3:** перенести HTML в шаблоны, добавить `base.html`, CSS и `{% url %}` в меню.

---



## 4. Пошаговое выполнение



### Шаг 0. Подготовка

```bash
cd ~/django-course
source venv/bin/activate
python manage.py check
```



### Шаг 1. Структура каталогов

Создайте:

```text
pages/
└── templates/
    └── pages/
        ├── base.html
        ├── index.html
        ├── about.html
        ├── contacts.html
        └── info_page.html

static/
└── css/
    └── style.css
```

Команды (macOS/Linux):

```bash
mkdir -p pages/templates/pages
mkdir -p static/css
touch static/css/style.css
```



### Шаг 2. Настройка статики в `settings.py`

Откройте `course_project/settings.py`. В начале файла обычно есть `BASE_DIR`.

Найдите `STATIC_URL` (часто уже есть):

```python
STATIC_URL = "static/"
```

Добавьте (если ещё нет):

```python
STATICFILES_DIRS = [
    BASE_DIR / "static",
]
```

**Пояснение:** Django при разработке будет искать файлы в папке `static/` в корне проекта (рядом с `manage.py`).

Проверка:

```bash
python manage.py check
```



### Шаг 3. Базовый шаблон `pages/templates/pages/base.html`

```html
{% load static %}
<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>{% block title %}Django — курс{% endblock %}</title>
    <link rel="stylesheet" href="{% static 'css/style.css' %}">
</head>
<body>
    <header class="site-header">
        <div class="container">
            <p class="logo">Веб-приложения на Django</p>
            <nav class="main-nav">
                <a href="{% url 'index' %}">Главная</a>
                <a href="{% url 'about' %}">О проекте</a>
                <a href="{% url 'contacts' %}">Контакты</a>
            </nav>
        </div>
    </header>

    <main class="container">
        {% block content %}
        {% endblock %}
    </main>

    <footer class="site-footer">
        <div class="container">
            <p>Практическая работа 3 — шаблоны и статика</p>
        </div>
    </footer>
</body>
</html>
```

**Новое в этом файле:**

- `{% load static %}` — один раз в начале, чтобы работал `{% static %}`;
- `{% block title %}` и `{% block content %}` — места для переопределения на дочерних страницах;
- `{% url 'index' %}` и т.д. — ссылки по именам из `pages/urls.py`.



### Шаг 4. Стили `static/css/style.css`

Минимальный пример (можно расширить):

```css
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: system-ui, sans-serif;
    line-height: 1.5;
    color: #1a1a1a;
    background: #f5f5f5;
}

.container {
    max-width: 960px;
    margin: 0 auto;
    padding: 0 1rem;
}

.site-header {
    background: #092e20;
    color: #fff;
    padding: 1rem 0;
}

.site-header a {
    color: #fff;
    margin-right: 1rem;
    text-decoration: none;
}

.site-header a:hover {
    text-decoration: underline;
}

main {
    padding: 2rem 0;
    min-height: 60vh;
}

.site-footer {
    background: #e0e0e0;
    padding: 1rem 0;
    font-size: 0.9rem;
}

.info-list li {
    margin-bottom: 0.5rem;
}
```



### Шаг 5. Дочерние шаблоны

`pages/templates/pages/index.html`**:**

```html
{% extends "pages/base.html" %}

{% block title %}Главная — Django{% endblock %}

{% block content %}
<h1>Главная</h1>
<p>Курс: технологии разработки веб-приложений на Django.</p>

<h2>Быстрые ссылки</h2>
<ul class="info-list">
    {% for item in quick_links %}
    <li>
        <a href="{% url 'info_page' page_id=item.id %}">{{ item.label }}</a>
    </li>
    {% endfor %}
</ul>
{% endblock %}
```

`pages/templates/pages/about.html`**:**

```html
{% extends "pages/base.html" %}

{% block title %}О проекте{% endblock %}

{% block content %}
<h1>О проекте</h1>
<p><strong>ФИО:</strong> {{ student_name }}</p>
<p><strong>Группа:</strong> {{ group_name }}</p>
<p>{{ description }}</p>
{% endblock %}
```

`pages/templates/pages/contacts.html`**:**

```html
{% extends "pages/base.html" %}

{% block title %}Контакты{% endblock %}

{% block content %}
<h1>Контакты</h1>
<p>Email: {{ email }}</p>
<p>Telegram: {{ telegram }}</p>
{% endblock %}
```

`pages/templates/pages/info_page.html`**:**

```html
{% extends "pages/base.html" %}

{% block title %}Инфо #{{ page_id }}{% endblock %}

{% block content %}
<h1>Информационная страница #{{ page_id }}</h1>
<p>Параметр из URL: <code>page_id = {{ page_id }}</code></p>
{% if page_id == 1 %}
<p>Это первая информационная страница.</p>
{% elif page_id == 2 %}
<p>Это вторая информационная страница.</p>
{% else %}
<p>Страница с номером больше двух.</p>
{% endif %}
{% endblock %}
```

Здесь используются `{% for %}`, `{% if %}` — типичные конструкции DTL.

### Шаг 6. Обновить `pages/views.py`

Замените `HttpResponse` с HTML на `render()`:

```python
from django.shortcuts import render


def index(request):
    context = {
        "quick_links": [
            {"id": 1, "label": "Инфо #1"},
            {"id": 2, "label": "Инфо #2"},
            {"id": 3, "label": "Инфо #3"},
        ],
    }
    return render(request, "pages/index.html", context)


def about(request):
    context = {
        "student_name": "Иванов Иван Иванович",
        "group_name": "ИВТ-401",
        "description": (
            "Учебный проект по Django. "
            "На практике 3 HTML вынесен в шаблоны, оформление — в CSS."
        ),
    }
    return render(request, "pages/about.html", context)


def contacts(request):
    context = {
        "email": "student@example.edu",
        "telegram": "@student_example",
    }
    return render(request, "pages/contacts.html", context)


def info_page(request, page_id):
    context = {
        "page_id": page_id,
    }
    return render(request, "pages/info_page.html", context)
```

Подставьте свои ФИО и группу в `about`.

`pages/urls.py` менять не обязательно, если маршруты уже из практики 2.

### Шаг 7. Проверка в браузере

```bash
python manage.py runserver
```

Проверьте:


| Страница               | Что проверить                              |
| ---------------------- | ------------------------------------------ |
| `/`                    | Меню, список ссылок из цикла `for`         |
| `/about/`              | Данные из контекста                        |
| `/contacts/`           | Стили из `style.css` (цвет шапки, отступы) |
| `/info/1/`, `/info/2/` | Разный текст из `{% if %}`                 |


**Статика:** откройте инструменты разработчика (F12) → вкладка Network. Файл `style.css` должен загружаться со статусом **200**. Если **404** — проверьте `STATICFILES_DIRS` и путь в `{% static 'css/style.css' %}`.

### Шаг 8. (Рекомендуется) Активная ссылка в меню

Передайте из view или через контекстный процессор имя текущего маршрута. Упрощённый вариант во `about`:

```python
def about(request):
    context = {
        "student_name": "Иванов Иван Иванович",
        "group_name": "ИВТ-401",
        "description": "...",
        "current_page": "about",
    }
    return render(request, "pages/about.html", context)
```

В `base.html` для пункта меню (опционально):

```html
<a href="{% url 'about' %}" {% if current_page == 'about' %}class="active"{% endif %}>О проекте</a>
```

И добавьте в CSS `.main-nav a.active { font-weight: bold; }`. Аналогично можно передать `current_page` с других views.

---



## 5. Контрольные задания



### Задание A. Шаблоны и `render`

- [ ] Все четыре страницы используют `render()`, а не HTML в `HttpResponse`.
- [ ] Шаблоны лежат в `pages/templates/pages/`.
- [ ] Есть `base.html` с шапкой, навигацией и подвалом.



### Задание B. DTL

- [ ] На главной — `{% for %}` по списку ссылок из контекста.
- [ ] На `info_page` — `{% if %}` / `{% elif %}` в зависимости от `page_id`.
- [ ] На страницах используются `{{ переменные }}` из контекста.



### Задание C. Наследование

- [ ] Дочерние шаблоны начинаются с `{% extends "pages/base.html" %}`.
- [ ] Переопределён блок `content`; у части страниц — блок `title`.



### Задание D. URL и статика

- [ ] В меню только `{% url '...' %}`, без жёстких `/about/` (кроме осознанных исключений в отчёте).
- [ ] Подключён `style.css` через `{% static %}`.
- [ ] В `settings.py` задан `STATICFILES_DIRS`.



### Задание E. Отчёт [REPORT_03.md](REPORT_TEMPLATE.md)

1. Дерево каталогов `templates/` и `static/`.
2. Ответы своими словами:
  - что такое **шаблон** и **контекст**;
  - зачем `render()`;
  - что такое `{% extends %}` и `{% block %}`;
  - чем **шаблон** отличается от **статического файла**;
  - чем `{% url %}` похож на `reverse()` из практики 2.
3. Скриншоты всех страниц с видимым оформлением (CSS).
4. Скриншот или описание успешной загрузки CSS (Network 200).

---



## 6. Критерии оценки (пример)

| Критерий                                                 | Доля |
| -------------------------------------------------------- | ---- |
| `base.html`, наследование, все страницы на шаблонах      | 25%  |
| `render`, осмысленный контекст, `for` и `if`             | 25%  |
| `{% url %}` в навигации                                  | 15%  |
| Статика: `STATICFILES_DIRS`, `{% static %}`, рабочий CSS | 20%  |
| Отчёт с определениями терминов                           | 15%  |


---



## 7. Типичные ошибки


| Проблема                    | Причина                                | Решение                                               |
| --------------------------- | -------------------------------------- | ----------------------------------------------------- |
| `TemplateDoesNotExist`      | Неверный путь в `render`               | `"pages/about.html"` и папка `pages/templates/pages/` |
| Шаблон без стилей           | Нет `{% load static %}`                | Добавить в `base.html`                                |
| CSS 404                     | Нет `STATICFILES_DIRS` или файл не там | `static/css/style.css`, `BASE_DIR / "static"`         |
| `NoReverseMatch` в шаблоне  | Опечатка в `{% url %}`                 | Сверить с `name=` в `urls.py`                         |
| `{% extends %}` не работает | Не первая строка файла                 | `extends` должен быть первым в шаблоне                |
| Сырой HTML вместо страницы  | Забыли `render`                        | Вернуть `render(request, "...", context)`             |


---



## 8. Домашнее задание (опционально)

1. Добавить фильтр в шаблон: `{{ student_name|upper }}` или `{{ description|truncatewords:10 }}`.
2. Вынести меню в `pages/templates/pages/includes/nav.html` и подключить через `{% include "pages/includes/nav.html" %}` (изучить термин **include**).
3. Страница `/about/`: блок `extra_css` в `base.html` для одной дополнительной таблицы стилей только на этой странице.
4. Прочитать: [Django template language](https://docs.djangoproject.com/en/stable/ref/templates/language/).

---



## 9. Шпаргалка

```bash
cd ~/django-course
source venv/bin/activate
python manage.py check
python manage.py runserver
```

**Минимальный чеклист файлов:**

```text
pages/templates/pages/base.html
pages/templates/pages/index.html
pages/templates/pages/about.html
pages/templates/pages/contacts.html
pages/templates/pages/info_page.html
static/css/style.css
course_project/settings.py  → STATICFILES_DIRS
pages/views.py              → render(...)
```

---



## 10. Связь с практикой 4

На **практике 4** появятся **модели** и **админ-панель**: данные для списков на главной будут браться из базы, а не из списка в view. Шаблоны и `base.html` останутся основой интерфейса.