# درس شامل في قواعد البيانات باستخدام SQL

## مقدمة في قواعد البيانات
قواعد البيانات هي مجموعات منظمة من البيانات المخزنة إلكترونيًا. SQL هو اللغة القياسية لإدارة قواعد البيانات العلائقية (Relational Databases). يمكن استخدام SQL لإنشاء قواعد البيانات، إدارة الجداول، إدراج البيانات، استعلامها، تحديثها، وحذفها.

### أنواع قواعد البيانات الشائعة
- **MySQL**: مفتوح المصدر، شائع للتطبيقات الويب.
- **PostgreSQL**: متقدم، يدعم JSON وأنواع بيانات معقدة.
- **SQLite**: خفيف، لا يحتاج خادم، مثالي للتطبيقات المحلية.
- **SQL Server**: من Microsoft، قوي للمؤسسات.
- **Oracle**: متقدم، يستخدم في المؤسسات الكبيرة.

## إنشاء وإدارة قواعد البيانات

### إنشاء قاعدة بيانات
```sql
CREATE DATABASE my_database;
```

### استخدام قاعدة بيانات
```sql
USE my_database;
```

### إسقاط قاعدة بيانات
```sql
DROP DATABASE my_database;
```

## الجداول (Tables)

### أنواع البيانات الشائعة
- **INT**: أرقام صحيحة
- **VARCHAR(n)**: نص متغير الطول (حتى n حرف)
- **TEXT**: نص طويل
- **DATE**: تاريخ
- **DATETIME**: تاريخ ووقت
- **FLOAT**: أرقام عشرية
- **BOOLEAN**: صحيح/خطأ

### إنشاء جدول
```sql
CREATE TABLE employees (
    id INT PRIMARY KEY AUTO_INCREMENT,
    first_name VARCHAR(50),
    last_name VARCHAR(50),
    salary DECIMAL(10,2),
    hire_date DATE
);
```

### تعديل جدول
```sql
-- إضافة عمود
ALTER TABLE employees ADD COLUMN department VARCHAR(50);

-- حذف عمود
ALTER TABLE employees DROP COLUMN department;

-- تغيير نوع عمود
ALTER TABLE employees MODIFY COLUMN salary FLOAT;
```

### حذف جدول
```sql
DROP TABLE employees;
```

## العمليات الأساسية على البيانات

### إدراج بيانات (INSERT)
```sql
INSERT INTO employees (first_name, last_name, salary, hire_date)
VALUES ('أحمد', 'محمد', 5000.00, '2023-01-15');

-- إدراج متعدد
INSERT INTO employees (first_name, last_name, salary, hire_date)
VALUES 
    ('فاطمة', 'علي', 4500.00, '2023-02-20'),
    ('محمد', 'حسن', 5500.00, '2023-03-10');
```

### استعلام البيانات (SELECT)
```sql
-- جميع البيانات
SELECT * FROM employees;

-- أعمدة محددة
SELECT first_name, last_name, salary FROM employees;

-- مع شرط
SELECT * FROM employees WHERE salary > 5000;

-- ترتيب
SELECT * FROM employees ORDER BY salary DESC;

-- تجميع
SELECT department, AVG(salary) FROM employees GROUP BY department;
```

### تحديث البيانات (UPDATE)
```sql
UPDATE employees SET salary = 6000 WHERE id = 1;
```

### حذف البيانات (DELETE)
```sql
DELETE FROM employees WHERE id = 1;
```

## الاستعلامات المتقدمة

### الشروط (WHERE)
```sql
SELECT * FROM employees WHERE salary BETWEEN 4000 AND 6000;
SELECT * FROM employees WHERE first_name LIKE 'أح%';
SELECT * FROM employees WHERE department IN ('IT', 'HR');
```

### الربط (JOIN)
```sql
-- INNER JOIN
SELECT e.first_name, d.name AS department_name
FROM employees e
INNER JOIN departments d ON e.department_id = d.id;

-- LEFT JOIN
SELECT e.first_name, d.name AS department_name
FROM employees e
LEFT JOIN departments d ON e.department_id = d.id;

-- RIGHT JOIN
SELECT e.first_name, d.name AS department_name
FROM employees e
RIGHT JOIN departments d ON e.department_id = d.id;

-- FULL OUTER JOIN (في بعض أنظمة قواعد البيانات)
SELECT e.first_name, d.name AS department_name
FROM employees e
FULL OUTER JOIN departments d ON e.department_id = d.id;
```

### التجميع (GROUP BY و HAVING)
```sql
SELECT department, COUNT(*) as employee_count, AVG(salary)
FROM employees
GROUP BY department
HAVING AVG(salary) > 5000;
```

### الاستعلامات الفرعية (Subqueries)
```sql
-- استعلام فرعي في WHERE
SELECT * FROM employees 
WHERE salary > (SELECT AVG(salary) FROM employees);

-- استعلام فرعي في FROM
SELECT dept_name, avg_salary
FROM (
    SELECT department, AVG(salary) as avg_salary
    FROM employees
    GROUP BY department
) AS dept_avg;
```

## المفاتيح والقيود

### المفتاح الأساسي (Primary Key)
```sql
CREATE TABLE users (
    id INT PRIMARY KEY,
    username VARCHAR(50) UNIQUE,
    email VARCHAR(100)
);
```

### المفتاح الخارجي (Foreign Key)
```sql
CREATE TABLE orders (
    id INT PRIMARY KEY,
    user_id INT,
    order_date DATE,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### القيود الأخرى
```sql
CREATE TABLE products (
    id INT PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10,2) CHECK (price > 0),
    category VARCHAR(50) DEFAULT 'General'
);
```

## الفهارس (Indexes)
```sql
-- إنشاء فهرس
CREATE INDEX idx_employee_salary ON employees(salary);

-- فهرس مركب
CREATE INDEX idx_employee_name ON employees(last_name, first_name);

-- حذف فهرس
DROP INDEX idx_employee_salary;
```

## الدوال في SQL
SQL يحتوي على العديد من الدوال المدمجة التي تساعد في معالجة البيانات. إليك بعض الأمثلة:

### دوال تجميع (Aggregate Functions)
- **SUM()**: تحسب مجموع القيم في عمود.
  ```sql
  SELECT SUM(salary) FROM employees;
  ```
- **AVG()**: تحسب المتوسط.
  ```sql
  SELECT AVG(salary) FROM employees;
  ```
- **COUNT()**: تحسب عدد الصفوف.
  ```sql
  SELECT COUNT(*) FROM employees;
  ```
- **MAX()**: تحسب القيمة الأكبر.
  ```sql
  SELECT MAX(salary) FROM employees;
  ```
- **MIN()**: تحسب القيمة الأصغر.
  ```sql
  SELECT MIN(salary) FROM employees;
  ```

### دوال نصية (String Functions)
- **CONCAT()**: يجمع سلاسل نصية.
  ```sql
  SELECT CONCAT(first_name, ' ', last_name) AS full_name FROM employees;
  ```
- **UPPER()**: يحول النص إلى أحرف كبيرة.
  ```sql
  SELECT UPPER(name) FROM products;
  ```
- **LOWER()**: يحول النص إلى أحرف صغيرة.
  ```sql
  SELECT LOWER(name) FROM products;
  ```
- **SUBSTRING()**: يستخرج جزء من النص.
  ```sql
  SELECT SUBSTRING(name, 1, 5) FROM products;
  ```
- **LENGTH()**: يعطي طول النص.
  ```sql
  SELECT LENGTH(name) FROM products;
  ```

### دوال تاريخ ووقت (Date Functions)
- **NOW()**: يعطي التاريخ والوقت الحالي.
  ```sql
  SELECT NOW();
  ```
- **DATE()**: يستخرج التاريخ من تاريخ ووقت.
  ```sql
  SELECT DATE(order_date) FROM orders;
  ```
- **YEAR()**: يستخرج السنة.
  ```sql
  SELECT YEAR(birth_date) FROM employees;
  ```
- **MONTH()**: يستخرج الشهر.
  ```sql
  SELECT MONTH(hire_date) FROM employees;
  ```
- **DAY()**: يستخرج اليوم.
  ```sql
  SELECT DAY(order_date) FROM orders;
  ```
- **DATEDIFF()**: يحسب الفرق بين تاريخين.
  ```sql
  SELECT DATEDIFF(NOW(), hire_date) FROM employees;
  ```

### دوال رياضية (Math Functions)
- **ABS()**: القيمة المطلقة.
  ```sql
  SELECT ABS(-5);
  ```
- **ROUND()**: تقريب رقم.
  ```sql
  SELECT ROUND(3.14159, 2);
  ```
- **CEIL()**: تقريب لأعلى.
  ```sql
  SELECT CEIL(3.1);
  ```
- **FLOOR()**: تقريب لأسفل.
  ```sql
  SELECT FLOOR(3.9);
  ```

## الإجراءات المخزنة والمشغلات

### الإجراءات المخزنة (Stored Procedures)
```sql
DELIMITER //
CREATE PROCEDURE get_employee_salary(IN emp_id INT)
BEGIN
    SELECT salary FROM employees WHERE id = emp_id;
END //
DELIMITER ;

-- استدعاء الإجراء
CALL get_employee_salary(1);
```

### المشغلات (Triggers)
```sql
CREATE TRIGGER update_salary_log
AFTER UPDATE ON employees
FOR EACH ROW
BEGIN
    INSERT INTO salary_log (employee_id, old_salary, new_salary, change_date)
    VALUES (OLD.id, OLD.salary, NEW.salary, NOW());
END;
```

## أمان قواعد البيانات

### إنشاء مستخدمين
```sql
CREATE USER 'new_user'@'localhost' IDENTIFIED BY 'password';
```

### منح صلاحيات
```sql
GRANT SELECT, INSERT ON my_database.* TO 'new_user'@'localhost';
```

### إلغاء صلاحيات
```sql
REVOKE INSERT ON my_database.* FROM 'new_user'@'localhost';
```

### حذف مستخدم
```sql
DROP USER 'new_user'@'localhost';
```

## أمثلة عملية

### إنشاء قاعدة بيانات لمتجر إلكتروني
```sql
CREATE DATABASE ecommerce;

USE ecommerce;

CREATE TABLE customers (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    email VARCHAR(100) UNIQUE,
    phone VARCHAR(20)
);

CREATE TABLE products (
    id INT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100),
    price DECIMAL(10,2),
    stock INT
);

CREATE TABLE orders (
    id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT,
    order_date DATETIME DEFAULT CURRENT_TIMESTAMP,
    total DECIMAL(10,2),
    FOREIGN KEY (customer_id) REFERENCES customers(id)
);

CREATE TABLE order_items (
    id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT,
    product_id INT,
    quantity INT,
    price DECIMAL(10,2),
    FOREIGN KEY (order_id) REFERENCES orders(id),
    FOREIGN KEY (product_id) REFERENCES products(id)
);
```

### استعلام للحصول على تقرير المبيعات
```sql
SELECT 
    c.name AS customer_name,
    p.name AS product_name,
    oi.quantity,
    oi.price,
    (oi.quantity * oi.price) AS total
FROM customers c
JOIN orders o ON c.id = o.customer_id
JOIN order_items oi ON o.id = oi.order_id
JOIN products p ON oi.product_id = p.id
ORDER BY o.order_date DESC;
```

## كيفية العمل على ملفات متعددة في الدروس
عند العمل على دروس SQL، قد تحتاج إلى تقسيم المحتوى إلى ملفات متعددة لتنظيم أفضل. إليك كيفية القيام بذلك:

1. **إنشاء ملفات منفصلة لكل درس**: يمكنك إنشاء ملف SQL منفصل لكل موضوع، مثل `lesson1_basics.sql`، `lesson2_functions.sql`، إلخ.

2. **استخدام ملفات بيانات**: إذا كنت تستخدم قواعد بيانات مثل SQLite، يمكنك استيراد بيانات من ملفات CSV متعددة.
   ```sql
   .import file1.csv table1
   .import file2.csv table2
   ```

3. **تشغيل ملفات متعددة**: في أدوات مثل SQLite، يمكنك تشغيل ملفات SQL متعددة باستخدام الأمر `.read`.
   ```sql
   .read lesson1.sql
   .read lesson2.sql
   ```

4. **تنظيم المشروع**: استخدم مجلدات لتنظيم الدروس، مثل:
   - `/lessons/`: ملفات الدروس
   - `/data/`: ملفات البيانات
   - `/scripts/`: سكريبتات إضافية

5. **ربط الجداول عبر ملفات**: إذا كانت البيانات في ملفات منفصلة، يمكنك ربطها باستخدام JOIN في الاستعلامات.
   ```sql
   SELECT * FROM table1 JOIN table2 ON table1.id = table2.id;
   ```

بهذه الطريقة، يمكنك بناء دروس SQL شاملة ومنظمة عبر ملفات متعددة.

## الدوال في SQL
SQL يحتوي على العديد من الدوال المدمجة التي تساعد في معالجة البيانات. إليك بعض الأمثلة:

### دوال تجميع (Aggregate Functions)
- **SUM()**: تحسب مجموع القيم في عمود.
  ```sql
  SELECT SUM(salary) FROM employees;
  ```
- **AVG()**: تحسب المتوسط.
  ```sql
  SELECT AVG(salary) FROM employees;
  ```
- **COUNT()**: تحسب عدد الصفوف.
  ```sql
  SELECT COUNT(*) FROM employees;
  ```
- **MAX()**: تحسب القيمة الأكبر.
  ```sql
  SELECT MAX(salary) FROM employees;
  ```
- **MIN()**: تحسب القيمة الأصغر.
  ```sql
  SELECT MIN(salary) FROM employees;
  ```

### دوال نصية (String Functions)
- **CONCAT()**: يجمع سلاسل نصية.
  ```sql
  SELECT CONCAT(first_name, ' ', last_name) AS full_name FROM employees;
  ```
- **UPPER()**: يحول النص إلى أحرف كبيرة.
  ```sql
  SELECT UPPER(name) FROM products;
  ```
- **LOWER()**: يحول النص إلى أحرف صغيرة.
  ```sql
  SELECT LOWER(name) FROM products;
  ```
- **SUBSTRING()**: يستخرج جزء من النص.
  ```sql
  SELECT SUBSTRING(name, 1, 5) FROM products;
  ```

### دوال تاريخ ووقت (Date Functions)
- **NOW()**: يعطي التاريخ والوقت الحالي.
  ```sql
  SELECT NOW();
  ```
- **DATE()**: يستخرج التاريخ من تاريخ ووقت.
  ```sql
  SELECT DATE(order_date) FROM orders;
  ```
- **YEAR()**: يستخرج السنة.
  ```sql
  SELECT YEAR(birth_date) FROM employees;
  ```

## كيفية العمل على ملفات متعددة في الدروس
عند العمل على دروس SQL، قد تحتاج إلى تقسيم المحتوى إلى ملفات متعددة لتنظيم أفضل. إليك كيفية القيام بذلك:

1. **إنشاء ملفات منفصلة لكل درس**: يمكنك إنشاء ملف SQL منفصل لكل موضوع، مثل `lesson1_basics.sql`، `lesson2_functions.sql`، إلخ.

2. **استخدام ملفات بيانات**: إذا كنت تستخدم قواعد بيانات مثل SQLite، يمكنك استيراد بيانات من ملفات CSV متعددة.
   ```sql
   .import file1.csv table1
   .import file2.csv table2
   ```

3. **تشغيل ملفات متعددة**: في أدوات مثل SQLite، يمكنك تشغيل ملفات SQL متعددة باستخدام الأمر `.read`.
   ```sql
   .read lesson1.sql
   .read lesson2.sql
   ```

4. **تنظيم المشروع**: استخدم مجلدات لتنظيم الدروس، مثل:
   - `/lessons/`: ملفات الدروس
   - `/data/`: ملفات البيانات
   - `/scripts/`: سكريبتات إضافية

5. **ربط الجداول عبر ملفات**: إذا كانت البيانات في ملفات منفصلة، يمكنك ربطها باستخدام JOIN في الاستعلامات.
   ```sql
   SELECT * FROM table1 JOIN table2 ON table1.id = table2.id;
   ```

بهذه الطريقة، يمكنك بناء دروس SQL شاملة ومنظمة عبر ملفات متعددة.