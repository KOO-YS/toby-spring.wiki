> 실습과 함께 사용된 쿼리를 한 곳에 정리해보았습니다.

<br>
<br>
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
## 5.1 Users 필드{level, login, recommend} 추가
- 사용자 레벨 관리를 위한 컬럼 추가
```mysql
ALTER TABLE users
  ADD COLUMN level tinyint NOT NULL DEFAULT 1,
  ADD COLUMN login int NOT NULL DEFAULT 0,
  ADD COLUMN recommend int NOT NULL DEFAULT 0;
```
<br>

---
## 5.4 Users 필드{email} 추가
- 레벨 업그레이드 시 사용자에게 안내 메일 발송하기 위한 컬럼 추가
```mysql
ALTER TABLE users
  ADD COLUMN email varchar(50);
```


<br>

---
