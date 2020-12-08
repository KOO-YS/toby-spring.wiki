# Chapter 1



#### Goals

- 스프링이 관심을 두는 대상인 오브젝트의 설계, 구현, 동작원리
- 애플리케이션에서 오브젝트가 생성되고 다른 오브젝트와 관계를 맺고, 사용되고, 소멸하기까지의 과정



### 🌱 Branch `chapter01`  folder 사용



## 1.1 초난감 DAO

#### DAO

> **Data Access Object** 
>
> DB를 사용해 데이터를 조회하거나 조작하는 기능을 전담하도록 만든 오브젝트



---

🌱 Branch [`chapter01/setting`](https://github.com/KOO-YS/toby-spring/tree/chapter01/setting)에 실습을 위한 기본 세팅 

---



- 실습을 위한 DB 생성 <small> *MySQL 사용*</small> 

```
CREATE database toby DEFAULT CHARACTER SET utf8 COLLATE utf8_general_ci;
```

- users 테이블 생성

```
create table users (
	id varchar(10) primary key,
	name varchar(20) not null,
	password varchar(10) not null
);
```



> Full Version

```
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





#### 자바빈(javabean)

> 기존에는 비주얼 툴에서 조작 가능한 컴포넌트를 뜻했지만, 이제는 두 가지 관례를 따라 만들어진 오브젝트를 지칭한다.
>
> - 디폴트 생성자 : <u>파라미터가 없는 디폴트 생성자</u>를 가지고 있어야한다. 툴이나 프레임워크에서는 리플렉션을 이용해 오브젝트를 생성하기 때문
> - 프로퍼티 : 자바빈이 노출하는 이름을 가진 속성을 뜻함. getter/setter를 통해 수정 or 조회 가능



###### JDBC 연결 작업

> 1. DB 연결을 위한 **Connection** 준비
> 2. SQL 담을 **Statement** 준비
> 3. **Statement** 실행
> 4. 조회의 경우 쿼리 실행 결과를 **ResultSet**으로 반환
> 5. 사용한 리소스들을 **close**
> 6. 예외 처리





## 1.2 DAO의 분리



---

🌱 Branch [`chapter01/1.2.1`](https://github.com/KOO-YS/toby-spring/tree/chapter01/refactor1.2.1)에 실습 적용

---

변경이 일어날 때 필요한 작업을 최소화하고, 그 변경이 다른 곳에 문제를 일으키지 않도록 해야한다.

`분리와 확장`을 고려한 설계가 필요



**문제**

- DB 접속 암호가 변경하기 위해 수 백개의 DAO 클래스를 수정해야한다면?
- 트랜젝션 기술이 달라져서 비즈니스 로직이 담긴 코드의 구조가 모두 변경되야 한다면?



#### `분리` 

- 관심이 같은 것끼리는 하나의 또는 비슷한 객체 안으로, 관심이 다른것은 서로가 영향을 주지 않도록 분리



1. 중복 코드 추출

   ```java
   /**
   * 중복 코드의 메소드 추출
   * -> 리팩토링의 메소드 추출 기법(extract method)
   */
   public Connection getConnection() throws ClassNotFoundException, SQLException {
        // 1. DB와 연결을 위한 Connection을 가져옴
        Class.forName("com.mysql.cj.jdbc.Driver");
        Connection c = DriverManager.getConnection("jdbc:mysql://localhost/toby?characterEncoding=UTF-8&serverTimezone=UTC",
                                                   "root", "root");
   	return c;
   }
   ```

   - 

2. 변경사항에 대한 검증 : 리팩토링과 테스트

   - **리팩토링** : 기존의 코드를 외부의 동작방식에는 변화 없이 내부 구조를 변경해서 재구성하는 작업 또는 기술. 코드 이해도 증가 & 변화 효율적 대응

   - **메소드 추출 기법** : 공통의 기능을 담당하는 메소드로 중복된 코드를 뽑아내는것

3. 상속을 통한 확장 

   - `조건` : 상황에 따라 다른 DB 종류를 사용해야한다

   - 기존의 UserDao 코드 추상 메소드로 만들어 분리

   - **템플릿 메소드 패턴** : 기능의 일부만 추상화하여 <u>서브 클래스에서 필요에 맞게 구현</u>해서 사용하는 방법. 각 메소드마다 구현하는 법은 제각각

     - ##### 상속받아 구현하는 Sub Class 입장

   - **팩토리 메소드 패턴** : 인터페이스 타입에서 서브 클래스가 <u>구현할 오브젝트를 미리 타입과 생성방법을 미리 정의</u>해둔 메소드

     - ##### Super 클래스의 코드에서 오브젝트 생성방법을 독립시키는 방법



#### ⛳ 관심사항이 다른 코드를 분리해내고, 서로 독립적으로 변경 또는 확장 가능하게 구현

### But, 상속으로 인한 문제점 발생

	1. 다중 상속을 받아야 할 경우
 	2. 슈퍼 클래스 내부의 변경이 있을 경우 서브 클래스에 미치는 영향력





## 1.3 DAO의 확장



---

🌱 Branch [`chapter01/refactor1.3`](https://github.com/KOO-YS/toby-spring/tree/chapter01/refactor1.3) 에 실습 적용

---



##### 클래스의 분리

- 데이터 로직 처리와 DB 커넥션 부분을 별도의 클래스로 관리
- 완전히 독립적인 클래스로 분리해 추상화를 없앰
- <u>*SimpleConnectionMaker로 분리하면서 N,D 사의 UserDao 사용이 불가능해짐 -> 상속 제거*</u>
- 



