# Шпаргалка по базам данных и Python (Демо-экзамен)

## 1. Правила 3НФ и именования
* **Именование:** нижний регистр `snake_case` для БД, таблиц, столбцов и ограничений (`chudo_obuv`, `order_items`, `fk_users_role`). Ключевые слова SQL — `UPPERCASE`.
* **1НФ:** только атомарные значения (никаких списков через запятую в одной ячейке), в каждой таблице есть `PRIMARY KEY`.
* **2НФ:** каждый неключевой столбец зависит от **всего** первичного ключа целиком (без частичных зависимостей от составного ключа).
* **3НФ:** неключевые столбцы зависят **только** от первичного ключа, а не от других неключевых столбцов:
  * В `users` храним `role_id`, а `role_name` — только в `roles`.
  * В `order_items` фиксируем `unit_price` на момент заказа, чтобы изменение цены в каталоге не меняло старые заказы.

---

## 2. Базовые шаблоны DDL и DML (MySQL)

```sql
CREATE DATABASE IF NOT EXISTS db_name
    CHARACTER SET utf8mb4
    COLLATE utf8mb4_unicode_ci;

USE db_name;

-- Родительская таблица (создаётся и заполняется ПЕРВОЙ)
CREATE TABLE roles (
    role_id INT AUTO_INCREMENT PRIMARY KEY,
    role_name VARCHAR(100) NOT NULL UNIQUE
);

-- Дочерняя таблица (создаётся и заполняется ВТОРОЙ)
CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    full_name VARCHAR(150) NOT NULL,
    login VARCHAR(50) NOT NULL UNIQUE,
    role_id INT NOT NULL,
    CONSTRAINT fk_users_role FOREIGN KEY (role_id) REFERENCES roles(role_id)
);

-- Частые операции изменения структуры и данных
ALTER TABLE users ADD COLUMN email VARCHAR(120) UNIQUE;
UPDATE roles SET role_name = 'manager' WHERE role_id = 2;
DELETE FROM users WHERE user_id = 5;
```

### Основные типы данных
| Тип данных | Назначение |
| :--- | :--- |
| `INT` | Целые числа (ID, количество) |
| `DECIMAL(10, 2)` | Деньги и точные дроби (не использовать `FLOAT`) |
| `VARCHAR(n)` | Короткие строки (имена, логины, названия) |
| `TEXT` | Длинный текст (описания, комментарии) |
| `DATE` / `DATETIME` | Дата и время в формате `'YYYY-MM-DD'` / `'YYYY-MM-DD HH:MM:SS'` |

---

## 3. Основные запросы `SELECT` и `JOIN`

```sql
-- Внутреннее соединение родительской и дочерней таблиц
SELECT u.user_id, u.full_name, r.role_name
FROM users u
JOIN roles r ON u.role_id = r.role_id
WHERE r.role_name = 'admin'
ORDER BY u.full_name ASC;

-- Агрегация с GROUP BY и фильтрацией HAVING
SELECT o.order_id, SUM(oi.quantity * oi.unit_price) AS total_amount
FROM orders o
JOIN order_items oi ON o.order_id = oi.order_id
GROUP BY o.order_id
HAVING total_amount > 1000;
```

---

## 4. Горячие клавиши MySQL Workbench и экспорт ERD
* **Выполнить текущий запрос (под курсором):** `Ctrl + Enter`
* **Выполнить весь скрипт / выделенный фрагмент:** `Ctrl + Shift + Enter`
* **Форматировать SQL:** `Ctrl + B`
* **Сгенерировать ERD:**
  1. `Database` -> `Reverse Engineer...` (`Ctrl + R`)
  2. Выбрать подключение -> выбрать нужную БД -> `Next` -> `Execute` -> `Finish`
* **Оформить и экспортировать:**
  1. Раздвинуть блоки таблиц, чтобы линии связей не пересекались.
  2. Сохранить модель: `File` -> `Save Model As...` (`.mwb`).
  3. Экспортировать PDF: `File` -> `Export` -> `Export as Single Page PDF...` (`ERD_module_1.pdf`).

---

## 5. Подключение из Python (`mysql-connector-python`)

Установка драйвера в терминале (выполнить в первые 15 минут с интернетом):
```bash
pip install mysql-connector-python
```

Шаблон подключения и выполнения запросов:
```python
import mysql.connector

conn = mysql.connector.connect(
    host="127.0.0.1",
    port=3306,
    user="root",
    password="PASSWORD",
    database="db_name",
)

try:
    with conn.cursor(dictionary=True) as cur:
        # Чтение данных (SELECT)
        cur.execute("SELECT * FROM users WHERE role_id = %s", (1,))
        rows = cur.fetchall()
        for row in rows:
            print(row)

        # Запись данных (INSERT / UPDATE / DELETE)
        cur.execute("INSERT INTO roles (role_name) VALUES (%s)", ("guest",))
        new_id = cur.lastrowid
        conn.commit()
except mysql.connector.Error as err:
    conn.rollback()
    print("Ошибка БД:", err)
finally:
    conn.close()
```

---

## 6. Быстрая диагностика ошибок
* **Error 1452 (`Cannot add or update a child row`):** родительский ID ещё не существует — сначала заполняйте родительские таблицы, затем дочерние.
* **Error 1451 (`Cannot delete or update a parent row`):** на запись ссылаются дочерние строки — сначала удалите или обновите дочерние записи.
* **Error 1046 (`No database selected`):** выполните `USE db_name;` или дважды кликните по нужной схеме в левой панели **Schemas**.
* **Данные не сохранились после `INSERT` из Python:** забыли вызвать `conn.commit()`.
* **Синтаксическая ошибка в запросе из Python:** использовали `?` вместо `%s` (в MySQL используется `%s`, в SQLite — `?`).