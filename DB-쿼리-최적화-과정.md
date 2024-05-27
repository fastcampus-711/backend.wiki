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
#### CREATE(생성) 및 UPDATE(수정)
 - 10000개의 Post 생성;

Post의 Column 값 [category_id, title, visible, dtype]
 - 1~10사이의 "category_id"
 - 1~50글자의 숫자와 영어로 이루어진 "title"
 - true or false 인 "visible"
 - ["FreePost", "NoticePost", "Complain", "Market", "Qna"] 중 하나인 "dtype"

#### Delete(삭제)
 - 0 or 1 랜덤으로 생성; 1 생성 시, deleted = true로 변경

### 현재 1만건 생성, 수정, 조회, 삭제 시 걸리는 시간 [Intellij Test Code를 통해 진행]

<details>
  <summary>5회 테스트 결과 평균: 87.2ms</summary>

#### 1회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/207c2091-b4b0-47ad-912a-50394f9481c1)

#### 2회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/8fa148ab-d258-4b9f-a7e2-cd500c586fd2)

#### 3회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/a94c8a6a-a4e4-46b1-8c31-03aa48904550)

#### 4회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/f276bf63-95dc-4467-846c-0c80bff0f381)

#### 5회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/8f5df881-67ce-40c1-9a24-8c366174c31b)

</details>


### Index 방식 추가 - 1 [index Columns = deleted]

<details>
  <summary>5회 테스트 결과 평균: 102.8ms</summary>

#### 1회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/45bd501a-b4d8-4d06-af79-87c6f6af91c8)

#### 2회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/25a6153c-9974-4d0d-9a86-7408313c28fc)


#### 3회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/e50a671f-9176-479b-b73d-fa421e54cfa2)


#### 4회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/c295fee4-0371-4d47-aa5f-562247598abc)


#### 5회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/c515f0f1-a291-4914-953c-643126482fe0)

</details>

 - index Columns가 적절히 주어지지 못한 경우 오히려 조회 시간이 증가


### Index 방식 추가 - 2 [index Columns = deleted, visible, dtype, category_id]

<details>
  <summary>5회 테스트 결과 평균: 98.2ms</summary>

#### 1회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/6c61ee8e-2b58-4c0b-8196-309d072fcd88)

#### 2회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/47ab8529-4f6d-45ca-8057-c8a5f8fa5d6f)

#### 3회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/f8f230df-aba7-4cec-bbb4-5150285cdaa0)

#### 4회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/d4ace65e-f56a-4f63-8c1b-cfc129190cc2)

#### 5회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/de4b107d-9026-4038-9c80-2ec2870cca19)

</details>

 - index column을 중복도가 높은 것에서 낮은 것 순으로 지정
 - index Column을 적절히 추가하면 조회 시간이 감소하지만
   여전히 index column이 없는 것보다 느림


### Index 방식 추가 - 3 [index Columns = category_id, dtype, visible, deleted]

<details>
  <summary>5회 테스트 결과 평균: 88.4ms</summary>

#### 1회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/f200d6f5-ef1e-4cf8-9a64-0b349e29a5ac)

#### 2회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/68fbb9ee-4c79-43aa-b34c-48cdfe81a886)

#### 3회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/5da56230-6454-4731-8752-b076efcfc2f9)

#### 4회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/c05ac71e-064d-4c7e-80de-e4a92738000a)

#### 5회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/45b196e9-4ba2-49d4-a334-9fa4838c2ba0)

</details>

 - 상위의 방식과 반대로
   index column을 중복도가 낮은 것에서 높은 것 순으로 지정
 - 이와 같이 지정 시, **index가 없을 때와 동일한 수준의 조회 성능**
** index column 지정 순서는 중복도가 낮은 것에서 높은 것 순**


### Index 방식 추가 - 4 [index Columns = title, category_id, dtype, visible, deleted]

<details>
  <summary>5회 테스트 결과 평균: 91ms</summary>

#### 1회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/41d678a1-9e0e-4400-b62a-e014d009dc33)

#### 2회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/4d79e533-276d-4024-9a2e-eeb720e9dca7)

#### 3회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/51202107-d802-4cbf-8db7-cd73676801b8)

#### 4회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/f8726a7b-8e9c-46be-be5a-1590303fe79b)

#### 5회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/88e0b3bb-9b95-4d70-8f23-b272d468f202)

</details>

 - title에 대해서는 "Containing"이기 때문에 index가 성능에 영향 없을 것으로 예상 (Full Scan의 대상)
 - 실제로 상위 방식에 title을 index로 추가했을 때 **조회 속도가 느려짐**


## 가정: JPA 구문을 중복도가 낮은 순 -> 높은 순으로 수정하면 조회 속도가 빨라지지 않을까?
### JPA 구문을 아래와 같이 수정
![image](https://github.com/fastcampus-711/backend/assets/58409670/24d791f0-351a-49f0-99c7-a643fac20fc9)

### 결과 [index Columns = category_id, dtype, visible, deleted]

<details>
  <summary>5회 테스트 결과 평균: 89.6ms</summary>

#### 1회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/ad3c3b59-3ef9-4426-8d9a-9ceaee573351)

#### 2회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/b87f1c29-3df7-45f0-a57f-026980f0153d)

#### 3회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/f6f5f720-6adc-4b80-92b0-0ea7b545d21b)

#### 4회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/b0a9ade1-f18e-4b10-a688-e3309c75b51c)

#### 5회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/b4564ebf-3425-4e29-8a0e-a2346dd59716)

</details>


동일 조건의 이전 결과의 평균: 87.2ms

**쿼리문 상의 조건문의 순서는 조회 속도에 영향을 끼치지 않음**

### index column이 올바르게 지정되었다면, 조회 속도가 빨라져야한다. 하지만 그렇지 못하다는 것은 무엇가 놓치고 있는 것이다.

다시 쿼리문을 확인해본 결과 놓친 부분을 확인할 수 있었다.

```
Hibernate: 
    select
        cp1_0.id,
        cp1_0.dtype,
        cp1_0.category_id,
        cp1_0.content,
        cp1_0.count_of_comments,
        cp1_0.created_at,
        cp1_0.created_by,
        cp1_0.deleted,
        cp1_0.dtype,
        cp1_0.hits,
        cp1_0.modified_at,
        cp1_0.modified_by,
        cp1_0.count_reaction_type_bad,
        cp1_0.count_reaction_type_good,
        cp1_0.title,
        cp1_0.user_id,
        cp1_0.visible,
        cp1_2.blind_at,
        cp1_2.blind_by,
        cp1_3.image_urls,
        cp1_3.status,
        cp1_3.type,
        cp1_4.image_urls,
        cp1_4.post_at,
        cp1_5.status,
        cp1_5.type 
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
        and cp1_0.visible=? 
        and upper(cp1_0.title) like upper(?) escape '\' 
    order by
        cp1_0.created_at desc 
    offset
        ? rows 
    fetch
        first ? rows only
```

**order by cp1_0.created_at desc**
- Pageable의 인자인 sort에 created_at column이 내포되어 있었다. 
- 다시 이전의 index column에 created_at을 추가해서 결과를 확인해보자.

<details>
  <summary>5회 테스트 결과 평균: 93.4ms</summary>

#### 1회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/a7ac84e0-0b7e-464f-be6c-21368a7f93b3)

#### 2회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/d2efef1c-e096-440e-882a-4924f2004950)

#### 3회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/d6d7f47d-1880-4942-9475-8d586e76a788)

#### 4회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/2a336f91-9b45-4b2a-a119-e6ea734604c9)

#### 5회차
![image](https://github.com/fastcampus-711/backend/assets/58409670/12d99fcf-8c5a-4ddc-95e7-7e01624593b7)

</details>

 - 결과적으로 created_at을 index에 추가해도 눈에띄는 속도 향상은 없었다.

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

현재 실험을 진행하고 있는 Entity에 아래와 같은 설정이 되어있기 때문에 기본적으로 deleted 컬럼에 대한 index 여부에 따른 조회 속도를 먼저 살펴보자. (또한, 더 정확한 테스트를 위 테스트 환경을 MySQL Workbench로 변경하였다.)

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
 