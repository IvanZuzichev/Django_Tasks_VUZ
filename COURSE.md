# Курс: Технологии разработки веб-приложений на Django

**8 практических работ** · один сквозной учебный проект

## Версии и документация


| Компонент    | Версия для группы                                                                      |
| ------------ | -------------------------------------------------------------------------------------- |
| Python       | 3.11 или 3.12 (минимум 3.10)                                                           |
| Django       | 5.1.x (`pip install "django>=5.1,<5.2"`)                                               |
| БД           | SQLite (файл `db.sqlite3`)                                                             |
| Документация | [https://docs.djangoproject.com/en/stable/](https://docs.djangoproject.com/en/stable/) |


Образец зависимостей после практики 1:

См. [requirements.example.txt](requirements.example.txt):

```text
Django>=5.1,<5.2
```

## Каталог материалов


| Файл                                                                    | Назначение                        |
| ----------------------------------------------------------------------- | --------------------------------- |
| [PRACTICUM_01.md](PRACTICUM_01.md) … [PRACTICUM_08.md](PRACTICUM_08.md) | Методички занятий                 |
| [REPORT_TEMPLATE.md](REPORT_TEMPLATE.md)                                | Шаблон отчёта `REPORT_0N.md`      |
| [GLOSSARY.md](GLOSSARY.md)                                              | Глоссарий терминов                |
| [ACCEPTANCE.md](ACCEPTANCE.md)                                          | Сквозной сценарий приёмки проекта |



## План практик


| №   | Тема                | Ключевой результат                      |
| --- | ------------------- | --------------------------------------- |
| 1   | Введение, установка | `course_project`, venv, первая view     |
| 2   | URLs, views, app    | `pages`, `include`, `reverse`           |
| 3   | Шаблоны, static     | `base.html`, `render`, DTL              |
| 4   | Models, admin       | `blog.Post`, migrations                 |
| 5   | ORM на сайте        | `/posts/`, list/detail, paginator       |
| 6   | Forms               | `ModelForm`, CSRF, черновики            |
| 7   | Auth                | User, login, `author`, `login_required` |
| 8   | Финал               | README, 404, collectstatic, защита      |




## Канон URL (для всей группы)

**Используйте монтирование** `pages` **в корень**, без префикса `/pages/`:

```python
path("", include("pages.urls")),
path("posts/", include("blog.urls")),
```

Вариант с `path("pages/", include("pages.urls"))` — только по отдельному согласованию с преподавателем.

## Карта приложений (после практики 7)


| App                | Ответственность                                             |
| ------------------ | ----------------------------------------------------------- |
| **course_project** | `settings.py`, корневой `urls.py`, WSGI                     |
| **pages**          | Статические страницы, шаблон `base.html`, регистрация/вход  |
| **blog**           | Модель `Post`, публичный блог, форма создания, «Мои записи» |




## Политика публикации записей


| Источник                     | `is_published`                                          |
| ---------------------------- | ------------------------------------------------------- |
| Django Admin (практика 4)    | По умолчанию **True** — запись сразу видна на `/posts/` |
| Форма на сайте (практика 6+) | Всегда **False** — черновик; публикация в admin         |




## Дерево проекта (ориентир к концу курса)

```text
django-course/
├── manage.py
├── requirements.txt
├── README.md
├── .gitignore
├── db.sqlite3
├── course_project/
├── pages/
│   ├── templates/pages/
│   └── templates/registration/
├── blog/
│   ├── templates/blog/
│   ├── models.py
│   ├── views.py
│   ├── forms.py
│   └── urls.py
└── static/
    └── css/style.css
```

