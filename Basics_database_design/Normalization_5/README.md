# Лабораторная №5 — нормализация (заказы/классификация товаров)

- [⬅️ Назад к Basics DB Design](../README.md) · [К корню репозитория](../README.md)


## Что сделано
- Создана ненормализованная таблица заказов с клиентом и товарной классификацией.
- Нормализация до 3НФ: `clients`, `categories`, `products`, `orders`, `order_items`.
- Проверка: суммы до/после совпадают (`12550.00`).

## Файлы
- `run.sh`, `execution.log`, `dump.sql`, `my_actions.log`, `my.cnf`.

## 📸 Скриншот результата

![Скриншот результата — Normalization_5](evidence/screenshot.png)
> Реальный снимок вывода команд (`Basics_database_design/Normalization_5/execution.log`).
