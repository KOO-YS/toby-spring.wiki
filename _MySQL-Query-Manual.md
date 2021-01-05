<br>
<br>
<br>

# MySQL Query Manual
> 실습과 함께 사용된 쿼리를 한 곳에 정리해보았습니다.
<br>

## 1.1 최초 DB & User 테이블 생성
- 실습을 위한 DB 생성 MySQL 사용
```mysql
CREATE database toby DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
```
- users 테이블 생성
```mysql
create table users (
	id varchar(10) primary key,
	name varchar(20) not null,
	password varchar(10) not null
);
```
- 확인 `full version`
```mysql
CREATE database toby DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;

mysql> use toby
Database changed
mysql> create table users (
-> id varchar(10) primary key,
-> name varchar(20) not null,
-> password varchar(10) not null
-> );
Query OK, 0 rows affected (0.04 sec)

mysql> show tables;
+----------------+
| Tables_in_toby |
+----------------+
| users          |
+----------------+
1 row in set (0.01 sec)

mysql>
```
<br>

---
## 5.1 User 필드 추가
```mysql
ALTER TABLE users
  ADD COLUMN level tinyint NOT NULL DEFAULT 0,
  ADD COLUMN login int NOT NULL DEFAULT 0,
  ADD COLUMN recommand int NOT NULL DEFAULT 0;
```
---