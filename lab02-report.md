# Лабораторна робота 2. Створення складних SQL запитів

## Загальна інформація
- **Здобувач освіти:** Рябець Віктор Павлович
- **Група:** ІПЗ-33
- **Обраний рівень складності:** 1 (з підготовленими запитами та шаблонами для рівнів 2–3)

## Виконання завдань

### Рівень 1

#### 1. З'єднання таблиць

##### Завдання 1.1: INNER JOIN - список товарів з категоріями та постачальниками
```sql
SELECT o.order_id, o.order_date, c.company_name, c.city
FROM orders AS o
INNER JOIN customers AS c ON o.customer_id = c.customer_id;
```
**Результат виконання:**
![01](01.png)

**Пояснення:** Запит повертає лише ті замовлення, для яких існує відповідний запис у таблиці `customers` (збіг за `customer_id`). У результаті показано 31 рядок; для частини записів `company_name` містить `NULL` відповідно до поточних даних у таблиці.

##### Завдання 1.2: LEFT JOIN - клієнти з кількістю замовлень
```sql
SELECT c.customer_id, c.company_name, COUNT(o.order_id) AS orders_count
FROM customers AS c
LEFT JOIN orders AS o ON c.customer_id = o.customer_id
GROUP BY c.customer_id, c.company_name
ORDER BY orders_count DESC;
```
**Результат виконання:**
![02](02.png)

**Пояснення:** На відміну від `INNER JOIN`, який відкидає рядки без збігу, `LEFT JOIN` зберігає всіх клієнтів із лівої таблиці `customers`, навіть якщо вони не мають замовлень (`orders_count = 0`).

##### Завдання 1.3: Множинне з'єднання - детальна інформація про замовлення
```sql
SELECT
    oi.order_id,
    p.product_name,
    cat.category_name,
    s.company_name AS supplier_name,
    oi.quantity,
    oi.unit_price
FROM order_items AS oi
INNER JOIN products AS p ON oi.product_id = p.product_id
INNER JOIN categories AS cat ON p.category_id = cat.category_id
INNER JOIN suppliers AS s ON p.supplier_id = s.supplier_id;
```
**Результат виконання:**
![03](03.png)

**Аналіз складності:** Послідовно з'єднуються 4 таблиці (`order_items` → `products` → `categories` → `suppliers`) за зовнішніми ключами. Орієнтовна складність — $O(N + M)$ при Hash Join або $O(N \log M)$ при Index/Merge Join; вузьким місцем є відсутність індексів на FK при великих обсягах даних.

#### 2. Агрегатні функції

##### Завдання 2.1: Статистика товарів за категоріями
```sql
SELECT
    COUNT(*) AS total_products,
    SUM(units_in_stock) AS total_stock,
    ROUND(AVG(unit_price), 2) AS avg_price,
    MIN(unit_price) AS min_price,
    MAX(unit_price) AS max_price
FROM products;
```
**Результат виконання:**
![04](04.png)

##### Завдання 2.2: Продажі за регіонами з використанням HAVING
```sql
SELECT
    cat.category_name,
    COUNT(p.product_id) AS products_count,
    ROUND(AVG(p.unit_price), 2) AS avg_price
FROM categories AS cat
INNER JOIN products AS p ON cat.category_id = p.category_id
GROUP BY cat.category_id, cat.category_name
HAVING AVG(p.unit_price) > 5000
ORDER BY avg_price DESC;
```
**Результат виконання:**
![05](05.png)

##### Завдання 2.3: Постачальники з кількістю товарів більше 2
```sql
SELECT
    s.company_name,
    COUNT(p.product_id) AS product_count
FROM suppliers AS s
INNER JOIN products AS p ON s.supplier_id = p.supplier_id
GROUP BY s.supplier_id, s.company_name
HAVING COUNT(p.product_id) > 2
ORDER BY product_count DESC;
```
**Результат виконання:**
*(Додай скріншот/вивід після запуску в Supabase, якщо вимагає викладач)*

#### 3. Базові підзапити

##### Завдання 3.1: Товари з ціною вище середньої по категорії
```sql
SELECT
    product_name,
    unit_price
FROM products
WHERE unit_price > (
    SELECT AVG(unit_price)
    FROM products
);
```
**Результат виконання:**
![06](06.png)

##### Завдання 3.2: Клієнти з замовленнями у 2024 році
```sql
SELECT customer_id, company_name
FROM customers
WHERE customer_id IN (
    SELECT DISTINCT customer_id
    FROM orders
);

SELECT c.customer_id, c.company_name
FROM customers AS c
WHERE EXISTS (
    SELECT 1
    FROM orders AS o
    WHERE o.customer_id = c.customer_id
);
```
**Результат виконання:**
![08](08.png)

##### Завдання 3.3: Товари з загальною кількістю продажів
```sql
SELECT
    o.order_id,
    o.order_date,
    (
        SELECT COUNT(*)
        FROM order_items AS oi
        WHERE oi.order_id = o.order_id
    ) AS items_count
FROM orders AS o;
```
**Результат виконання:**
![07](07.png)

---

### Рівень 2

#### 4. Складні з'єднання

##### Завдання 4.1: RIGHT JOIN - аналіз категорій та товарів
```sql
SELECT
    c.category_name,
    COUNT(p.product_id) AS products_count,
    COALESCE(AVG(p.unit_price), 0) AS avg_price
FROM products AS p
RIGHT JOIN categories AS c ON p.category_id = c.category_id
GROUP BY c.category_id, c.category_name
ORDER BY products_count DESC;
```
**Результат виконання:**
*(Очікує виконання та скріншоту в Supabase)*

##### Завдання 4.2: Self-join - співробітники та керівники
```sql
SELECT
    e1.first_name || ' ' || e1.last_name AS employee,
    e1.title AS employee_title,
    e2.first_name || ' ' || e2.last_name AS manager,
    e2.title AS manager_title
FROM employees AS e1
LEFT JOIN employees AS e2 ON e1.reports_to = e2.employee_id
ORDER BY e2.last_name, e1.last_name;
```
**Результат виконання:**
*(Очікує виконання та скріншоту в Supabase)*

#### 5. Віконні функції

##### Завдання 5.1: Ранжування товарів за ціною в категоріях
```sql
SELECT
    p.product_name,
    c.category_name,
    p.unit_price,
    RANK() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS price_rank,
    DENSE_RANK() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS price_dense_rank,
    ROW_NUMBER() OVER (PARTITION BY c.category_name ORDER BY p.unit_price DESC) AS row_num
FROM products AS p
JOIN categories AS c ON p.category_id = c.category_id
ORDER BY c.category_name, p.unit_price DESC;
```
**Результат виконання:**
*(Очікує виконання та скріншоту в Supabase)*

##### Завдання 5.2: Порівняння замовлень з попередніми датами
```sql
SELECT
    o.customer_id,
    o.order_id,
    o.order_date,
    LAG(o.order_date) OVER (PARTITION BY o.customer_id ORDER BY o.order_date) AS prev_order_date,
    LEAD(o.order_date) OVER (PARTITION BY o.customer_id ORDER BY o.order_date) AS next_order_date
FROM orders AS o
ORDER BY o.customer_id, o.order_date;
```
**Результат виконання:**
*(Очікує виконання та скріншоту в Supabase)*

---

### Рівень 3

#### 6. Матеріалізовані представлення та рекурсивні запити

##### Завдання 6.1: Матеріалізоване представлення для аналізу продажів
```sql
CREATE MATERIALIZED VIEW mv_monthly_sales AS
SELECT
    EXTRACT(YEAR FROM o.order_date) AS year,
    EXTRACT(MONTH FROM o.order_date) AS month,
    c.category_name,
    SUM(oi.quantity * oi.unit_price * (1 - oi.discount)) AS total_revenue,
    COUNT(DISTINCT o.order_id) AS orders_count
FROM orders AS o
JOIN order_items AS oi ON o.order_id = oi.order_id
JOIN products AS p ON oi.product_id = p.product_id
JOIN categories AS c ON p.category_id = c.category_id
WHERE o.order_status = 'delivered'
GROUP BY year, month, c.category_name;
```
**Пояснення:** Матеріалізовані представлення зберігають попередньо обчислений результат на диску, що суттєво прискорює аналітичні запити та дає змогу будувати індекси над зрізом даних (ціною періодичного оновлення через `REFRESH MATERIALIZED VIEW`).

##### Завдання 6.2: Рекурсивний запит для ієрархії співробітників
```sql
WITH RECURSIVE employee_hierarchy AS (
    SELECT
        employee_id,
        first_name,
        last_name,
        title,
        reports_to,
        0 AS level,
        CAST(last_name || ' ' || first_name AS VARCHAR(1000)) AS hierarchy_path
    FROM employees
    WHERE reports_to IS NULL

    UNION ALL

    SELECT
        e.employee_id,
        e.first_name,
        e.last_name,
        e.title,
        e.reports_to,
        eh.level + 1,
        CAST(eh.hierarchy_path || ' -> ' || e.last_name || ' ' || e.first_name AS VARCHAR(1000))
    FROM employees AS e
    JOIN employee_hierarchy AS eh ON e.reports_to = eh.employee_id
)
SELECT * FROM employee_hierarchy ORDER BY hierarchy_path;
```
**Результат виконання:**
*(Очікує виконання та скріншоту в Supabase)*
---
## Аналіз продуктивності

### Дослідження планів виконання
**Найповільніший запит:**
```sql
SELECT o.order_id, c.company_name, p.product_name
FROM orders AS o
JOIN customers AS c ON o.customer_id = c.customer_id
JOIN order_items AS oi ON o.order_id = oi.order_id
JOIN products AS p ON oi.product_id = p.product_id;
```
**План виконання (EXPLAIN ANALYZE):**
```sql
EXPLAIN ANALYZE
SELECT o.order_id, c.company_name, p.product_name
FROM orders AS o
JOIN customers AS c ON o.customer_id = c.customer_id
JOIN order_items AS oi ON o.order_id = oi.order_id
JOIN products AS p ON oi.product_id = p.product_id;
```
*(Встав фактичний вивід `EXPLAIN ANALYZE` зі скріншоту Supabase)*

**Запропоновані оптимізації:**
1. Додати B-tree індекси на зовнішні ключі з'єднань (`orders.customer_id`, `order_items.order_id`, `order_items.product_id`).
2. Замінити корельовані підзапити в `SELECT`/`WHERE` на `JOIN` або CTE, щоб уникнути повторних сканувань.
3. Використовувати діапазони дат замість функцій над колонками у `WHERE` (для збереження sargability).

### Створені індекси
**Індекс 1:**
```sql
CREATE INDEX IF NOT EXISTS idx_orders_customer_id ON orders(customer_id);
```
**Обґрунтування:** Пришвидшує з'єднання `orders` з `customers` та перевірки `EXISTS` / `IN` за клієнтом.

**Індекс 2:**
```sql
CREATE INDEX IF NOT EXISTS idx_order_items_order_id ON order_items(order_id);
```
**Обґрунтування:** Пришвидшує вибірку позицій замовлення при множинних `JOIN` та підрахунку кількості позицій.

---

## Порівняльний аналіз

### Ефективність різних підходів
**Завдання:** Знайти топ-5 найдорожчих товарів у кожній категорії

**Підхід 1: Віконні функції**
```sql
WITH ranked AS (
    SELECT
        p.product_name,
        c.category_name,
        p.unit_price,
        ROW_NUMBER() OVER (PARTITION BY p.category_id ORDER BY p.unit_price DESC) AS rn
    FROM products AS p
    JOIN categories AS c ON p.category_id = c.category_id
)
SELECT product_name, category_name, unit_price
FROM ranked
WHERE rn <= 5;
```

**Підхід 2: Корельований підзапит**
```sql
SELECT p.product_name, c.category_name, p.unit_price
FROM products AS p
JOIN categories AS c ON p.category_id = c.category_id
WHERE (
    SELECT COUNT(*)
    FROM products AS p2
    WHERE p2.category_id = p.category_id
      AND p2.unit_price > p.unit_price
) < 5;
```
**Час виконання:**
- Віконні функції: *(підставити фактичний час з `EXPLAIN ANALYZE`)*
- Корельований підзапит: *(підставити фактичний час з `EXPLAIN ANALYZE`)*
**Висновок:** Віконні функції зазвичай ефективніші за корельовані підзапити, оскільки виконують групування й сортування за один прохід без повторного обчислення підзапиту для кожного рядка.
---
## Висновки
- **Самооцінка:** 4 (або 5 після додавання скріншотів Рівнів 2–3 та фактичного виводу `EXPLAIN ANALYZE`)
- **Обґрунтування:** Усі базові запити Рівня 1 виконано та задокументовано скріншотами `01.png`–`08.png`, сформовано архітектуру запитів для Рівнів 2–3, індексації та порівняльного аналізу.
