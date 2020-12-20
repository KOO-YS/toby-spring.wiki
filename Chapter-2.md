<br>



# 테스트

<br>



#### Goals

- 만들어진 코드를 확신할 수 있게 해주고, 변화에 유연하게 대처할 수 있는 자신감을 주는 테스트
- 예상하고 의도했던 대로 코드가 정확히 동작하는지를 확인해서 만든 코드를 확신할 수 있게 해주는 작업

<br>

​	

### 🌱 Branch [`chapter02/refactor`](https://github.com/KOO-YS/toby-spring/tree/chapter02/refactor) 사용

<small>chapter 02는 코드가 연결되는 느낌이 강하기 때문에 소분류 브랜치를 사용하지 않았습니다 ! </small>

<br>

## 2.1 UserDaoTest 다시 보기

<br>

#### 기존에 진행한 UserDaoTest 테스트 특징

- **main() 메소드** 이용
- **테스트할 대상**인 UserDao 오브젝트를 가져와 **메소드 호출**
- 사용할 입력 값을 직접 코드에 입력
- 결과를 콘솔에 출력 후 성공 확인

<br>



##### 작은 단위의 테스트

- 테스트하고자 하는 대상을 명확히 한 뒤, 그 대상에만 집중해서 테스트
- `관심사의 분리` 적용
- **단위 테스트(Unit Test)** : 작은 단위의 코드에 대해 테스트를 수행하는 것

<br>



##### 자동수행 데스트 코드

- UserDaoTest : main()  메소드 안에 테스트할 데이터와 작업이 코드로 자동 실행된다
- 애플리케이션을 구성하는 클래스(ex. userDao) 안에 테스트 코드를 포함하는 것보다 별도로 클래스를 분리하는 것(ex.userDaoTest)이 낫다 

<br>



#### UserDaoTest의 문제점

1. 수동 확인 작업의 번거로움
   - 자동으로 진행되는 코드더라도 사람의 눈의로 확인하는 과정 필요
2. 실행 작업의 번거로움
   - main() 메소드를 이용하는 방법보다 좀 더 편리하고 체계적인 테스트를 실행하고 결과 확인하는 방법 필요

<br>

<br>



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

<br>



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

<br>

<br>



## 2.3 테스팅 프레임워크 JUnit

<br>

#### 테스트 결과의 일관성

*UserDaoTest로 테스트하면 이전 테스트와 중복된 데이터가 들어갈 때 에러가 발생했다*

-> <u>**테스트의 외부 상태에 따라 성공,실패 여부가 달라지면 안 된다**</u>

<br>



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

<br>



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

<br>



##### 픽스처 fixture

- 테스트를 수행하는 데 필요한 정보나 오브젝트
- ex. UserDaoTest의 dao

<br>

<br>



## 2.4 스프링 테스트 적용

<br>

애플리케이션 컨텍스트처럼 생성에 많은 시간과 자원이 소모되는 경우에는 <u>**테스트 전체가 공유하는 오브젝트**</u>를 만들기도 한다. 

이때도 테스트는 **일관성 있는 실행 결과**를 보장해야하며, 테스트의 **실행순서가 결과에 영향을 미치지 않아야 한다**

###### <del>@BeforeClass 스태틱 메소드</del>

- JUnit이 지원하는 스태틱 메소드
- 테스트 클래스 전체에 걸쳐 딱 한 번만 실행된다
- But, <u>스프링에서 직접 제공하는 애플리케이션 컨텍스트 테스트 지원 기능</u>이 더 편리

##### 테스트를 위한 애플리케이션 컨텍스트 관리

```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(locations="applicationContext.xml")
public class UserDaoTest {
    
    @Autowired
    private ApplicationContext context; 
    // 인스턴스 변수 context를 초기화해주는 코드가 없어도 애플리케이션 컨텍스트가 자동 주입된다
    
    ...
        
    @Before
    public void setUp(){
        this.dao = context.getBean("userDao", UserDao.class);
    }


```

**@RunWith** : JUnit 프레임워크의 테스트 실행 방법을 확장할 때 사용하는 애노테이션

\* **SpringJUnit4ClassRunner** : JUnit용 테스트 컨텍스트 프레임워크 확장 클래스

SpringJUnit4ClassRunner를 지정해주면 JUnit이 테스트를 진행하는 중에 테스트가 사용할 애플리케이션 컨텍스트를 만들고 관리하는 작업을 진행

\* **ContextConfiguration** : 자동으로 만들어줄 애플리케이션 컨텍스트의 설정파일 위치 지장



##### 테스트 메소드의 컨텍스트 공유

- 스프링의 테스트 애플리케이션 컨텍스트는 테스트 개수와 상관없이 한 번만 만들어져 공유되어 사용된다. (한번 실행) -> *재사용 할 수 있기 때문에, 테스트의 수행 속도가 빨라진다*

- 스프링 테스트 컨텍스트 프레임워크의 기능은 하나의 테스트 클래스 안 뿐만이 아니라 (`조건`: )**여러 개의 테스트 클래스가 같은 설정파일을 가진 애플리케이션 컨텍스트를 사용**한다면, (`결과`: )**클래스 사이에서도 애플리케이션 컨텍스트 공유가 이루어진다**



##### @Autowired

- 이 어노테이션이 붙은 인스턴스 변수가 있으면, 테스트 컨텍스트 프레임워크는 **변수 타입과 일치하는 컨텍스트 내 빈을 찾는다**

- 찾아서 일치하는 빈이 있다면, 인스턴스 변수에 주입

- 생성자/수정지 메소드가 없더라도 주입이 가능

- 별도의 DI 정보 없이 필드의 타입 정보를 이용해 빈을 자동으로 가져올 수 있다 -> `타입에 의한 자동 와이어링`

  \* @Autowired가 붙은 변수(스프링 애플리케이션 컨텍스트)는 초기화할 때 자기 자신도 빈으로 등록한다  



운영 중인 DB DataSource를 함부로 테스트 할 수 없다. 테스트 코드에 의한 DI를 이용해서 테스트 중에 DAO 가 사용할 DataSource 오브젝트로 대체해준다

##### @DirtiesContext

- **테스트 메소드에서 <u>애플리케이션 컨텍스트의 구성이나 상태를 변경</u>한다는 것**을 테스트 컨텍스트 프레임워크에 **알려준다**
  - 테스트에서 빈의 의존관계를 강제로 DI하는 방법을 사용했을 때 문제를 피할 수 있다
- 클래스뿐만이 아니라 하나의 **메소드에서만 컨텍스트의 상태를 변경**할 수 있다
  - 해당 메소드의 실행이 끝나고 나면 진행되는 테스트를 위해 변경된 애플리케이션 컨텍스트는 폐기되고 새로운 애플리케이션 컨텍스트가 만들어진다
- 수동 DI



> ***DI의 장점을 살려서 테스트시 설정을 분리하는 방법  Tip***
>
> 아예 테스트에서 사용될 DataSource 클래스가 빈으로 정의된 테스트 **전용 설정 파일을 따로 만들어 둔 후**(`분리`), 
>
> 테스트 클래스의 @ContextConfiguration 어노테이션의 **locations 속성 값을 테스트용 설정파일로 변경**해 주면 된다.

<br>



---

##### 침투적 기술과 비침투적 기술

**침투적(invasive) 기술** 

- 가술을 적용했을 때, 애플리케이션 코드에 기술 관련 API가 등장하거나, 특정 인터페이스나 클래스를 사용하도록 강제하는 기술
- 애플리케이션 코드가 해당 기술에 종속되는 결과를 가져온다

**비침투적(noninvasive) 기술**

-  애플리케이션 로직을 담은 코드에 아무런 영향을 주지 않고 적용이 가능
- 기술에 종속적이지 않은 순수한 코드를 유지할 수 있도록 함 -> `스프링`

<br>

<br>



## 2.5 학습 테스트 <small>learning test</small>

<br>

자신이 만들지 않은 프레임워크나 라이브러리에 대해 작성하는 테스트

##### 학습 테스트의 장점

- 다양한 조건에 따른 기능을 손쉽게 만들 수 있다
- 학습 테스트 코드를 개발 중에 참고할 수 있다
- 제품을 업그레이드할 때 호환성 검증을 도와준다

<br>



#### [ 학습 테스트 비교 ]

<br>

1. ##### JUnit 테스트 오브젝트 테스트

- 현재 스태틱 변수에 담긴 오브젝트와 자신을 비교해서 같지 않다는 사실 검증

```java
import org.junit.jupiter.api.Test;

import static org.junit.Assert.assertThat;
import static org.hamcrest.Matchers.*;

public class JUnitTest {
    static JUnitTest testObject;
    
    @Test
    public void test1(){
        assertThat(this, is(not(sameInstance(testObject))));
    }
}
```

- 매번 새로운 오브젝트가 만들어지기 때문에 컬렉션 안에 중복되는 원소가 들어가지 않는다는 사실 검증
  - `hasItem()` : 컬렉션의 원소인지를 검사

```java
import org.junit.jupiter.api.Test;

import java.util.Set;

import static org.junit.Assert.assertThat;
import static org.hamcrest.Matchers.*;

public class JUnitTest {
    static Set<JUnitTest> testObjectSets;
    
    @Test
    public void test2(){
        assertThat(testObjectSets, not(hasItem(this)));
    }
}

```

<br>

2. ##### 스프링 테스트 컨텍스트 테스트

- 스프링의 테스트용 애플리케이션 컨텍스트는 테스트 개수에 상관없이 한 개만만들어진다 -> 모든 테스트에 공유된다

```java
import com.training.spring.dao.UserDao;
import org.junit.jupiter.api.Test;
import org.junit.runner.RunWith;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.context.ApplicationContext;
import org.springframework.test.context.ContextConfiguration;
import org.springframework.test.context.junit4.SpringJUnit4ClassRunner;

import static org.hamcrest.Matchers.*;
import static org.junit.Assert.assertThat;
import static org.junit.Assert.assertTrue;

//@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration(classes = UserDao.class)		// Annotation 설정 방식으로 변경
public class SpringTest {


    // 테스트 조건 :  테스트 컨텍스트가 매번 주입하는 애플리케이션 컨텍스트는 항상 같은 오브젝트
    @Autowired
    ApplicationContext context;

    static ApplicationContext contextObject = null;

    @Test
    public void test1(){
        assertThat(contextObject == null || contextObject == this.context, is(Boolean.TRUE));
        contextObject = this.context;
    }
    @Test
    public void test2(){
        assertTrue(contextObject == null || contextObject == this.context, is(Boolean.TRUE));
        contextObject = this.context;
    }
    @Test
    public void test3(){
        assertThat(contextObject, either(is(nullValue())).or(is(this.context)));
        contextObject = this.context;
    }
}
```

- ##### 사용된 Matcher

  - `assertTrue()` : 비교 대신 반환값이 True인지 확인, `assertThat()`보다 코드가 간결해짐
  - `nullValue()` : 오브젝트가 null인지 확인
  - `either()` `.or()` : 두 조합으로 OR 조건으로 비교

<br>



#### 버그 테스트 <small>bug test</small>

코드에 오류가 있을 떄 그 **오류를 가장 잘 드러내줄 수 있는 테스트**

##### 버그 테스트의 장점

- 테스트의 완성도를 높여준다

- 버그의 내용을 명확하게 분석하게 해준다

- 기술적인 문제를 해결하는 데 도움이 된다

  > ###### 동등 분할 equivalence partitioning
  >
  > 같은 결과를 내는 값의 범위로 구분하여 각 대표값으로 테스트하는 방법
  >
  > <br>
  >
  > ###### 경계값 분할 boundary value analysis
  >
  > 동등분할 범위의 경계의 근처에 있는 값을 이용해 테스트하는 방법
  >
  > ex) 입력값이 숫자일 때, `0`, `0 주변값`, `정수 최대값`, `정수 최소값`