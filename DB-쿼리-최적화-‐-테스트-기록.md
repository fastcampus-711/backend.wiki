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
