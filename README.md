# Kittygram — практическая работа 4

Проект для контейнеризации Kittygram и настройки CI/CD.

## Запуск в Windows

1. Установите и запустите Docker Desktop.
2. Откройте PowerShell.
3. Перейдите в папку проекта, например:

```powershell
cd C:\путь\к\папке\kittygram_final
```

4. Создайте локальный файл `.env` на основе шаблона:

```powershell
Copy-Item .env.example .env
```

5. Откройте `.env` и замените `POSTGRES_PASSWORD` и `SECRET_KEY` на собственные длинные случайные значения. Логин Docker Hub указан как `salfetka2006`.

6. Соберите и запустите контейнеры:

```powershell
docker compose up -d --build
docker compose ps -a
```

Откройте http://localhost:9000.

## Полезные команды

```powershell
docker compose logs --tail=100 backend gateway db
docker compose exec backend python manage.py createsuperuser
docker compose down
docker compose up -d
```

Для проверки Backend:

```powershell
docker compose exec backend ruff check .
docker compose exec backend python manage.py check
docker compose exec backend python manage.py test cats --verbosity 2
```

Для остановки контейнеров используйте `docker compose down`. Не добавляйте `-v`, если хотите сохранить данные в volumes.

## Структура

- `backend` — Django API.
- `frontend` — React-интерфейс.
- `nginx` — gateway и раздача статики.
- `db` — PostgreSQL 13.
- `static`, `media`, `pg_data` — постоянные Docker volumes.

## GitHub Actions и Docker Hub

Workflow находится в `.github/workflows/main.yml`. Для публикации образов настройте в GitHub:

- Repository variable `DOCKERHUB_USERNAME` = `salfetka2006`;
- Repository secret `DOCKERHUB_TOKEN` = персональный токен Docker Hub с правом Read & Write;
- Repository secrets `TELEGRAM_TOKEN` и `TELEGRAM_TO` — после создания Telegram-бота.

Workflow публикует образы только после успешных тестов и только для push в `main`. Файл `kittygram_workflow.yml` в корне должен совпадать с `.github/workflows/main.yml`.

## Важно

Файл `.env` содержит локальные пароли и секретный ключ Django. Не добавляйте его в Git. В отчёт добавляйте только собственные скриншоты и фактические результаты проверок.
