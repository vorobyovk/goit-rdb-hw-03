# Домашнє завдання — Тема 3. Завантаження даних та основи SQL. DQL команди

Коротко: написати SQL запити для отримання інформації з датасету - команди
вибору даних, агрегації та фільтрації.

## Опис домашнього завдання

У цьому домашньому завданні вам необхідно застосувати свої знання для отримання
конкретної інформації із завантаженого датасету, а саме написати кілька SQL
команд — запитів до даних.

**Що потрібно зробити**

1. Напишіть SQL команду, за допомогою якої можна:

   - вибрати всі стовпчики (За допомогою wildcard "\*") з таблиці products;
   - вибрати тільки стовпчики name, phone з таблиці shippers, та перевірте
     правильність її виконання в MySQL Workbench.

2. Напишіть SQL команду, за допомогою якої можна знайти середнє, максимальне та
   мінімальне значення стовпчика price таблички products, та перевірте
   правильність її виконання в MySQL Workbench.

3. Напишіть SQL команду, за допомогою якої можна обрати унікальні значення
   колонок category_id та price таблиці products. Оберіть порядок виведення на
   екран за спаданням значення price та виберіть тільки 10 рядків. Перевірте
   правильність виконання команди в MySQL Workbench.

4. Напишіть SQL команду, за допомогою якої можна знайти кількість продуктів
   (рядків), які знаходиться в цінових межах від 20 до 100, та перевірте
   правильність її виконання в MySQL Workbench.

5. Напишіть SQL команду, за допомогою якої можна знайти кількість продуктів
   (рядків) та середню ціну (price) у кожного постачальника (supplier_id), та
   перевірте правильність її виконання в MySQL Workbench.

---

## Скріншоти виконання

1.1. **Вибір всіх стовпчиків з таблиці products**

```
SELECT * FROM products;
```

![1_1_select_all.png](screenshots/1_1_select_all.png)

1.2. **Вибір окремих стовпчиків з таблиці shippers**

```
SELECT name, phone FROM shippers;
```

![1_2_select_name_phone.png](screenshots/1_2_select_name_phone.png)

2. **Агрегатні функції для цін продуктів**

   ```
   SELECT
       AVG(price) AS average_price,
       MAX(price) AS max_price,
       MIN(price) AS min_price
   FROM products;
   ```

   ![2_aggregate_functions.png](screenshots/2_aggregate_functions.png)

3. **Унікальні значення з сортуванням та обмеженням**

   ```
   SELECT DISTINCT category_id, price
   FROM products
   ORDER BY price DESC
   LIMIT 10;
   ```

   ![3_distinct_order_limit.png](screenshots/3_distinct_order_limit.png)

4. **Підрахунок продуктів у цінових межах**

   ```
   SELECT COUNT(*) AS product_count
   FROM products
   WHERE price BETWEEN 20 AND 100;
   ```

   ![4_count_with_range.png](screenshots/4_count_with_range.png)

5. **Групування даних за постачальниками**
   ```
   SELECT
       supplier_id,
       COUNT(*) AS product_count,
       AVG(price) AS average_price
   FROM products
   GROUP BY supplier_id;
   ```
   ![5_group_by_supplier.png](screenshots/5_group_by_supplier.png)
