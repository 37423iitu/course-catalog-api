# course-catalog-api

## Lab 9. Аутентификация и права доступа

Миграция `0003` добавляет таблицу `users`. Аккаунт студента связан с его профилем через `student_id`. Администратору профиль студента не требуется. Пароли хранятся в виде хешей Argon2id.

### Запуск из PowerShell

Команды выполняются из папки API. Нужны Python 3.11+, PostgreSQL и заполненный каталог Lab 8 с профилями Айгерим, Данияра и Асель. В существующей базе сохраните данные каталога: повторный запуск `seed.sql` очищает таблицы.

```powershell
if (!(Test-Path .venv\Scripts\python.exe)) { python -m venv .venv }
$python = '.\.venv\Scripts\python.exe'
& $python -m pip install -r requirements.txt
.\start-local.ps1
if (!(Select-String -LiteralPath .env -Pattern '^SECRET_KEY\s*=' -Quiet)) {
    $key = & $python -c 'import secrets; print(secrets.token_hex(32))'
    Add-Content -LiteralPath .env -Value ("`nSECRET_KEY=" + $key)
    Remove-Variable key
}
& $python -m alembic upgrade head
& $python -m alembic check
& $python seed_users.py
& $python check_users.py
& $python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

При повторном запуске достаточно запустить `start-local.ps1` и Uvicorn. После старта доступны [Swagger](http://127.0.0.1:8000/docs) и [GraphiQL](http://127.0.0.1:8000/graphql).

### Вход и матрица доступа

`POST /auth/login` принимает форму с полями `username` (почта) и `password`. Сервер выдаёт подписанный JWT на 15 минут по умолчанию. Клиент отправляет его в заголовке `Authorization: Bearer <token>`. При неизвестной почте сервер всё равно проверяет пароль по `DUMMY_HASH`, чтобы уменьшить разницу во времени ответа. Неверная почта и неверный пароль дают одинаковую ошибку.

| Операция REST | Гость | Студент | Администратор |
|---|---|---|---|
| Просмотр каталога, `GET /courses` | 200 | 200 | 200 |
| Свой аккаунт, `GET /me` | 401 | 200 | 200 |
| Все записи, `GET /enrollments` | 401 | 403 | 200 |
| Создать запись, `POST /enrollments` | 401 | 201 для своего профиля, 403 для чужого | 201 для любого студента |

Код 201 предполагает существующий курс и новую запись. Роль берётся из базы при каждом аутентифицированном запросе. Это требует чтения пользователя, зато смена роли действует и для ранее выданного токена.

В GraphQL поле `me` требует входа, список `students` доступен администратору, а `Student.email` — владельцу профиля или администратору. Проверка на самом поле действует и во вложенных запросах. Тип поля допускает `null`, поэтому при отказе клиент может получить имя студента и ошибку для почты. В текущей реализации мутация `enroll` не применяет проверку владельца из REST.

### Проверки и результаты

После подготовки базы запустите из второго терминала:

```powershell
$python = '.\.venv\Scripts\python.exe'
& $python check_users.py
& $python try_auth.py
& $python try_access.py
& $python try_graphql_access.py
& $python try_timing.py
& $python scan_routes.py
& $python scan_graphql.py
```

При локальной проверке прошли 4/4 проверки аккаунтов, 6/6 проверок входа, 14/14 проверок доступа REST и 9/9 проверок доступа GraphQL. Для неверного пароля медиана составила 46,4 мс при существующей почте и 45,6 мс при неизвестной. Результат зависит от машины. Оба сканера показывают объявленные правила доступа. Отдельный скрипт `try_tokens.py` для девяти сценариев JWT из задания в этой версии отсутствует.

### Журнал экспериментов

| № | Опыт | Наблюдение и объяснение |
|---|---|---|
| 1 | Ключ и хеш пароля | Без `SECRET_KEY` приложение остановилось при загрузке настроек. После добавления ключа миграция прошла. Проверка четырёх аккаунтов подтвердила формат Argon2id и соответствие паролей хешам. Соль хранится в строке хеша. |
| 2 | Время неуспешного входа | Медианы для известной и неизвестной почты составили 46,4 и 45,6 мс. Для неизвестной почты используется `DUMMY_HASH`, поэтому обе ветви выполняют проверку Argon2id и возвращают 401. |
| 3 | Девять вариантов JWT | По заданию действительный токен должен дать 200, восемь недействительных вариантов — 401. Отдельный прогон девяти сценариев пока не выполнен. |
| 4 | Изменение роли | По логике `auth.py`, после смены роли администратора на студента прежний токен продолжит определять пользователя, а запрос общего списка записей даст 403. Отдельный опыт со сменой роли не зафиксирован. |
| 5 | Владелец записи | С включённой защитой запись себя дала 201, попытка записать другого студента — 403, запись от имени администратора — 201. Сервер сравнивает идентификатор профиля с целью запроса. |
| 6 | Доступ к полю GraphQL | При запросе чужого профиля студент получил имя, значение `null` для почты и ошибку с путём к полю. Администратор получил почту. Разрешение проверяется на `Student.email`. |
| 7 | Проверка cookie | Ожидаемый результат для недействительного токена — возврат на страницу входа. После проверки наличия cookie функция `verifySession()` запрашивает `/me`. В браузере подтверждён обычный вход, отдельный опыт с недействительной cookie не зафиксирован. |
| 8 | Выход и срок жизни | По реализации выход удаляет cookie из браузера. Серверный отзыв отсутствует, поэтому ранее выданный JWT сохраняет силу до истечения срока. Отдельный замер после выхода не зафиксирован. |


### Команды для демонстрации восьми экспериментов

Запустите базу и API по инструкции выше. Откройте вторую вкладку PowerShell в папке `course-catalog-api` и задайте переменные один раз:

```powershell
$py = '.\.venv\Scripts\python.exe'
$api = 'http://127.0.0.1:8000'
```

**1. Учебные аккаунты и случайная соль.** Обе проверки одного пароля должны вернуть `True`: хеши различаются, но каждый подходит для проверки пароля.

```powershell
& $py check_users.py
& $py -c "from security import password_hash as p; a=p.hash('demo'); b=p.hash('demo'); print('Hashes differ:', a != b); print('Both valid:', p.verify('demo', a) and p.verify('demo', b))"
```

**2. Время ответа при неверном пароле.** Сравните медианы для существующей и неизвестной почты. Запишите числа своего запуска.

```powershell
& $py try_timing.py
```

**3. Действительный и недействительный токен.** Найдите в выводе `authenticated /me` и `invalid token`. Скрипт проверяет шесть сценариев входа. Отдельный опыт с девятью вариантами JWT остаётся непроверенным.

```powershell
& $py try_auth.py
```

**4. Доступ по роли.** Войдите как Айгерим и используйте один токен для двух запросов. Первый показывает роль `student`, второй возвращает `403`. Эта демонстрация проверяет текущие права аккаунта.

```powershell
$login = Invoke-RestMethod -Method Post -Uri "$api/auth/login" -Body @{
    username = 'aigerim@example.com'
    password = 'aigerim-demo-pass'
}
$headers = @{ Authorization = "Bearer $($login.access_token)" }
Invoke-RestMethod -Uri "$api/me" -Headers $headers | Select-Object email, role
try {
    Invoke-RestMethod -Uri "$api/enrollments" -Headers $headers -ErrorAction Stop
} catch {
    if ($null -eq $_.Exception.Response) { throw }
    "HTTP $([int]$_.Exception.Response.StatusCode)"
}
```

**5. Проверка владельца.** Сравните две строки `POST /enrollments` для студента. Ожидается `201` при записи себя и `403` при записи другого студента.

```powershell
& $py try_access.py
```

**6. Доступ к полю GraphQL.** Сравните строки `own email`, `another student's email` и `admin can read email`. Для чужого профиля студент получает имя, а закрытое поле почты — значение `null` и запись в `errors`.

```powershell
& $py try_graphql_access.py
```

**7. Проверка сессии перед выдачей данных.** Покажите две проверки в исходниках соседнего репозитория. В `proxy.ts` найдите проверку наличия cookie, в `dal.ts` — запрос к `/me` и перенаправление при `401`. Это разбор кода эксперимента.

```powershell
Get-Content ..\course-catalog\proxy.ts
Get-Content ..\course-catalog\lib\dal.ts
```

**8. Выход из кабинета.** Для этой проверки запустите также сайт.

1. Войдите через [страницу входа](http://127.0.0.1:3000/login) и откройте кабинет.
2. В **F12 → Application → Cookies** выберите адрес сайта. Покажите имя `session` и флаг `HttpOnly`, скрыв значение токена.
3. Нажмите **Log out**. Проверьте, что строка `session` исчезла, и снова откройте [кабинет](http://127.0.0.1:3000/account). Браузер должен перейти на страницу входа.

Эти шаги демонстрируют удаление cookie. Срок действия самого JWT задаётся полем `exp`.


---


Лабораторная 7 по Advanced Web Technologies. API каталога курсов на FastAPI,
SQLAlchemy 2.1, PostgreSQL и Alembic. Данные сохраняются в PostgreSQL, схема
создаётся цепочкой миграций `0001 → 0002`. Проверка выполнена 5 ноября 2026 года
на Python 3.12, PostgreSQL 17.4, SQLAlchemy 2.1.8 и Alembic 1.20.1.

## How to run

Требуются Python 3.11+ и PostgreSQL 16+. Все команды выполняются из этой папки.

### Быстрый запуск на Windows

```powershell
powershell -ExecutionPolicy Bypass -File .\run-lab7.ps1
```

Скрипт создаёт окружение при необходимости, устанавливает зависимости,
поднимает отдельный PostgreSQL на `127.0.0.1:55437`, применяет миграции и
заполняет только пустой каталог. При повторном запуске записи и лайки сохраняются.
База Lab 6 не изменяется. PostgreSQL по умолчанию находится в
`C:\Program Files\PostgreSQL\17\bin`; другой путь можно передать скрипту
`start-local.ps1` через `-PgBin`. Для проверки без запуска API:

```powershell
powershell -ExecutionPolicy Bypass -File .\run-lab7.ps1 -CheckOnly
```

Swagger: [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs).
Остановить API: Ctrl+C. Остановить отдельный PostgreSQL:

```powershell
powershell -ExecutionPolicy Bypass -File .\start-local.ps1 -Stop
```

### Ручной запуск с обычным PostgreSQL

Один раз от имени суперпользователя `postgres` создайте роль и базу:

```sql
CREATE ROLE catalog_app LOGIN PASSWORD 'change-me';
CREATE DATABASE course_catalog OWNER catalog_app;
```

Далее в PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
Copy-Item .env.example .env
# При необходимости измените адрес, порт и пароль в .env.
.\.venv\Scripts\python.exe -m alembic upgrade head
$env:PGPASSWORD = 'change-me'
& 'C:\Program Files\PostgreSQL\17\bin\psql.exe' -X -h localhost -U catalog_app -d course_catalog -v ON_ERROR_STOP=1 -f seed.sql
Remove-Item Env:PGPASSWORD
.\.venv\Scripts\python.exe check_db.py
.\.venv\Scripts\python.exe check_models.py
.\.venv\Scripts\python.exe -m alembic check
.\.venv\Scripts\python.exe -m uvicorn main:app --reload
```

`.env` исключён из Git; `.env.example` содержит только учебный адрес. Переменная
окружения `DATABASE_URL` имеет приоритет над `.env`. Для SQL-логов добавьте
`SQL_ECHO=true` в локальный `.env`; по умолчанию логирование параметров выключено.
Учебный пароль `change-me` предназначен для локальной лабораторной.

`seed.sql` очищает три таблицы и сбрасывает identity. Его повторный запуск
восстанавливает исходные 6 курсов, 3 студентов, 6 записей и исходные лайки.
Запускайте его только когда хотите сбросить учебные данные.

Если подключаете уже существующую базу Lab 6, сначала убедитесь, что её схема
соответствует `0001` и у таблиц есть нужные имена ограничений. Затем выполните
`python -m alembic stamp 0001` и `python -m alembic upgrade head`.
Используйте именно `0001`: `stamp head` в финальном проекте отметил бы `0002`,
но не создал бы колонку `level`. Для пустой базы нужен `upgrade`, а не `stamp`.

## What changed in the API

- Курсы, студенты, записи и лайки хранятся в базе и переживают перезапуск API.
- `POST /enrollments` принимает `{"courseId":"web-security","studentId":4}`.
  Студент создаётся заранее через `POST /students` с `name` и `email`.
- `GET /enrollments` использует JOIN и возвращает `courseTitle`, `studentName`
  и `enrolledAt` вместе с идентификаторами.
- `GET /stats/courses` использует LEFT JOIN и считает `Enrollment.id`, поэтому
  курсы без записей имеют 0. Исходные результаты: ai-integration — 3,
  modern-frontend — 2, backend-fastapi — 1, остальные — 0.
- У курса появилось обязательное поле `level`. Два элективных курса получают
  `beginner`, остальные — `intermediate`. `advanced` предусмотрен как уровень;
  отдельного CHECK для списка уровней в обязательной части задания нет.
- `GET /courses` поддерживает `is_elective`, `level`, `sort=title`, `page`,
  `page_size`. По умолчанию сортирует по лайкам убыванию и затем по id.
  Пагинация проверяет `page >= 1`, `1 <= page_size <= 100`.
- `POST /courses/{course_id}/like` увеличивает лайки одним UPDATE RETURNING.
- Занятый email и повторная запись дают 409, отсутствующий курс или студент —
  404. Короткое имя и неверный email отклоняются Pydantic с 422.
- JSON использует camelCase; схемы также принимают имена полей в snake_case.

Фронтенд Lab 5 сохранён. Его форма отправляет `studentName`, поэтому по новому
контракту получает 422. Для Lab 7 запросы проверяются в Swagger.

## Migrations

В активированном окружении можно использовать `alembic`; без активации —
`.\.venv\Scripts\python.exe -m alembic`.

| Команда | Действие |
|---|---|
| `alembic upgrade head` | Применяет недостающие миграции |
| `alembic downgrade -1` | Откатывает последнюю миграцию |
| `alembic current` | Показывает версию базы |
| `alembic heads` | Показывает конечные ревизии; итоговая одна — 0002 |
| `alembic history` | Показывает историю 0001 → 0002 |
| `alembic revision --autogenerate -m "text"` | Создаёт черновик разницы моделей и базы |
| `alembic check` | Завершается ошибкой при расхождении схемы и моделей |
| `alembic upgrade 0001:0002 --sql` | Печатает SQL без выполнения |
| `alembic stamp head` | Только записывает конечную версию, не меняя схему |
| `alembic stamp 0001` | Отмечает существующую схему Lab 6 перед применением 0002 |

`0001` создаёт три таблицы, CHECK, UNIQUE, внешние ключи, identity и индекс
`enrollments_student_id_idx`. `0002` добавляет nullable `level`, заполняет CASE
по `is_elective`, затем устанавливает NOT NULL. Дефолта у `level` нет.
Имена ограничений в миграциях обёрнуты в `op.f`, чтобы naming_convention
повторно не добавила префикс и суффикс. Миграции не импортируют текущие ORM-модели.

## Experiment log

Все восемь экспериментов воспроизведены скриптом `verify_lab7.py` в отдельной
временной базе и копии исходников. Ни одна поломка не оставлена в рабочем коде.
Полная фактическая запись: [results/lab7-verification.txt](results/lab7-verification.txt).
SQL миграции: [results/migration-0002.sql](results/migration-0002.sql).

| № | Что изменено | Что наблюдалось | Причина | Исправление |
|---|---|---|---|---|
| 1 | uq заменён на `%(table_name)s_%(column_0_name)s_unique` | Только в моделях: `students_email_unique`, `enrollments_course_id_unique`; в базе остались имена с `_key` | Имена не совпадают, а составной ключ потерял вторую колонку в имени | Восстановлен `%(table_name)s_%(column_0_N_name)s_key`; обе разницы — none |
| 2 | Убран min_length; отправлено имя N | HTTP 500; прямой INSERT подтвердил `CheckViolation students_name_check` | Pydantic пропустил запрос, CHECK отказал, неизвестное ограничение не преобразуется в HTTP | Восстановлен `Field(min_length=2)`; снова 422 |
| 3 | Ключ словаря изменён на students_email_uniq | Занятый email дал 500 вместо 409 | Драйвер сообщает students_email_key, которого нет в испорченном словаре | Восстановлен точный ключ; снова 409 |
| 4 | У title убран NOT NULL, затем тип изменён на varchar(100) | `alembic check` сообщил `modify_nullable`, затем `modify_type` | Модель ожидает обязательный Text | Возвращены NOT NULL и text; check чистый |
| 5 | 0002 добавляет сразу `level TEXT NOT NULL` | `NotNullViolation`; текущая ревизия осталась 0001 | Для существующих шести строк нет значения нового поля; транзакционный DDL откатил изменение | Nullable → UPDATE CASE → NOT NULL; upgrade успешен |
| 6 | Убран import models из env.py | Autogenerate предложил три `op.drop_table` и удаление индекса | Base.metadata пустая, таблицы выглядят лишними | Опасный черновик НЕ применялся; удалён, импорт восстановлен |
| 7 | Student.phone добавлен без миграции | check завершился ошибкой, обнаружил `add_column students.phone` | Модель опережает схему | Экспериментальное поле удалено; check чистый |
| 8 | От 0002 созданы 0003 и 0004 | Два head; `upgrade head` отказал с Multiple head revisions | Две ветки без единой конечной ревизии | Merge 0005 дал один head; затем три экспериментальных файла удалены, итоговый head — 0002 |

Дополнительно проверены отказ DuplicateTable при upgrade существующей схемы
и принятие её через stamp 0001; автогенерация 0001 на пустой базе; повторный seed;
upgrade → downgrade → upgrade; полное создание схемы с base; JOIN; фильтры;
пагинация; CORS; создание студента и записи; все пять ошибок из задания.
Двенадцать одновременных лайков увеличили api-design с 11 до 23. Значение 23
подтверждено новым Python-процессом после завершения HTTP-проверок.

Повторить эксперименты после запуска локального PostgreSQL:

```powershell
.\.venv\Scripts\python.exe verify_lab7.py
```

Скрипт создаёт базу с уникальным именем `lab7_verify_...`, меняет только её
и удаляет именно её в конце. Основная база course_catalog не очищается.
Для пяти HTTP-проверок при запущенном API:

```powershell
.\.venv\Scripts\python.exe try_errors.py
# Ожидается: 5 of 5 as expected. Нужны исходные seed-данные.
```

## Decisions

1. **Имена ограничений и commit.** SQLSTATE 23505 одинаков для разных UNIQUE:
   по нему нельзя выбрать сообщение о занятом email или повторной записи.
   `exc.orig.diag.constraint_name` однозначно определяет правило. Предварительный
   SELECT не гарантирует уникальность: другой запрос может вставить строку
   между проверкой и INSERT. Поэтому сохраняем и обрабатываем IntegrityError
   после commit; сессия явно откатывается. Неизвестная ошибка повторно поднимается.
2. **Атомарный лайк.** При чтении числа в программу два запроса могут прочитать
   11 и оба записать 12. `UPDATE ... SET likes = likes + 1` выполняет сложение
   в PostgreSQL; блокировка строки последовательно применяет оба обновления.
   RETURNING возвращает изменённый курс. Commit делает результат постоянным.
3. **Три шага в 0002.** У старых строк нет level, поэтому добавить сразу NOT NULL
   нельзя. Сначала разрешаем NULL, заполняем старые строки, затем запрещаем NULL.
   Весь переход транзакционный. Downgrade удаляет поле и его значения; повторный
   upgrade вычисляет уровни по исходному правилу, но не восстановит ручные правки.

## Migration 0002 self-check

| Критерий | Результат |
|---|---|
| Goal and steps | Да. Только level: ADD nullable, UPDATE CASE, SET NOT NULL |
| Data | Да. Все 6 существующих курсов сохранены; NULL отсутствуют |
| Renames and drops | Да. В upgrade нет переименований и удалений; downgrade удаляет level |
| Rollback | Да. Откат испытан. Нет, без резервной копии нельзя считать его безопасным для ручных уровней: они теряются |
| Verification | Да. SQL прочитан; upgrade/downgrade/upgrade и создание с base прошли; alembic check чистый |
| History | Да. Одна конечная ревизия 0002; модель, схема ответа, фильтр, seed и миграция в одном коммите |
| Application | Да. CourseOut возвращает level, фильтр работает, seed обновлён; студент и запись используют новый контракт |

Источники по библиотекам: [SQLAlchemy 2.1](https://docs.sqlalchemy.org/en/21/intro.html)
и [Alembic autogenerate](https://alembic.sqlalchemy.org/en/latest/autogenerate.html).

Результат сдаётся как репозиторий course-catalog-api. Новая работа находится
в ветке `codex/lab7-sqlalchemy`; публикация на GitHub выполняется отдельно.
Материалы Lab 6 сохранены в `lab6/`.
