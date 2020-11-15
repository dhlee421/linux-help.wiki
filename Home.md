Welcome to the linux-help wiki!

Hi

https://www.w3resource.com/mysql/mysql-full-text-search-functions.php
http://www.hackingwithphp.com/9/3/18/advanced-text-searching-using-full-text-indexes

MySQL - Full Text Search


```
[mysqld]
ft_min_word_len = 2
innodb_ft_min_token_size = 2
```

check ...
show variables like 'ft_min%'

ALTER TABLE `기존테이블명`
ADD FULLTEXT INDEX `인덱스명` (`컬럼명`) VISIBLE;

-- EX1
ALTER TABLE `bbs`
ADD FULLTEXT INDEX `subject` (`subject`) VISIBLE;

-- EX2
ALTER TABLE `기존 테이블명`
ADD FULLTEXT INDEX `subject_tag` (`subject, tag`) VISIBLE;


SELECT * FROM table_name WHERE MATCH ( col1, col2) AGAINST (`Search terms` IN NATURAL LANGUAGE MODE);

mysql> CREATE TABLE tutorial (
id INT UNSIGNED AUTO_INCREMENT NOT NULL PRIMARY KEY, 
title VARCHAR(200), 
description TEXT, 
FULLTEXT(title,description)
) ENGINE=InnoDB;