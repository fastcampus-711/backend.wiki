## 상황
1. InheritanceType.Join의 구조에서 파생되는 여러 상황

## 문제점
- 자식 테이블 조회 시 (SELECT 시) 모든 자식테이블을 부모 테이블에 Join 후 SELECT 문 실행 [첨부1]
- 만약 이 문제가 조회 시간을 비약적으로 증가시킨다면 이는 고객 경험에 좋지 않은 영향
- 먼저 현재 조회 시 걸리는 시간을 측정하고 이를 개선해나가며 최선의 방식을 모색

**첨부1**
```
Hibernate: 
    select
        ...
    from
        common_post cp1_0 
    left join
        complain cp1_1 
            on cp1_0.id=cp1_1.id 
    left join
        free_post cp1_2 
            on cp1_0.id=cp1_2.id 
    left join
        market cp1_3 
            on cp1_0.id=cp1_3.id 
    left join
        notice_post cp1_4 
            on cp1_0.id=cp1_4.id 
    left join
        qna cp1_5 
            on cp1_0.id=cp1_5.id 
    where
        (
            cp1_0.deleted is FALSE
        ) 
        and cp1_0.dtype=? 
    order by
        cp1_0.created_at desc 
    offset
        ? rows 
    fetch
        first ? rows only
```

**모든 Child Entity가 아래와 같이 Generic으로 설계된 하나의 Repository를 공유하고 있는 상황**
![image](https://github.com/fastcampus-711/backend/assets/58409670/7928f65c-8510-43b4-b7d6-355cdbdbe230)
 - 위와 같이 설계되었을 때 모든 테이블을 JOIN하는 문제는 피할 수 없다는 서칭 결과

## 문제 해결 과정
### 조회 구문 (JPA Repository)
![image](https://github.com/fastcampus-711/backend/assets/58409670/ba92959e-ed52-47f3-a33f-12e61b0f3e44)

- CREATE, UPDATE, DELETE 쿼리 시간이 길어지더라도 SELECT 요청이 더 많을 수 밖에 없기 때문에
  **SELECT 시간이 단축되는 방법을 선택할 예정**

## 사전 지식
1. Multi Column Index일 때, 질의 컬럼이 모두 조합 인덱스에 있는 경우, 물리적인 데이터 블록을 읽을 필요가 없어 조회 속도가 빠르다.
2. Index를 사용하면 INSERT 성능이 크게 저하되는 경향이 있다.
3. Index를 무조건 많이 설정하면 예기치 못한 DB 성능 부하를 초래할 수 있다.

### 테스트 내용
 - 환경: MYSQL Workbench
 - Column = dtype[size=6], visible[boolean], deleted[boolean], created_at[date], title[String] 인 Table에 100개의 랜덤 데이터 생성
![image](https://github.com/fastcampus-711/backend/assets/58409670/5333737a-646a-4151-86de-5ee40f937da3)

#### 최종 목표를
``` Java
Page<T> findByDtypeAndVisibleAndTitleContainingIgnoreCase
```
#### 로 두고 하나씩 해결해보자. (통합 검색 기능이기 때문에 많이 사용될 SELECT 문 -> Index 필요)

### 1. title의 경우 '%검색어%' 이므로 Full Scan의 대상이다 -> Indexing이 의미 없다.
#### 따라서 기준이 되는 시작 구문은 아래와 같다.

``` Java
List<T> findAll(String keyword)
```

현재 실험을 진행하고 있는 Entity에 아래와 같은 설정이 되어있기 때문에 기본적으로 deleted 컬럼에 대한 index 여부에 따른 조회 속도를 먼저 살펴보자. 

![image](https://github.com/fastcampus-711/backend/assets/58409670/6162d3ed-bc57-4e2e-85f4-6f0b3269695c)

#### Index를 설정하지 않은 경우 (평균: duration: 0초, fetch: 약 1.7초)
![image](https://github.com/fastcampus-711/backend/assets/58409670/3668d811-735d-42b1-94f0-47c34108055d)


#### Index를 설정한 경우 (평균: duration: 0초, fetch: 약 4.4초)
![image](https://github.com/fastcampus-711/backend/assets/58409670/a8ab6f18-6593-48b7-b7d7-0457a697af39)

#### 고찰
 - deleted는 boolean으로 경우의 수가 2가지, 즉 중복도가 매우 높은 경우다. 
 - 중복도가 높다보니 index로 눈에 띄는 duration time 개선을 확인하긴 어려웠다.
 - 이 경우 index 설정이 되려 접근 과정을 복잡하게 만들어 **결과를 만드는 fetch time이 증가**했다.
 - **=> 중복도가 높은 Column에서 많은 데이터를 가져와야할 경우에는 Index를 지정하지 않는 것이 좋다.**

#### 다음 실험은 중복도가 매우 낮은
``` Java
List<T> findByTitle(String keyword)
```
#### 로 두고 진행해보자.

#### Index를 설정하지 않은 경우 (평균: Duration: 약1.5초, fetch: 0초)
![image](https://github.com/fastcampus-711/backend/assets/58409670/c0159be4-ea9a-400f-bb08-376c1f6a513f)

#### Index를 설정한 경우 (평균: Duration: 0초, fetch: 0초)
![image](https://github.com/fastcampus-711/backend/assets/58409670/51363b92-fcc0-4466-9bcd-0ce2b0b1062a)

#### 고찰
 - 실험 결과 Duration 시간이 기하급수적으로 감소했다. 
 - 이유를 서칭한 DB에 따라 다를 수 있으나 일반적으로 String 타입의 Column에 대해서는 **500자까지 indexing 방식을 통해 접근 속도를 개선**시켜준다고 한다.
 - 하지만 우리는 '검색'이므로 Title은 Full Scan의 대상이다. 따라서 실험적 경험으로 남겨두고 다음으로 넘어가자.


#### 다음 실험은 Indexing에 dtype, deleted를 추가한
``` Java
List<T> findByDtype(String dtype)
```
#### 로 두고 진행해보자.

#### Index를 설정하지 않은 경우 (평균: Duration: 약0초, fetch: 약1.6초)
![image](https://github.com/fastcampus-711/backend/assets/58409670/78f5d4fb-e8f9-444d-a084-ba9dc613f92c)


#### Index를 설정한 경우 (평균: Duration: 약0초, fetch: 약2.5초)
![image](https://github.com/fastcampus-711/backend/assets/58409670/afbb74ee-f6c1-45e2-9761-69a42c75b0fa)

#### 고찰
 - dtype의 경우도 경우의 수가 6가지로 중복도가 매우 높다. 
 - 그렇다보니 deleted일 때와 비슷한 경향의 결과를 얻었다.
 - 결과적으로 중복도가 높은 경우 indexing은 되려 Fetch Time을 증가시키기만할 뿐이라는 결론을 얻을 수 있었다.


#### 다음 실험은 Indexing에 dtype, visible, deleted 을 추가한
``` Java
List<T> findByDtypeAndVisible(String dtype, boolean visible)
```
#### 로 두고 진행해보자.

#### Index를 설정하지 않은 경우 (평균: Duration: 약0초, fetch: 약1.7초)
![image](https://github.com/fastcampus-711/backend/assets/58409670/2f7b0022-c6b5-4627-abc2-683500baf942)

#### Index를 설정한 경우 (평균: Duration: 약0초, fetch: 약1.4초)
![image](https://github.com/fastcampus-711/backend/assets/58409670/5f63cbfe-798c-4842-8074-793fd6b69af0)

#### 고찰
 - indexing한 column들의 경우의 수를 곱하면 6 * 2 * 2 = 24이다.
 - 대략적으로 indexing 경우의 수가 3depth이상이며 24이상부터 fetch time이 감소함을 알 수 있다.


#### 다음으로 위에 구문에 Pageable 구현체를 추가한(SQL 구문에 order by 추가)
``` Java
Page<T> findByDtypeAndVisible(String dtype, boolean visible, Pageable pageable)
```
#### 로 두고 진행해보자.
 - Index를 생성하는 과정에서 기본적으로 오름차순으로 정렬이 된다.
 - 내림차순의 데이터를 요청한 경우 플래너가 테이블을 역방향으로 스캔한다.
 - 따라서 orderBy의 대상이되는 Column이 Indexing이 되어있을 경우 매우 효율적이다.
 => 현재 sorting은 created_at으로 진행되고 있다.
 => created_at은 중복도가 매우 낮으므로, 앞선 경험으로 Indexing 우선순위가 높아야하나,
    DB에 created_at이 연속적으로 존재할 때 Fetch Time이 줄어들 수 있다라는 생각이 들어 
    Indexing **우선순위 제일 앞과 뒤에 각각 넣어보고 결과를 확인해보자.**

#### Index를 설정하지 않은 경우 (평균: Duration: 약1.65초, fetch: 0.3초)
![image](https://github.com/fastcampus-711/backend/assets/58409670/db5ea270-0847-4f02-921a-b516c54e5c07)

#### Index를 설정한 경우 
**index 순서: dtype, visible, deleted, created_at; (평균: Duration: 0초, fetch: 2.6초)**
![image](https://github.com/fastcampus-711/backend/assets/58409670/e1417e66-b468-4d47-9e6d-762fa53ec1ce)

**index 순서: created_at, dtype, visible, deleted; (평균: Duration: 약1.65초, fetch: 약0.3초)**
![image](https://github.com/fastcampus-711/backend/assets/58409670/bd01d548-9b93-41bf-91f6-e1f1456f08fe)
 - 이 경우는 Indexing을 하지 않을 때와 같은 경우이다.
 - 즉, order by Column이 indexing의 마지막에 있는 경우가 아니라면, 
   order by column은 indexing 대상 컬럼이라고 판단할 수 없다.

#### 고찰
 - 예상했지만 엄청난 차이로 **Order by의 대상이되는 Column**은 중복도의 높고 낮음과는 별개로 **index 순서가 최후순위에 있을 때 Duration Time이 감소함을 확인**했다. 하지만 반대로 Fetch Time이 크게 증가했다.
 - SQL문의 종류에 따라 Duration과 Fetch Time을 고려하여 indexing할 필요가 있다.


#### 마지막으로
``` Java
Page<T> findByDtypeAndVisibleAndTitleContainingIgnoreCase(String dtype, boolean visible, Pageable pageable)
```
#### 로 두고 진행해보자.

#### Index를 설정하지 않은 경우
 (평균: Duration: 약1.6초, fetch: 0초)**
![image](https://github.com/fastcampus-711/backend/assets/58409670/fd8fa583-8e08-40e7-a0df-d85669a9cda0)

#### Index를 설정한 경우 
**index 순서: dtype, visible, deleted, created_at; (평균: Duration: 약2.5초, fetch: 0초)
![image](https://github.com/fastcampus-711/backend/assets/58409670/1e40b410-5337-4c6d-b91f-25a910fe6c33) 
 - 3Character 초과의 String에 대해서는 Turbo Boyer-Moore Algorithm을 사용하기 때문에 Duration 기간안에 문자열을 가져오는 Fetch 시간이 숨어 있을 것으로 추정
 - 플래너가 인덱스를 통해서 순차 탐색 위치를 찾아서 이득을 보는 시간보다
   인덱스가 길어서 Fetch Time이 길어지면서 갖는 손해가 더 큰 것으로 추정

위 결과를 토대로 index를 다방면으로 섞어서 조합해본 걸과
숨어있는 Fetch Time까지 고려한 **최소의 Duration Time일 때의 Index 순서는 아래**와 같다.
**index 순서: dtype, visible, deleted; (평균: Duration: 약1.3초, fetch: 0초)
![image](https://github.com/fastcampus-711/backend/assets/58409670/e60b3d2e-68e3-430f-9ec9-6c08d6040199)

#### 지금까지 100만개의 Dummy Data 기반, Index 순서와 Duration, Fetch Time의 상관관계를 알아봤다.
#### 결론 
 - Indexing하는 Column의 개수가 많아질수록 **Duration Time은 감소하지만 Fetch Time은 증가**한다.
 - Order By 대상 Column의 경우 Index 최후순위에 배치해야 한다.

### 최선의 Index 지정 방식은 알았다. 이제 Join이 5번 진행됐을 때 앞서 찾은 최선의 환경에서의 조회 속도를 확인해보자.
