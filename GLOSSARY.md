# Глоссарий курса Django

Термины по мере введения в практиках. Подробности — в соответствующей `PRACTICUM_*.md`.

| Термин | Кратко | Практика |
|--------|--------|----------|
| Django | Web-фреймворк на Python | 1 |
| MVT | Model – View – Template | 1 |
| venv | Изолированное окружение Python | 1 |
| View (FBV) | Функция обработки HTTP-запроса | 1–2 |
| HttpResponse | Тело HTTP-ответа | 1 |
| Project / App | Конфигурация сайта vs модуль функций | 2 |
| URLconf, `path`, `include` | Маршрутизация | 2 |
| `name`, `reverse` | Именованные URL | 2 |
| Template, DTL | HTML + `{{ }}`, `{% %}` | 3 |
| Context | Данные для шаблона | 3 |
| `render()` | View → шаблон → HTML | 3 |
| Static files | CSS, JS, изображения | 3 |
| Model, Field | Класс ↔ таблица БД | 4 |
| ORM | Объекты Python вместо SQL | 4–5 |
| Migration | Версия схемы БД | 4 |
| Admin | Встроенная панель CRUD | 4 |
| QuerySet | Набор записей из БД | 5 |
| `filter`, `get` | Выборка ORM | 5 |
| `get_object_or_404` | Объект или HTTP 404 | 5 |
| Paginator | Постраничный вывод | 5 |
| Form / ModelForm | HTML-форма и валидация | 6 |
| CSRF | Защита от подделки POST | 6 |
| POST → Redirect → GET | После формы — редирект | 6 |
| Authentication / Authorization | Кто вы / что можно | 7 |
| Session | Сохранение входа между запросами | 7 |
| `User`, superuser | Учётная запись Django | 4, 7 |
| `@login_required` | Доступ только после входа | 7 |
| ForeignKey | Связь «много к одному» | 7 |
| DEBUG, ALLOWED_HOSTS | Dev vs production | 8 |
| `collectstatic`, STATIC_ROOT | Сбор статики для prod | 8 |
