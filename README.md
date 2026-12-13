# Звіт з лабораторної роботи 3. Модифікація даних та транзакції

**Виконав:** Шавирін Ярослав Олексійович
**Група:** ІПЗ-31
**Варіант:** Система управління бібліотекою

## Мета роботи

Здобути практичні навички безпечної модифікації даних у реляційних базах даних, опанувати механізми транзакцій для забезпечення цілісності даних, навчитися працювати з обмеженнями цілісності та каскадними операціями при зміні взаємопов'язаних записів.

## Виконання роботи

### Рівень 1. Базові операції модифікації

#### Крок 1. Створення структури бази даних

Створено базу даних для системи управління бібліотекою з чотирма основними таблицями.

```sql
CREATE DATABASE library_lab3;
```

**Таблиця авторів з обмеженнями:**

```sql
CREATE TABLE authors (
    author_id SERIAL PRIMARY KEY,
    full_name VARCHAR(120) NOT NULL UNIQUE,
    country VARCHAR(60) DEFAULT 'Unknown'
);
```

**Таблиця книг з розширеними обмеженнями:**

```sql
CREATE TABLE books (
    book_id SERIAL PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    author_id INTEGER NOT NULL REFERENCES authors(author_id) ON DELETE RESTRICT,
    isbn VARCHAR(20) NOT NULL UNIQUE,
    published_year INTEGER CHECK (published_year BETWEEN 1450 AND 2026),
    total_copies INTEGER NOT NULL CHECK (total_copies >= 0),
    available_copies INTEGER NOT NULL CHECK (available_copies >= 0),
    CONSTRAINT chk_available_le_total CHECK (available_copies <= total_copies)
);
```

**Таблиця читачів:**

```sql
CREATE TABLE readers (
    reader_id SERIAL PRIMARY KEY,
    full_name VARCHAR(120) NOT NULL,
    email VARCHAR(120) NOT NULL UNIQUE,
    registered_at DATE NOT NULL DEFAULT CURRENT_DATE
);
```

**Таблиця видач:**

```sql
CREATE TABLE loans (
    loan_id SERIAL PRIMARY KEY,
    book_id INTEGER NOT NULL REFERENCES books(book_id) ON DELETE CASCADE,
    reader_id INTEGER NOT NULL REFERENCES readers(reader_id) ON DELETE RESTRICT,
    loan_date DATE NOT NULL DEFAULT CURRENT_DATE,
    due_date DATE NOT NULL,
    returned_date DATE,
    CONSTRAINT chk_due_after_loan CHECK (due_date >= loan_date),
    CONSTRAINT chk_return_after_loan CHECK (returned_date IS NULL OR returned_date >= loan_date)
);
```

**Результат створення структури:**

![alt text](3/image-80.png)

#### Крок 2. Додавання тестових даних

Виконано вставку початкових даних у всі створені таблиці.

**Додавання авторів:**

```sql
INSERT INTO authors (full_name, country) VALUES
    ('Іван Франко', 'Україна'),
    ('Джордж Орвелл', 'Велика Британія');
```

**Результат вставки:**

```
INSERT 0 2
```

**Додавання книг:**

```sql
INSERT INTO books (title, author_id, isbn, published_year, total_copies, available_copies) VALUES
    ('Захар Беркут', 1, '978-966-03-1001-1', 1883, 5, 5),
    ('1984', 2, '978-966-03-1002-8', 1949, 3, 2);
```

**Додавання читачів:**

```sql
INSERT INTO readers (full_name, email) VALUES
    ('Олена Коваль', 'olena.koval@example.com'),
    ('Максим Ткач', 'maksym.tkach@example.com');
```

![alt text](3/image-82.png)

#### Крок 3. Безпечне оновлення записів

Продемонстровано важливість перевірки перед оновленням.

**Перевірка поточного стану:**

```sql
-- 1. Перевіряємо, які саме записи потраплять під оновлення
SELECT book_id, title, total_copies, available_copies
FROM books
WHERE isbn = '978-966-03-1001-1';
```

**Результат перевірки:**

 book_id |    title     | total_copies | available_copies
---------+--------------+--------------+------------------
       1 | Захар Беркут |            5 |                5
(1 row) 

**Безпечне оновлення з умовою:**

```sql
-- 2. Оновлюємо конкретний запис за унікальним ключем / ISBN
UPDATE books
SET total_copies = total_copies + 2,
    available_copies = available_copies + 2
WHERE isbn = '978-966-03-1001-1';
```

**Результат:**

```
UPDATE 1
```

**Перевірка після оновлення:**

```sql
-- 3. Позначаємо повернення книги за конкретним loan_id
UPDATE loans
SET returned_date = CURRENT_DATE
WHERE loan_id = 1 AND returned_date IS NULL;

-- 4. Та перевіряєм знову
```
**Перевірка після оновлення:**


 book_id |    title     | total_copies | available_copies
---------+--------------+--------------+------------------
       1 | Захар Беркут |            7 |                7
(1 row)


![alt text](3/image-83.png)

#### Крок 4. Видалення записів з урахуванням зовнішніх ключів

Реалізовано процес видачі книги як атомарну операцію.

```sql
-- 1. Спроба видалити читача, у якого є запис у loans -> отримаємо помилку FOREIGN KEY (RESTRICT)
DELETE FROM readers WHERE reader_id = 1;
```

![alt text](3/image-84.png)

```sql
-- 2. Видалення читача без активних/історичних видач -> спрацює успішно
DELETE FROM readers WHERE reader_id = 2;
```

![alt text](3/image-85.png)


```sql
-- 3. Видалення книги з loan_id = 1 (спрацює CASCADE для пов'язаного запису в loans)
DELETE FROM loans WHERE loan_id = 1;
DELETE FROM books WHERE book_id = 2;
```

![alt text](3/image-86.png)


**Аналіз транзакції:**

Транзакція забезпечила атомарність операції видачі книги. Обидві операції (додавання запису в lendings та зменшення available_copies) виконалися як єдине ціле. Якби одна з операцій завершилася помилкою, обидві були б скасовані завдяки механізму транзакцій.


#### Крок 5. Прості транзакції для групування операцій

**При видачі книги читачу логічно об'єднати додавання запису в loans і зменшення available_copies у books в одну транзакцію:**

```sql
BEGIN;

INSERT INTO loans (book_id, reader_id, loan_date, due_date)
VALUES (1, 1, CURRENT_DATE, CURRENT_DATE + INTERVAL '14 days');

UPDATE books
SET available_copies = available_copies - 1
WHERE book_id = 1 AND available_copies > 0;

COMMIT;
```
**Висновок:**

Після COMMIT обидві зміни одночасно стають видимими іншим підключенням.

![alt text](3/image-87.png)

#### Крок 6. Демонстрація роботи механізму ROLLBACK при помилках

Виконано видалення з попередньою перевіркою впливу на пов'язані дані.

**Якщо всередині транзакції виникає помилка або ви вирішуєте скасувати зміни, ROLLBACK відкочує всі виконані в межах транзакції операції:**


```sql
-- Перевіряємо поточне значення перед транзакцією
SELECT book_id, available_copies FROM books WHERE book_id = 1;

BEGIN;

-- Ця зміна поки існує лише в межах поточної транзакції
UPDATE books
SET available_copies = 0
WHERE book_id = 1;

-- Тут виникає помилка (неіснуючий reader_id = 9999)
INSERT INTO loans (book_id, reader_id, loan_date, due_date)
VALUES (1, 9999, CURRENT_DATE, CURRENT_DATE + INTERVAL '7 days');

-- Скасовуємо всю транзакцію (включно з попереднім UPDATE)
ROLLBACK;

-- Перевіряємо: available_copies повернулося до початкового значення
SELECT book_id, available_copies FROM books WHERE book_id = 1;
```
![alt text](3/image-88.png)



## Висновки

У результаті виконання лабораторної роботи здобуто практичні навички роботи з базовими операціями модифікації даних та простими транзакціями у реляційній базі даних PostgreSQL:

1. Створено структуру бази даних `library_lab3` для системи управління бібліотекою (`authors`, `books`, `readers`, `lendings`) із застосуванням обмежень цілісності (`PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`, `CHECK` та `DEFAULT`).
2. Виконано наповнення таблиць початковими даними (`INSERT`) та перевірено дотримання правил цілісності при додаванні записів.
3. Опановано безпечне оновлення записів (`UPDATE`) з обов'язковим використанням умови `WHERE` та попередньою перевіркою цільових рядків через `SELECT`.
4. Реалізовано групування взаємопов'язаних операцій (видача книги та зменшення кількості доступних примірників) у просту транзакцію за допомогою `BEGIN` і `COMMIT` для забезпечення її атомарності.
5. Продемонстровано роботу механізму `ROLLBACK` при виникненні помилки порушення зовнішнього ключа (`ON DELETE RESTRICT`), що дозволило повернути базу даних у початковий узгоджений стан.
6. Виконано безпечне видалення записів (`DELETE`) з попереднім аналізом залежностей та урахуванням зовнішніх ключів.
