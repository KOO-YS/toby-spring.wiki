<br>



# 템플릿

<br>



#### Goals

- 템플릿이란 `변경이 거의 일어나지 않고 일정한 패턴으로 유지되는 특성을 가진 부분`과 `자유롭게 변경되는 특성을 가진 부분`을 분리시키는 방법이다
- 애플리케이션에서 오브젝트가 생성되고 다른 오브젝트와 관계를 맺고, 사용되고, 소멸하기까지의 과정

<br>



### 🌱 Branch `chapter03`  folder 사용

<br>



## 3.1 다시 보는 초난감 DAO

<br>

---

🌱 Branch [`chapter03/setting`](https://github.com/KOO-YS/toby-spring/tree/chapter03/setting)에 실습을 위한 기본 세팅 

---

<br>

```java
public void deleteAll() throws SQLException, ClassNotFoundException {
 
    Connection c = connectionMaker.makeNewConnection();
    PreparedStatement ps = c.prepareStatement("DELETE FROM users");

    ps.executeUpdate();

    // 사용한 리소스를 반드시 반환해야한다
    ps.close();
    c.close();
}
```

상단 코드에는 **예외 상황**에 대한 처리가 없다

PreparedStatement를 처리하는 중에 예외가 발생한다면 메소드를 끝내지 못하고 빠져나가기 때문에, close() 메소드가 실행되지 않아 <u>리소스가 정상적으로 반환되지 않을 수 있다.</u>

> 리소스 반환과 close()
>
> Connection이나 PreparedStatement에는 **close()** 메소드가 있다.
>
> **close()**는 종료의 의미로도 볼 수 있지만, **리소스 반환**의 의미가 더 적합하다
>
> Connection이나 PreparedStatement는 보통 **풀(pool) 방식**으로 운영이 되고, 미리 정해진 풀 안에 **제한된 수의 리소스**를 만들어 두고 필요할 때 `할당`, `반환`하면 풀로 다시 넣는 방식으로 운영된다.
>
> 사용한 리소스를 빠르게 반환하지 않으면 <u>**리소스 고갈**</u>로 문제가 발생하게 된다 



##### try/cath로 예외처리하기 

```java
public void deleteAll() throws SQLException, ClassNotFoundException {
    Connection c = null;
    PreparedStatement ps = null;
    try {
        c = connectionMaker.makeNewConnection();
        ps = c.prepareStatement("DELETE FROM users");

        ps.executeUpdate();

    } catch (SQLException e){
        throw e;

    } finally {
        if(ps != null){
            try {
                ps.close();
            } catch (SQLException e){
                throw e;
            }
        }
        if(c != null){
            try {
                c.close();
            } catch (SQLException e){
                throw e;
            }
        }
    }
}
```

코드의 중복요소가 많으며, 실수가 일어나기 쉬운 코드

<br>



## 3.2 변하는 것과 변하지 않는 것

<br>

---

🌱 Branch [`chapter03/refactor3.2`](https://github.com/KOO-YS/toby-spring/tree/chapter03/refactor3.2)에 실습 적용

---

<br>

매 코드에 반복되는 복잡한 try/catch/finally 코드를 쓰기엔 무리가 있다

-> **변하지 않고 중복되는 코드**와 **자꾸 확장되고 변하는 코드**를 분리해주는 작업이 필요

<br>

##### `deleteAll()` 변하지 않는 부분 예시

```java
public void deleteAll() throws SQLException, ClassNotFoundException {
        Connection c = null;
        PreparedStatement ps = null;
        try {
            // 코드 변하는 부분
            // 변하는 코드 전, 후가 변하지 않는다
            
        } catch (SQLException e){
            throw e;

        } finally {
            if(ps != null){
                try {
                    ps.close();
                } catch (SQLException e){
                    throw e;
                }
            }
            if(c != null){
                try {
                    c.close();
                } catch (SQLException e){
                    throw e;
                }
            }
        }
    }
```



##### `deleteAll()` 변하는 부분 예시

```java
c = connectionMaker.makeNewConnection();
ps = c.prepareStatement("DELETE FROM users");

ps.executeUpdate();
```



#### 분리 작업

1. ##### 메소드 추출

   - 자주 바뀌는 부분을 메소드로 독립시켜봤지만, 이 메소드가 재사용되지않고 DAO 로직마다 매번 새롭게 메소드를 작성해 확장해야하는 단점

2. ##### 템플릿 메소드 패턴 적용

   - 상속을 통해 기능을 확장. 변하지 않는 부분을 슈퍼 클래스에 두고, 변하는 부분은 추상 메서드로 정의
   - DAO 로직마다 매번 새로운 클래스를 생성해 확장구조가 클래스 설계 시점에 고정되어버린다 -> *설계 시점이 아닌 컴파일 시점에서 변경이 가능해야 한다*

3. ##### 전략 패턴 적용



### 전략 패턴

- 개방 폐쇄 원칙을 잘 지키는 구조
- 템플릿 메소드 패턴보다 유연하고 확장성이 뛰어남
- 오브젝트를 아예 둘로 분리하고 클래스 레벨에서는 인터페이스를 통해서만 의존하도록 만듦



**맥락 context** : 변하지 않는 부분

**전략 strategy** : 변하는 부분. 인터페이스로 접근하며 필요에 따라 달라지는 부분  



##### DI 적용을 위한 클라이언트/컨텍스트 분리

> 클라이언트가,
>
> 맥락 Context에 어떤 전략 Strategy를 사용할 것인지,
>
> 결정하는 것이 일반적이다



```java
public void deleteAll() throws SQLException, ClassNotFoundException {
    StatementStrategy st = new DeleteAllStatement();        // 전략 오브젝트 생성
    jdbcContextWithStatementStrategy(st);                   // 컨텍스트는 전략 오브젝트 제공받음
    }
```

*StatementStrategy 타입의 전략 오브젝트를 제공받고 JDBC 예외 처리 구조로 만들어진 컨텍스트 안에서 작업을 수행한다*

<br>



## 3.3 JDBC 전략 패턴의 최적화

<br>

---

🌱 Branch [`chapter03/refactor3.3`](https://github.com/KOO-YS/toby-spring/tree/chapter03/refactor3.3)에 실습 적용

---

<br>

##### 현재 코드의 문제점

- DAO 메소드마다 새로운 StatementStrategy  구현 클래스를 만들어야한다	

- 전달할 부가정보가 있을 경우, 이를 위해 오브젝트를 전달받는 생성자와 이를 저장해둘 인스턴스 변수를 추가로 만들어야한다

  ```java
  public void add(User user) throws ClassNotFoundException, SQLException {
      StatementStrategy st = new AddStatement(user);           // 전략 오브젝트에 추가적인 User 정보 전달 !
      jdbcContextWithStatementStrategy(st);
  }
  ```

  

##### 해결방안 1

클래스 파일이 많아지는 문제를 해결할 방법 -> UserDao 클래스 안에 **내부 클래스**로 정의 

클래스가 내부 클래스이기 때문에 자신이 선언된 곳의 정보에 접근할 수 있다 

​	-> 생성자를 통해 전달해줄 필요가 없다

​	-> 단, 외부의 변수를 사용할 때는 반드시 `final`로 선언해줘야한다.



> ##### 중첩 클래스
>
> - 다른 클래스 내부에 정의되는 클래스
> - 종류
>   - 스태틱 클래스 : 독립적으로 오브젝트로 만들어 질 수 있음
>   - 내부 클래스 : 자신이 정의된 클래스의 오브젝트 안에서만 만들어질 수 있는 내부 클래스
> - 내부 클래스의 종류 (범위 기준)
>   - 멤버 내부 크래스 : 멤버 필드처럼 오브젝트 레벨에서 정의
>   - 로컬 클래스 : 메소드 레벨에서 정의
>   - 익명 내부 클래스 : 이름 갖지 않는 클래스. 선언된 위치에 따라 범위가 달라진다
>
> <br>
>
> #####  익명 내부 클래스
>
> - 이름을 갖지 않는 클래스
> - 클래스 선언과 오브젝트 생성이 결합된 상태
> - 상속할 클래스나 구현할 인터페이스를 생성자 대신 사용해 바로 선언
> - 클래스를 재사용할 필요가 없고 구현한 인터페이스 타입으로만 사용할 경우 유용



##### 해결방안 2

익명 내부 클래스로 전환

```java
public void deleteAll() throws SQLException, ClassNotFoundException {
//        StatementStrategy st = new DeleteAllStatement();        // 전략 오브젝트 생성
    // 익명 클래스를 이용한 바로 구현
    StatementStrategy st = new StatementStrategy() {
        @Override
        public PreparedStatement makePreparedStatement(Connection c) throws SQLException 		{
            PreparedStatement ps = c.prepareStatement("DELETE FROM users");
            return ps;
        }
    };
    jdbcContextWithStatementStrategy(st);               // 컨텍스트는 전략 오브젝트 제공받음
}
```

<br>



## 3.4 컨텍스트와 DI

<br>

---

🌱 Branch [`chapter03/refactor3.4`](https://github.com/KOO-YS/toby-spring/tree/chapter03/refactor3.4)에 실습 적용

---

<br>

##### 이전의 코드의 문제점

JDBC의 일반적인 흐름을 담고 있는 `jdbcContextWithStatementStrategy()` 메소드는 `UserDao` 뿐만 아니라 다른 DAO들도 활용할 수 있는 코드이기 때문에 분리가 필요

<br>



JdbcContext 클래스를 생성해 UserDao와 의존관계 생성

BUT,  인터페이스를 거치지 않고 코드에서 바로 JdbcContext 클래스 사용 

-> 확장 구조가 **런타임 시점**이 아닌 **클래스 설계 시점**!

> 인터페이스를 사용하지 않아 온전한 DI라고 볼 수 없다
>
> 그러나 스프링의 DI는 넓게 보자면 객체의 생성과 관계 설정에 대한 제어 권한을 오브젝트에서 제거하고 외부로 위임했다는 IoC 개념을 포괄하기 때문에 JdbcContext는 DI의 기본을 따르고 있다고 볼 수 있다

<br>

##### 인터페이스를 사용하지는 않지만, JdbcContext를 UserDao와 DI 구조로 만들어야 하는 이유!

1. JdbcContext가 스프링 컨테이너의 싱글톤 레지스트리에서 관리되는 싱글톤 빈이기 때문
2. JdbcContext가 DI를 통해 다른 빈에 의존하고 있기 때문

<br>



## 3.5 템플릿과 콜백

<br>

---

🌱 Branch [`chapter03/refactor3.5`](https://github.com/KOO-YS/toby-spring/tree/chapter03/refactor3.5)에 실습 적용

---

<br>



#### 템플릿/콜백 패턴

바뀌지 않는 일정한 패턴을 갖는 작업 흐름이 존재하고 그 중 일부분만 자주 바꿔서 사용해야 하는 경우에 적합한 구조. 전략 패턴의 기본 구조에 익명 내부 클래스를 활용한 방식

**템플릿** 

- 전략 패턴의 컨텍스트
- 고정된 틀 안에 바꿀 수 있는 부분을 넣어서 사용하는 경우

**콜백** 

- 익명 내부 클래스로 만들어지는 오브젝트  
- 다른 오브젝트의 메소드에 전달되는 오브젝트
- 값을 참조하기 위한 것이 아닌 특정 로직을 담은 메소드를 실행시키기 위함



##### 	템플릿/콜백의 작업 흐름

1. 클라이언트가 템플릿 안에서 실행될 로직을 담은 콜백 오브젝트 생성
2. 클라이언트가 템플릿의 메소드를 호출할 때 콜백 오브젝트를 파라미터로 전달
3. 템플릿은 콜백 오브젝트의 메소드를 호출
4. 콜백이 클라이언트 메소드 내 정보와 템플릿이 제공한 참조 정보를 이용해 작업 수행 후 반환
5. 템플릿은 콜백이 반환한 정보를 사용해 작업을 마저 수행
6. 경우에 따라 최종 결과를 클라이언트에게 다시 반환



##### 템플릿/콜백의 특징

- <del>일반적인 DI의 템플릿에 인스턴스 변수를 만들어두고 사용할 의존 오브젝트를 수정자 메소드로 받아서 사용하는 것이 아닌</del> 매번 메소드 단위로 사용할 오브젝트를 새롭게 전달받음
- 콜백 오브젝트가 내부 클래스로서 자신을 생성한 클라이언트 메소드 내의 정보를 직접 참조



> ##### 템플릿/콜백 방식은 전략 패턴과 DI의 장점을 익명 내부 클래스 사용 전략과 결합한 독특한 활용법

<br>



## 3.6 스프링의 JdbcTemplate

<br>

---

🌱 Branch [`chapter03/refactor3.6`](https://github.com/KOO-YS/toby-spring/tree/chapter03/refactor3.6)에 실습 적용

---

<br>

스프링에서 제공하는 템플릿/콜백 기술

- 스프링에서 제공하는 JDBC 코드용 기본 템플릿 : `JdbcTemplate` 실습



##### Update()

`PreparedStatementCreator` 타입의 콜백을 받아서 사용하는 JdbcTemplate 템플릿 메소드

```java
public void deleteAll(){
    // Spring에서 지원해주는 Jdbc Template 사용
    this.jdbcTemplate.update("DELETE FROM users");
}

// 쿼리에 바인딩하는 방법
public void add(User user){
    // Spring에서 지원해주는 Jdbc Template 사용
    this.jdbcTemplate.update("INSERT INTO users(id, name, password) VALUES(?,?,?)",
                             							user.getId(), user.getName(), user.getPassword());
}
```



##### QueryForInt()

`PreparedStatementCreator` 타입과 `ResultSetExtractor` 타입 2개의 콜백을 파라미터로 받는 메소드

But, 더이상 사용되지 않으므로 **queryForObject(String sql, Class<T> requiredType)** 방식으로 대체

```java
// 1 -> 일반 query 메소드를 사용했을 때
public int getCount(){
    return this.jdbcTemplate.query(new PreparedStatementCreator() {
        @Override
        public PreparedStatement createPreparedStatement(Connection con) throws SQLException {
            return con.prepareStatement("SELECT COUNT(*) FROM users");
        }
    }, new ResultSetExtractor<Integer>() {
        @Override
        public Integer extractData(ResultSet rs) throws SQLException, DataAccessException {
            rs.next();
            return rs.getInt(1);
        }
    });
}

// 2
public int getCount(){
    return this.jdbcTemplate.queryForObject("SELECT COUNT(*) FROM users", Integer.TYPE);
}
```



##### QueryForObject()

`ResultSet`의 로우 <u>**하나**</u>를 호출하여 매핑할 수 있는 `RowMapper`를 사용한다

```java
public User get(String id){
    return this.jdbcTemplate.queryForObject("SELECT * FROM users WHERE id = ?",
                                            new Object[]{id},
                                            new RowMapper<User>() {
                                                @Override
                                                public User mapRow(ResultSet rs, int rowNum) throws SQLException {
                                                    User user = new User();
                                                    user.setId(rs.getString("id"));
                                                    user.setName(rs.getString("name"));
                                                    user.setPassword(rs.getString("password"));
                                                    return user;
                                                }
                                            }
                                           );
    }
```



#####   query()

`ResultSet`의 로우 <u>**전체**</u>를 호출하여 매핑할 수 있는 `RowMapper`를 사용한다

```java
public List<User> getAll() {
    return this.jdbcTemplate.query("SELECT * FROM users ORDER BY id",
                                   new RowMapper<User>() {
                                       @Override
                                       public User mapRow(ResultSet rs, int rowNum) throws SQLException {
                                           User user = new User();
                                           user.setId(rs.getString("id"));
                                           user.setName(rs.getString("name"));
                                           user.setPassword(rs.getString("password"));
                                           return user;
                                       }
                                   });
}
```

