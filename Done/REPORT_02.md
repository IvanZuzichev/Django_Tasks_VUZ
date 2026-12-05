## 1. Студент

- **ФИО: Зюзичев Иван Сергеевич**
- **Группа: Пи2у25б**
- **Дата: 05.12.2026**

## 2. Окружение

- **ОС: Windows**
- **Python: 3.11.9**
- **Django: 5.1.15.**
- Команда активации venv и запуска сервера:

```bash
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned -- powershell блокирует запуск скрипта
.\venv\Scripts\Activate.ps1 -- активируем виртальное окружение
python manage.py runserver -- запуск сервера 
```

## 3. Выполнение заданий

Кратко по пунктам A–D из методички `PRACTICUM_0N.md`:

| Задание | Сделано (да/нет) | Комментарий |
|---------|------------------|-------------|
| A | да   |                выполнено без ошибок  | 
| B | да   |             ниже скрины страниц |
| C | да   |            ниже скрин файла urls.py |
| D | да   |            добавлены |

## 4. Ответы на вопросы

Объяснить, чем **проект (project)** отличается от **приложения (app)**

**Проект** — это весь сайт целиком: его настройки (`settings.py`), корневые `urls.py` и точка входа `manage.py`, он объединяет несколько приложений. **Приложение** — это отдельный функциональный модуль внутри проекта (например, блог, форум или магазин) со своими моделями, view и шаблонами, который можно переиспользовать в других проектах.

## 5. Скриншоты

Приложение и настройки без ошибок(задание А)
 <img src="../assets/noerror.png" width="70%" />

Страницы и views (задание В)
 <img src="../assets/app.png" width="70%" />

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
            <p><strong>ФИО:</strong> Зюзичев Иван Сергеевич</p>
            <p><strong>Группа:</strong> Пи2у25б</p>
            <p>Учебный проект по Django. Практика 2: маршрутизация и views.</p>
            <p><a href="/">На главную</a></p>
            """
            return HttpResponse(html)


        def contacts(request):
            html = """
            <h1>Контакты</h1>
            <p>Email: ivan.ziuzichev@gmail.com</p>
            <p>Telegram: @ivanziz</p>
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

Маршутизация (задание С)
 <img src="../assets/urls.png" width="70%" />

Параметр в URL (задание D)
 <img src="../assets/info.png" width="70%" />

## 6. Дополнительно (опционально)

Опционально
