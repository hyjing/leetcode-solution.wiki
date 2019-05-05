### Reset auto increment column:
1. ALTER TABLE table_name AUTO_INCREMENT = 1;
2. TRUNCATE TABLE table_name; // reset all auto increment values
3. DROP TABLE table_name; CREATE TABLE table_name { ... }; // drop table? 我又不傻。。。