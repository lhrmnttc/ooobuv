
# Установка и запуск приложения «ОООбувь»

## Системные требования

- Windows 10/11.
- Docker Desktop с поддержкой Linux-контейнеров.
- Docker Compose.
- Свободное место на диске для приложения и базы данных (~300МБ).

Для запуска готовой исполняемой версии приложения
отдельная установка Python и PyQt6 не требуется.

## Подготовка базы данных

Распакуйте архив ShoeStore-release.zip.

Запустите Docker Desktop и откройте PowerShell
в каталоге deployment.

Создайте локальный файл .env:

    Copy-Item .env.example .env

Укажите параметры подключения:

    POSTGRES_DB=ooobuv
    POSTGRES_USER=postgres
    POSTGRES_PASSWORD=ваш_локальный_пароль
    POSTGRES_HOST_PORT=5433

Запустите контейнеры:

    docker compose up --build -d

Проверьте доступность базы данных:

    docker compose run --rm db-check

## Первоначальный импорт базы данных

Если проверка показала отсутствие таблиц,
выполните первоначальный импорт:

    docker compose cp database/shoe_store.sql db:/tmp/shoe_store.sql

    docker compose exec db psql -v ON_ERROR_STOP=1 -U postgres -d ooobuv -f /tmp/shoe_store.sql

Повторно проверьте подключение:

    docker compose run --rm db-check

Повторный импорт в уже заполненную базу не требуется.

Данные PostgreSQL сохраняются в именованном томе
db_data независимо от пересоздания контейнера.

## Настройка приложения

Скопируйте config.ini.example из корня комплекта
в application/ShoeStore/config.ini.

Укажите параметры подключения:

    [database]
    host = 127.0.0.1
    port = 5433
    name = ooobuv
    user = postgres
    password = ваш_локальный_пароль

Пароль должен соответствовать параметрам PostgreSQL.

## Запуск приложения

Откройте исполняемый файл:

    application/ShoeStore/ShoeStore.exe

Не перемещайте EXE отдельно от каталога _internal
и остальных файлов сборки.

Для проверки выполните вход в приложение
и откройте каталог товаров.

Сервер PostgreSQL не входит в исполняемый файл
и запускается отдельно через Docker Compose.

## Диагностика ошибок

При отсутствии подключения к базе выполните
в каталоге deployment:

    docker compose ps

    docker compose run --rm db-check

    docker compose port db 5432

    Test-NetConnection 127.0.0.1 -Port 5433

Проверьте наличие config.ini рядом с ShoeStore.exe,
правильность порта, имени базы, пользователя и пароля.

При отсутствии графических ресурсов проверьте наличие
каталогов ui и pics внутри _internal.

Если порт 5433 уже занят, необходимо освободить его
или согласованно изменить порт в .env и config.ini.

## Остановка инфраструктуры

Для остановки контейнеров:

    docker compose stop

Для повторного запуска:

    docker compose start

