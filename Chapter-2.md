<br>



# 테스트

<br>



#### Goals

- 만들어진 코드를 확신할 수 있게 해주고, 변화에 유연하게 대처할 수 있는 자신감을 주는 테스트
- 예상하고 의도했던 대로 코드가 정확히 동작하는지를 확인해서 만든 코드를 확신할 수 있게 해주는 작업

<br>

​	

### 🌱 Branch [`chapter02/refactor`]() 사용

<br>

## 2.1 UserDaoTest 다시 보기

<br>

#### 기존에 진행한 UserDaoTest 테스트 특징

- **main() 메소드** 이용
- **테스트할 대상**인 UserDao 오브젝트를 가져와 **메소드 호출**
- 사용할 입력 값을 직접 코드에 입력
- 결과를 콘솔에 출력 후 성공 확인



##### 작은 단위의 테스트

- 테스트하고자 하는 대상을 명확히 한 뒤, 그 대상에만 집중해서 테스트
- `관심사의 분리` 적용
- **단위 테스트(Unit Test)** : 작은 단위의 코드에 대해 테스트를 수행하는 것



##### 자동수행 데스트 코드

- UserDaoTest : main()  메소드 안에 테스트할 데이터와 작업이 코드로 자동 실행된다
- 애플리케이션을 구성하는 클래스(ex. userDao) 안에 테스트 코드를 포함하는 것보다 별도로 클래스를 분리하는 것(ex.userDaoTest)이 낫다 



#### UserDaoTest의 문제점

1. 수동 확인 작업의 번거로움
   - 자동으로 진행되는 코드더라도 사람의 눈의로 확인하는 과정 필요
2. 실행 작업의 번거로움
   - main() 메소드를 이용하는 방법보다 좀 더 편리하고 체계적인 테스트를 실행하고 결과 확인하는 방법 필요



## 2.2 UserDaoTest 개선

<br>

`수동 확인 작업의 번거로움` -> **테스트 검증의 자동화**

- 테스트의 결과는 성공 or 실패
  - 실패의 경우
    1. **테스트 에러** : 테스트 진행 도중 **에러** 발생
    2. **테스트 실패** : 테스트 작업 결과가 기대한 것과 다른 경우

---

#### JUnit 테스트로 전환

- main() 메소드 사용의 의미 : 제어권을 개발자가 직접 갖는다는 의미이기 때문에, **제어의 역전 IoC** 원리에 적합하지 않다

  

##### 테스트 메소드 전환

1. public 메소드 선언

2. @Test 어노테이션

   ```java
   @Test       // JUnit 테스트용 메소드는 반드시 public 선언
   public void addAndGet() throws SQLException, ClassNotFoundException {
       ...
   }
   ```

##### 검증코드 전환

- assertThat() 코드 분석

  ```java
  //								actual = 비교값, Matcher의 조건으로 일치하는지 확인 
  public static <T> void assertThat(T actual, Matcher<? super T> matcher) {
      assertThat("", actual, matcher);
  }
  ```

- assertThat() 적용

  ```java
  // 값이 일치하는지 테스트
  assertThat(user2.getName(), is(user.getName()));        // is() : Matcher의 일종. equals()로 비교해주는 기능
  assertThat(user2.getPassword(), is(user.getPassword()));
  ```

<br>

##### JUnit 테스트 실행

```java
public static void main(String[] args) {
	JUnitCore.main("com.training.spring.dao.UserDaoTest");
}
```



#### 테스트 결과의 일관성

*UserDaoTest로 테스트하면 이전 테스트와 중복된 데이터가 들어갈 때 에러가 발생했다*

-> <u>**테스트의 외부 상태에 따라 성공,실패 여부가 달라지면 안 된다**</u>



##### 특정 예외조건 테스트

```java
// 예외상황에 대비한 테스트 & 테스트 도중 발생할 것으로 예상되는 예외 클래스 지정
@Test(expected = EmptyResultDataAccessException.class)      
public void getUserFailure() throws SQLException, ClassNotFoundException {
    AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext(DaoFactory.class);
    UserDao dao = context.getBean("userDao", UserDao.class);

    dao.deleteAll();
    assertThat(dao.getCount(), is(0));

    dao.get("unknown");

}
```

`expexted`에 테스트 도중 발생이 예상된 예외 클래스 지정 -> 해당 예외가 발생하는 경우 `OK`

> 해당 테스트에는 만들고 싶은 기능에 대한 **조건**과 **행위**, **결과**에 대한 내용이 잘 표현되어있다
>
> ##### -> TDD (Test Driven Development) 테스트 주도 개발



#### TDD (Test Driven Development) 테스트 주도 개발

- 만들고자 하는 기능의 내용을 담고 있으면서 만들어진 코드를 검증까지 가능
- **테스트 코드를 먼저 만들어** 테스트를 성공하게 해주는 코드를 작성하는 방식의 개발 방법
- TDD를 하면 자연스럽게 단위 테스트를 만들 수 있다

<br>

---

#### 테스트 코드 개선

##### 	1. @Before

​		JUnit이 제공하는 어노테이션. 중복 코드 메소드 추출

​		@Test 메소드가 **실행되기 전** 먼저 실행해야하는 메소드 정의

##### 	2. @After

​		@Test 메소드가 **실행된 다음** 실행해야하는 메소드 정의

##### 	\* JUnit은 각 테스트를 실행할 때마다 새로운 오브젝트를 만들어 서로에게 영향을 주지 않는다



##### 픽스처 fixture

- 테스트를 수행하는 데 필요한 정보나 오브젝트
- ex. UserDaoTest의 dao



애플리케이션 컨텍스트처럼 생성에 많은 시간과 자원이 소모되는 경우에는 **테스트 전체가 공유하는 오브젝트**를 만들기도 한다. 

이때도 테스트는 **일관성 있는 실행 결과**를 보장해야하며, 테스트의 **실행순서가 결과에 영향을 미치지 않아야 한다**

###### <del>@BeforeClass 스태틱 메소드</del>

- JUnit이 지원하는 스태틱 메소드
- 테스트 클래스 전체에 걸쳐 딱 한 번만 실행된다
- But, 스프링에서 직접 제공하는 애플리케이션 컨텍스트 테스트 지원 기능이 더 편리



