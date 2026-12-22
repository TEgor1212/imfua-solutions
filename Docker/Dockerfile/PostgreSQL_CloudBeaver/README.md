# Dockerfile: PostgreSQL + Admin UI (самостоятельное задание)

- [⬅️ Назад к Dockerfile](../README.md) · [Быстрая навигация](../../../README.md)


- Собран собственный образ PostgreSQL с `init.sql` (инициализация через `/docker-entrypoint-initdb.d/`).
- Поднят контейнер БД + соответствующий web-интерфейс в одной docker-сети.
- Проверка: SQL-запрос к таблице и HTTP-проверка UI (`curl`).
- Ограничение: headless WSL, проверка через CLI/логи.

## 📸 Скриншот результата

![Скриншот результата — PostgreSQL_CloudBeaver](evidence/screenshot.png)
> Реальный снимок вывода команд (`Docker/Dockerfile/PostgreSQL_CloudBeaver/execution.log`).
