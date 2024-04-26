## Naming

1. 기본적으로 Naming은 **누구나 알 수 있는 쉬운 단어**를 선택
2. **변수**는 **CamelCase**를 기본
3. **URL, 파일명** 등은 **kebab-case**
4. **패키지명**은 단어가 달라지더라도 **소문자**만 사용
5. **ENUM or 상수**는 **대문자**
6. **함수명**은 **소문자로 시작**하고 **동사로 네이밍**
getUsername()
7. **클래스명**은 **명사**로 작성하고 **UpperCamelCase**를 사용
User
8. **객체 이름을 함수 이름에 중복해서 넣지 않음**
**line.getLength()** O / line.getLineLength() X
9. **컬렉션**은 **복수형 or 컬렉션 명시**
List ids, Map<key, value> studentMap
10. 이중적인 의미를 가지는 단어는 지양
11. 의도가 드러난다면 **되도록 짧은 이름**을 선택
12. **함수의 부수 효과를 설명**
    
    ```java
    public Order getOrder() {
    		if (order == null) {
    				order = new Order();
    		}
    		return order;
    }
    ```
    
    위와 같은 경우, getOrder() X / **getOrCreateOrder()** O
    
13. LocalDateTime → xxxAt
LocalDate → xxxDt

## Structure

1. **패키지는 목적별로 묶는다.**
user(User관련 페이지), email(email 관련 페이지)
2. **Controller**에서는 **Service 호출과 Exception 처리만**
    1. Controller단에서 로직 구현 지양
3. **하나의 메서드와 클래스는 하나의 목적만 수행**
4. 메소드와 클래스는 **최대한 작게** 만든다.
    1. 큰 클래스 몇 개가 아니라 **작은 클래스 여럿으로 이뤄진 시스템이 더욱 바람직**
5. **도메인 서비스를 만드는 것을 피하자**
    1. User라는 도메인이 있을 때, UserService로 만드는 것을 피하자.
    2. 위와 같이 도메인 네이밍을 딴 서비스가 만들어지면 자연스럽게 큰 클래스로 발전될 가능성이 높다. [4. 메소드와 클래스는 최대한 작게 만든다.]
    3. 기능 별로 세분화해서 만들자.
    UserRegisterService, UserEmailService

## Programming

1. **반복되는 코드를 작성하지 않는다**. (테스트 코드는 예외)
2. **변수**는 최대한 **사용하는 위치에 가깝게** 사용
3. 코드의 길이는 짧고 명료한 것이 좋지만,
**가독성이 떨어진다면 코드를 풀어서 작성**
4. **모든 예외는 무시하지말고 처리**
처리하지 않은 예외가 있다면, 그 이유를 명확하게 주석으로 작성
5. 예외를 던질 때, 최대한 **세부적인 예외**를 던지자
    1. 오류 메시지에 전후 상황의 정보를 담아 예외와 함께 던지자
6. 조건이 복잡할 경우 임시 **boolean을 생성해 단순화**
7. 조건문에 **부정 조건을 넣는 것을 피하자**
**if(status.isNormal()) O** / if(!status.isNormal()) X
8. 최대한 객체 타입 대신 **기본 자료형**을 선택
⇒ Autoboxing이 발생하지 않도록 주의

출처: https://week-year.tistory.com/131