<br>



# 서비스 추상화

<br>



#### Goals

- 스프링이 어떻게 성격이 비슷한 여러 종류의 기술을 추상화하고 이를 일관된 방법으로 사용할 수 있도록 지원하는지 살펴보기

<br>



### 🌱 Branch `chapter05` folder 사용

<br>



## 5.1 사용자 레벨 관리 기능 추가

<br>

---

🌱 Branch [`chapter05/refactor5.1`](https://github.com/KOO-YS/toby-spring/tree/chapter05/refactor5.1)에 실습 적용 

---

<br>



- **의도** : 정기적으로 사용자의 활동 내역을 참고해서 레벨을 조정해주는 기능 추가

- **코드 반영** : User 클래스 -> **사용자 레벨 필드 [level : BASIC, SILVER, GOLD]**를 추가

  > DB에 varchar 타입으로 선언하고 문자형으로 BASIC, SILVER, GOLD를 넣을 수도 있지만, 
  >
  > ##### 일정한 <u>종류</u>의 정보는 `Enum`을 이용하는게 안전하다
  >
  > ▶ 이넘 클래스 추가 완료
  >
  > ```java
  > public enum Level {
  >     BASIC(1), SILVER(2), GOLD(3);
  > 
  >     private final int value;
  > 
  >     Level(int value) {
  >         this.value = value; 	
  >         // DB에 저장할 int 타입의 값을 가지고 있지만 겉으로는 Level 타입 오브젝트
  >     }
  > 
  >     // ...
  > }
  > ```
  >
  > ▶ DB 필드 추가 완료 : [users 테이블의 필드 추가](https://github.com/KOO-YS/toby-spring/wiki/_MySQL-Query-Manual#51-user-%ED%95%84%EB%93%9C-%EC%B6%94%EA%B0%80)



##### *데이터 액세스 로직과 비즈니스 로직 코드를 분리하여 서로가 바뀌어도 영향받지 않도록 한다*

▶ `UserService` 클래스 생성



<br>



## 5.2 트랜잭션 서비스 추상화

<br>

---

🌱 Branch [`chapter05/refactor5.2`](https://github.com/KOO-YS/toby-spring/tree/chapter05/refactor5.2)에 실습 적용 

---

<br>

> ##### 사용자 레벨 업그레이드를 시도하다가 중간에 예외가 발생했을 경우 그전에 업그레이드 했던 사용자도 다시 원래 상태로 돌아갔는지 확인하기 
>
> -> *뒤에 처리에 예외가 발생했음에도 불구하고 앞의 업그레이드는 돌아가지 않는다*

```java
java.lang.AssertionError: 
Expected: is <BASIC>
     but: was <SILVER>
```

<br>



### 트랜잭션

- 더 이상 나눌 수 없는 단위 작업

- **원자성** : 작업을 쪼개서 작은 단위로 만들 수 없는 트랜잭션의 핵심 속성
- *중간에 예외가 발생해서 작업을 완료할 수 없다면 아예 작업이 시작되지 않은 것 처럼 초기 상태로 돌려놔야한다*  

---

`트랜잭션 롤백` : 두 가지 작업이 하나의 트랜잭션이 될 때, 두 번째 SQL이 수행 시 문제가 발생할 경우, 앞에서 처리한 SQL 작업도 취소시켜야 한다

`트랜잭션 커밋` : 여러 개의 SQL을 하나의 트랜잭션으로 처리하는 경우에 모든 SQL 수행 작업이 다 성공적으로 마무리됐다고 DB에 알려준 후 작업을 확정지음

<br>



---

<br>



#### 트랜잭션이 끝나는 두 가지 방법

- Rollback : 모든 작업을 무효화하는 롤백
- Commit : 모든 작업을 다 확정하는 커밋

<br>



#### JDBC의 트랜잭션

하나의 Connection을 가져와 사용하다가 닫는 사이에서 일어남

트랜잭션의 시작과 종료는 `Connection` 오브젝트를 통해 이루어진다

```java
Connection c = dataSource.getConnection();

c.setAutoCommit(false);		// 트랜잭션 시작

// ...
// ...

c.commit();
// or
c.rollback();
```

> ▶ `setAutoCommit(false)`로 트랜잭션의 시작을 선언하고 `commit()` 또는 `rollback()`으로 트랜잭션을 종료하는 작업을 **트랜잭션의 경계설정(transaction demarcation)**이라고 한다
>
> <br>
>
> 
>
> ▶ `로컬 트랜잭션` : 하나의 DB 커넥션 안에서 만들어지는 트랜잭션

##### 트랜잭션을 사용하는 전형적인 JDBC 코드의 구조

```java
(1) DB Connection 생성
(2) 트랜잭션 시작
try{
    (3) DAO 메소드 호출
    (4) 트랜잭션 커밋
} catch(Exception e){
    (5) 트랜잭션 롤백
}finally {
    (6) DB Connection 종료
}
```

<br>

---

<br>

##### UserService 트랜잭션 경계 설정의 문제점

- UserService 메소드들에 Connection 파라미터가 추가된다? -> DAO를 필요로 할때 그 사이 모든 메소드에 걸쳐서 Connection 오브젝트가 계속 전달돼야 한다
- Connection 파라미터가 UserDao 인터페이스 메소드에 추가되면 UserDao는 더이상 데이터 액세스 기술에 독립적일 수가 없다는 점

<br>

##### 스프링의 트랜잭션 동기화 방식(transaction synchronization)

- UserService에서 트랜잭션을 시작하기 위해 만든 **Connection 오브젝트를 특별한 저장소에 보관**해두고, 이후에 호출되는 DAO 메소드에서는 저장된 Connection을 가져다가 사용하게 하는 것

- *트랜잭션 동기화 저장소는 작업 스레드마다 독립적으로 Connection 오브젝트를 저장하고 관리하기 때문에 다중 사용자를 처리하는 서버의 멀티스레드 환경에서도 충돌이 날 염려가 없다*
- 스프링은 JdbcTemplate과 더불어 트랜잭션 동기화 기능을 지원하는 간단한 **유틸리티 메소드**를 제공 -> `DataSourceUtils`
- `TransactionSynchronizationManager` : 스프링이 제공하는 트랜잭션 동기화 관리 클래스. 이 클래스를 이용해 먼저 트랜잭션 동기화 작업을 초기화하도록 요청

<br>



##### 글로벌 트랜잭션(global transaction)

- 하나의 트랜잭션 안에서 여러 개의 DB에 데이터를 넣는 작업을 해야할 필요 발생했을 때 사용
- 별도의 트랜잭션 관리자를 통해 트랜잭션을 관리
- 자바는 JDBC 외에 **글로벌 트랜잭션**을 지원하는 **트랜잭션 매니저를 지원하기** 위한 API인 `JTA(Java Transaction API)`를 제공

 