# Практическое занятие 1

## Тема: Знакомство с Django. Установка окружения и первый проект

**Дисциплина:** Технологии разработки веб-приложений на Django  
**Стек курса:** Python 3.11+, Django 5.1.x — см. [COURSE.md](COURSE.md)  
**Формат:** практическая работа (≈ 90–120 минут)  
**Результат:** локально запущенный Django-проект с одной страницей в браузере

**Предварительно:** установлен Python 3.10+; умение открыть терминал и редактор кода.

> **Структура работы 1:** больше блоков про установку и первый проект; эталон задания C — в §4 (шаги 8–10). С практики 2 оглавление совпадает с общим шаблоном курса (см. [COURSE.md](COURSE.md)).

---

## 1. Цели занятия

После выполнения работы студент должен:

1. Объяснить своими словами, что такое Django и зачем используют веб-фреймворки.
2. Уметь создать изолированное Python-окружение и установить в него Django.
3. Создать проект командой `django-admin`, запустить сервер разработки и открыть сайт в браузере.
4. Назвать назначение основных файлов стартового проекта (`manage.py`, `settings.py`, `urls.py`).
5. Реализовать простую страницу с текстом о проекте / курсе по заданному URL.

---

## 2. Краткая теория и новые термины

> Сводный [GLOSSARY.md](GLOSSARY.md).

### 2.1. Веб-приложение и HTTP (минимум)

**HTTP** — протокол «запрос → ответ»: браузер запрашивает URL, сервер возвращает HTML или другие данные.

**Фреймворк** — каркас, который берёт на себя типовые задачи (маршруты, безопасность, работа с БД), чтобы не писать всё с нуля.

### 2.2. Django

**Django** — фреймворк на Python для быстрой разработки веб-приложений («batteries included»): маршруты, ORM, шаблоны, формы, admin.

### 2.3. MVT

**MVT** (Model – View – Template):

- **Model** — данные и БД (позже).
- **View** — логика запроса (на этой практике — функция с `HttpResponse`).
- **Template** — HTML-шаблон (практика 3).

Цепочка сегодня: **URL → view → HTTP-ответ**.

### 2.4. Виртуальное окружение (venv)

**venv** — отдельная копия Python и pip для проекта; версии Django не смешиваются между курсами и системой.

---

## 3. Исходное состояние

На начало занятия **нет** проекта `django-course` (или пустая папка). К концу занятия:

- папка `~/django-course` с `venv`, `manage.py`, пакетом `course_project/`;
- страница `/about/` (или согласованный URL).

### Требования к ПО

| Компонент | Минимум | Проверка |
|-----------|---------|----------|
| Python | 3.10+ (рекомендуется 3.11–3.12) | `python3 --version` |
| pip | с Python | `python3 -m pip --version` |
| Браузер | современный | — |
| Git | желательно | `git --version` |

---

## 4. Пошаговое выполнение

### Шаг 1. Папка проекта

```bash
mkdir -p ~/django-course
cd ~/django-course
```

Windows: `%USERPROFILE%\django-course`.

### Шаг 2. venv и активация

```bash
python3 -m venv venv          # Windows: py -m venv venv
source venv/bin/activate      # Windows PS: venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

### Шаг 3. Установка Django (версия группы)

```bash
python -m pip install "django>=5.1,<5.2"
python -m django --version
python -m pip freeze > requirements.txt
```

### Шаг 4. Создание проекта

```bash
django-admin startproject course_project .
python manage.py runserver
```

Проверка: [http://127.0.0.1:8000/](http://127.0.0.1:8000/) — стартовая страница Django.

**Файлы:** `manage.py` (утилиты), `course_project/settings.py` (настройки), `course_project/urls.py` (маршруты).

Подробная установка (Windows/macOS, типичные ошибки) — **приложение A** в конце файла.

### Шаг 5. Задание C — маршрут и view

Создайте `course_project/views.py` и подключите `/about/` в `course_project/urls.py` (см. **шаги 8–10** — эталон).

### Шаг 6. Проверка

```bash
python manage.py check
```

### Шаги 8–10. Эталон задания C

**`course_project/views.py`:**

```python
from django.http import HttpResponse


def about(request):
    html = """
    <!DOCTYPE html>
    <html lang="ru">
    <head><meta charset="utf-8"><title>Практическая работа 1</title></head>
    <body>
        <h1>Практическая работа 1</h1>
        <p><strong>ФИО:</strong> Иванов Иван Иванович</p>
        <p><strong>Группа:</strong> ИВТ-401</p>
        <p>Django — веб-фреймворк на Python для сайтов и приложений.</p>
    </body>
    </html>
    """
    return HttpResponse(html)
```

**`course_project/urls.py`:**

```python
from django.contrib import admin
from django.urls import path

from course_project import views

urlpatterns = [
    path("admin/", admin.site.urls),
    path("about/", views.about, name="about"),
]
```

Открыть [http://127.0.0.1:8000/about/](http://127.0.0.1:8000/about/).

---

## 5. Контрольные задания

| Уровень | Содержание |
|---------|------------|
| **Минимум** | A + B + C без эталона «в лоб» (свой код) |
| **Стандарт** | A–D, отчёт E |
| **Дополнительно** | Домашнее задание §8 |

### Задание A. Окружение

- [ ] venv, Django 5.1.x, `requirements.txt`
- [ ] Вывод: версия Python, `python -m django --version`

### Задание B. Проект

- [ ] `course_project`, скрин стартовой страницы Django

### Задание C. Страница `/about/`

- [ ] FBV, `HttpResponse`, ФИО, группа, текст про Django

### Задание D. Самопроверка

- [ ] `python manage.py check` без ошибок

### Задание E. Отчёт [REPORT_01.md](REPORT_TEMPLATE.md)

По шаблону [REPORT_TEMPLATE.md](REPORT_TEMPLATE.md): окружение, ответ — чем **view** отличается от **template** (2–4 предложения).

---

## 6. Критерии оценки (пример)

| Критерий | Доля |
|----------|------|
| venv, Django, `requirements.txt` | 20% |
| Проект, `runserver`, скрин | 20% |
| Страница `/about/` | 30% |
| Отчёт E | 20% |
| Аккуратность, воспроизводимость | 10% |

---

## 7. Типичные ошибки

| Симптом | Решение |
|---------|---------|
| venv не активен | `source venv/bin/activate` |
| `django-admin` не найден | `python -m django` |
| 404 на `/about/` | Проверить `urls.py` и перезапуск сервера |

Полная таблица установки — приложение A.

---

## 8. Домашнее задание (опционально)

1. [Tutorial part 1](https://docs.djangoproject.com/en/stable/intro/tutorial01/)
2. URL `/hello/` с датой/временем во view
3. Git + `.gitignore` (`venv/`, `__pycache__/`, `.env`)

---

## 9. Шпаргалка

```bash
cd ~/django-course && source venv/bin/activate
python -m pip install "django>=5.1,<5.2"
django-admin startproject course_project .
python manage.py runserver
```

---

## 10. Связь с практикой 2

На **практике 2** страницу `/about/` перенесут в приложение **`pages`**, HTML останется во view до **практики 3** (шаблоны). См. [COURSE.md — канон URL](COURSE.md#канон-url-для-всей-группы).

---

## Приложение A. Подробная установка Django

### A.1. Windows: PATH и PowerShell

При установке Python отметьте **Add to PATH**. Для активации venv может понадобиться `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`.

### A.2. Проверка pip после активации

Путь к `python` должен быть внутри `venv`. Используйте `python -m pip`, не голый `pip`.

### A.3. Типичные проблемы

| Симптом | Решение |
|---------|---------|
| `command not found: python3` | Установить Python, перезапустить терминал |
| `Permission denied` | Не использовать `sudo pip`; только venv |
| Старая версия Django | `which python`, переактивировать venv |
