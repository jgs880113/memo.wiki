CREATE TABLE orders (
    id INT PRIMARY KEY,
    user_id INT,
    product_id INT
) WITH "template=partitioned, backups=1";