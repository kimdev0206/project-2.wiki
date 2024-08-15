## 1. 중복된 레코드에 DISTINCT 키워드를 사용합니다.

```mermaid
erDiagram
   promotions {
      int id PK
      varchar(45) title
      decimal discount_rate
      date start_at
      date end_at
   }

   promotion_users {
      int user_id PK, FK
      int promotion_id PK, FK
   }

   promotion_categories {
      int book_id PK, FK
      int category_id PK
      int promotion_id PK, FK
   }

   promotions || --o{ promotion_categories : ""
   promotions || --o{ promotion_users : ""
```

다이어그램의 각 테이블 간에 LEFT JOIN 을 사용하고 있습니다. 활성화된 프로모션이라면, promotions.id 당 레코드 한개는 필수로 가져와야 하기 때문입니다.

```sql
SELECT
  p.id,
  p.discount_rate,
  pu.user_id,
  pc.category_id
FROM
  promotions AS p
LEFT JOIN
  promotion_users AS pu 
  ON p.id = pu.promotion_id
LEFT JOIN
  promotion_categories AS pc 
  ON p.id = pc.promotion_id
WHERE
  p.start_at IS NULL 
  OR NOW() BETWEEN p.start_at AND p.end_at;
```

결과는 다음과 같고, 불필요한 레코드를 조회하고 있습니다.

```
id|discount_rate|user_id|category_id|
--+-------------+-------+-----------+
 1|          0.3|       |          1|
...promotion_categories.cateory_id = 1 에 해당하는 레코드 수. 중복된 레코드.
 2|          0.1|    101|           |
...promotion_users.category_id = 2 에 해당하는 레코드 수. 중복되지 않은 레코드.
```

먼저 promotion_categories.cateory_id = 1 에 해당하며, 중복된 레코드는 DISTINCT 키워드를 사용합니다.

### 개선 코드

```sql
SELECT
  DISTINCT p.id,
  p.discount_rate,
  pu.user_id,
  pc.category_id
FROM
  promotions AS p
LEFT JOIN
  promotion_users AS pu 
  ON p.id = pu.promotion_id
LEFT JOIN
  promotion_categories AS pc 
  ON p.id = pc.promotion_id
WHERE
  p.start_at IS NULL 
  OR NOW() BETWEEN p.start_at AND p.end_at;
```

```
id|discount_rate|user_id|category_id|
--+-------------+-------+-----------+
 1|          0.3|       |          1|
 2|          0.1|    101|           |
...promotion_users.category_id = 2 에 해당하는 레코드 수. 중복되지 않은 레코드.
```

**[1000개 도서 - 1000명 회원] 도서 목록 조회 테스트 코드 결과**

<table>
<tr>
  <th>1번 방식 전</th>
  <th>1번 방식 후</th>
</tr>
<tr>
  <td>

```
전체 조회  
  √ [선정: 조인 방식] 전체 조회 (8625 ms)
부분 조회 (첫 페이지)    
  √ [선정: 서브쿼리 방식] 부분 조회 (첫 페이지) (166 ms)
부분 조회 (중간 페이지)  
  √ [선정: 서브쿼리 방식] 부분 조회 (중간 페이지) (189 ms)
부분 조회 (마지막 페이지)  
  √ [선정: 서브쿼리 방식] 부분 조회 (마지막 페이지) (147 ms)
검색어 검색  
  √ [선정: 조인 방식] 검색어 검색 (전체 조회) (7291 ms)
  √ [선정: 조인 방식] 검색어 검색 (부분 조회) (7491 ms)
특정 카테고리 식별자 검색  
  √ [선정: 조인 방식] 특정 카테고리 식별자 검색 (전체 조회) (2588 ms)
  √ [선정: 조인 방식] 특정 카테고리 식별자 검색 (부분 조회) (3240 ms)
인기순 정렬  
  √ [선정: 조인 방식] 인기순 정렬 (전체 조회) (9363 ms)
  √ [선정: 조인 방식] 인기순 정렬 (부분 조회) (7839 ms)
다중 조건 검색  
  √ [선정: 조인 방식] 다중 조건 검색 (222 ms)
```
  </td>
  <td>

```
전체 조회  
  √ [선정: 조인 방식] 전체 조회 (994 ms)
부분 조회 (첫 페이지)  
  √ [선정: 서브쿼리 방식] 부분 조회 (첫 페이지) (74 ms)
부분 조회 (중간 페이지)  
  √ [선정: 서브쿼리 방식] 부분 조회 (중간 페이지) (52 ms)
부분 조회 (마지막 페이지)  
  √ [선정: 서브쿼리 방식] 부분 조회 (마지막 페이지) (58 ms)
검색어 검색  
  √ [선정: 조인 방식] 검색어 검색 (전체 조회) (647 ms)
  √ [선정: 조인 방식] 검색어 검색 (부분 조회) (618 ms)
특정 카테고리 식별자 검색  
  √ [선정: 조인 방식] 특정 카테고리 식별자 검색 (전체 조회) (290 ms)
  √ [선정: 조인 방식] 특정 카테고리 식별자 검색 (부분 조회) (283 ms)
인기순 정렬  
  √ [선정: 조인 방식] 인기순 정렬 (전체 조회) (859 ms)
  √ [선정: 조인 방식] 인기순 정렬 (부분 조회) (636 ms)
다중 조건 검색  
  √ [선정: 조인 방식] 다중 조건 검색 (58 ms)
```
  </td>
</tr>
</table>

### 문제점

```
id|discount_rate|user_id|category_id|
--+-------------+-------+-----------+
 1|          0.3|       |          1|
 2|          0.1|    101|           |
...promotion_users.category_id = 2 에 해당하는 레코드 수. 중복되지 않은 레코드.
```

promotion_users.cateory_id = 2 에 해당하며, 중복되지 않은 레코드가 남아있습니다.

promotion_users 테이블의 레코드가 많아진다면, 처리 시간은 다시 느려집니다.

<table>
<tr>
  <th>1번 방식 후. 1000개 도서 - 1000명 회원</th>
  <th>1번 방식 후. 1000개 도서 - 5000명 회원</th>
</tr>
<tr>
  <td>

```
전체 조회  
  √ [선정: 조인 방식] 전체 조회 (994 ms)
부분 조회 (첫 페이지)  
  √ [선정: 서브쿼리 방식] 부분 조회 (첫 페이지) (74 ms)
부분 조회 (중간 페이지)  
  √ [선정: 서브쿼리 방식] 부분 조회 (중간 페이지) (52 ms)
부분 조회 (마지막 페이지)  
  √ [선정: 서브쿼리 방식] 부분 조회 (마지막 페이지) (58 ms)
검색어 검색  
  √ [선정: 조인 방식] 검색어 검색 (전체 조회) (647 ms)
  √ [선정: 조인 방식] 검색어 검색 (부분 조회) (618 ms)
특정 카테고리 식별자 검색  
  √ [선정: 조인 방식] 특정 카테고리 식별자 검색 (전체 조회) (290 ms)
  √ [선정: 조인 방식] 특정 카테고리 식별자 검색 (부분 조회) (283 ms)
인기순 정렬  
  √ [선정: 조인 방식] 인기순 정렬 (전체 조회) (859 ms)
  √ [선정: 조인 방식] 인기순 정렬 (부분 조회) (636 ms)
다중 조건 검색  
  √ [선정: 조인 방식] 다중 조건 검색 (58 ms)
```
  </td>
  <td>

```
전체 조회
  √ [선정: 조인 방식] 전체 조회 (5484 ms)
부분 조회 (첫 페이지)
  √ [선정: 서브쿼리 방식] 부분 조회 (첫 페이지) (1101 ms)
부분 조회 (중간 페이지)
  √ [선정: 서브쿼리 방식] 부분 조회 (중간 페이지) (268 ms)
부분 조회 (마지막 페이지)
  √ [선정: 서브쿼리 방식] 부분 조회 (마지막 페이지) (307 ms)
검색어 검색
  √ [선정: 조인 방식] 검색어 검색 (전체 조회) (5216 ms)
  √ [선정: 조인 방식] 검색어 검색 (부분 조회) (5137 ms)
특정 카테고리 식별자 검색
  √ [선정: 조인 방식] 특정 카테고리 식별자 검색 (전체 조회) (560 ms)
  √ [선정: 조인 방식] 특정 카테고리 식별자 검색 (부분 조회) (586 ms)
인기순 정렬
  √ [선정: 조인 방식] 인기순 정렬 (전체 조회) (4835 ms)
  √ [선정: 조인 방식] 인기순 정렬 (부분 조회) (5733 ms)
다중 조건 검색
  √ [선정: 조인 방식] 다중 조건 검색 (105 ms)
```
  </td>
</tr>
</table>

<br/>

## 2. 인라인 뷰 서브쿼리를 사용합니다.

promotion_users.cateory_id = 2 에 해당하며, 중복되지 않은 레코드가 남아있습니다.

user_id 와 일치한 조건을 추가하기 위해, 동적 파라미터를 사용해야합니다. 여기서 기존에 사용된 뷰는 동적 파라미터를 사용할 수 없습니다.

뷰와 사용 형태는 비슷하고, 동적 파라미터를 사용할 수 있는 인라인 뷰 서브쿼리를 사용합니다.

### 개선 코드

```sql
SELECT
  DISTINCT p.id,
  p.discount_rate,
  pu.user_id,
  pc.category_id
FROM
  promotions AS p
LEFT JOIN
  promotion_users AS pu 
  ON p.id = pu.promotion_id
  AND pu.user_id = ?
LEFT JOIN
  promotion_categories AS pc 
  ON p.id = pc.promotion_id  
WHERE
  p.start_at IS NULL 
  OR NOW() BETWEEN p.start_at AND p.end_at;
```

```
id|discount_rate|user_id|category_id|
--+-------------+-------+-----------+
 1|          0.3|       |          1|
 2|          0.1|    101|           |
```

<table>
<tr>
  <th>2번 방식 전. 조인 방식</th>
  <th>2번 방식 후. 조인 방식</th>
</tr>
<tr>
  <td>

```sql
SELECT
  ...,  
  CONVERT(ROUND(b.price - b.price *
    MAX(ap.discount_rate)
  ), SIGNED) AS discountedPrice,
  MAX(ap.discount_rate) AS discountRate
FROM
  books AS b
LEFT JOIN
  active_promotions AS ap
  ON b.category_id = ap.category_id
  OR ap.user_id = ?;
```
  </td>
  <td>

```sql
WITH active_promotions AS (
  SELECT
    DISTINCT p.id,
    p.discount_rate,
    pu.user_id,
    pc.category_id
  FROM
    promotions AS p
  LEFT JOIN
    promotion_users AS pu
    ON p.id = pu.promotion_id
    AND pu.user_id = ?
  LEFT JOIN
    promotion_categories AS pc
    ON p.id = pc.promotion_id
  WHERE
    p.start_at IS NULL
    OR NOW() BETWEEN p.start_at AND p.end_at
)
SELECT
  ...,  
  CONVERT(ROUND(b.price - b.price *
    MAX(ap.discount_rate)
  ), SIGNED) AS discountedPrice,
  MAX(ap.discount_rate) AS discountRate
FROM
  books AS b
INNER JOIN 
  active_promotions AS ap
  ON b.category_id = ap.category_id
  OR ap.user_id = ?
GROUP BY
  b.id;
```
  </td>
</tr>
</table>

**[1000개 도서 - 5000명 회원] 도서 목록 조회 테스트 코드 결과**

<table>
<tr>
  <th>2번 방식 전</th>
  <th>2번 방식 후</th>
</tr>
<tr>
  <td>

```
전체 조회
  √ [선정: 조인 방식] 전체 조회 (5484 ms)
부분 조회 (첫 페이지)
  √ [선정: 서브쿼리 방식] 부분 조회 (첫 페이지) (1101 ms)
부분 조회 (중간 페이지)
  √ [선정: 서브쿼리 방식] 부분 조회 (중간 페이지) (268 ms)
부분 조회 (마지막 페이지)
  √ [선정: 서브쿼리 방식] 부분 조회 (마지막 페이지) (307 ms)
검색어 검색
  √ [선정: 조인 방식] 검색어 검색 (전체 조회) (5216 ms)
  √ [선정: 조인 방식] 검색어 검색 (부분 조회) (5137 ms)
특정 카테고리 식별자 검색
  √ [선정: 조인 방식] 특정 카테고리 식별자 검색 (전체 조회) (560 ms)
  √ [선정: 조인 방식] 특정 카테고리 식별자 검색 (부분 조회) (586 ms)
인기순 정렬
  √ [선정: 조인 방식] 인기순 정렬 (전체 조회) (4835 ms)
  √ [선정: 조인 방식] 인기순 정렬 (부분 조회) (5733 ms)
다중 조건 검색
  √ [선정: 조인 방식] 다중 조건 검색 (105 ms)
```
  </td>
  <td>

```
전체 조회    
  √ [선정: 조인 방식] 전체 조회 (15200 ms)
부분 조회 (첫 페이지)    
  √ [선정: 서브쿼리 방식] 부분 조회 (첫 페이지) (1180 ms)
부분 조회 (중간 페이지)    
  √ [선정: 서브쿼리 방식] 부분 조회 (중간 페이지) (1102 ms)
부분 조회 (마지막 페이지)    
  √ [선정: 서브쿼리 방식] 부분 조회 (마지막 페이지) (1232 ms)
검색어 검색    
  √ [선정: 조인 방식] 검색어 검색 (전체 조회) (16710 ms)
  √ [선정: 조인 방식] 검색어 검색 (부분 조회) (15110 ms)
특정 카테고리 식별자 검색    
  √ [선정: 조인 방식] 특정 카테고리 식별자 검색 (전체 조회) (4936 ms)
  √ [선정: 조인 방식] 특정 카테고리 식별자 검색 (부분 조회) (4363 ms)
인기순 정렬    
  √ [선정: 조인 방식] 인기순 정렬 (전체 조회) (14978 ms)
  √ [선정: 조인 방식] 인기순 정렬 (부분 조회) (14838 ms)
다중 조건 검색    
  √ [선정: 조인 방식] 다중 조건 검색 (86 ms)
```
  </td>
</tr>
</table>

### 문제점

의도와 다르게, 개선되지 않음을 확인할 수 있습니다. 

여기서 다른 시각으로 다른 문제점을 확인할 수 있었습니다. 

<br/>

2번 방식이 적용된 테스트 코드는, 실제 배포 환경에서 동작되는 처리 시간보다 느립니다.

테스트 코드에서 재연한 환경은, 도서 마다 좋아요 수가, 등록된 회원 수와 동일하다는 것입니다.

배포 환경은, 도서 마다 좋아요 수가, 등록된 회원 수와 동일하지 않습니다. 도서 마다 좋아요 수가 0 이라고 생각해도 좋습니다.

테스트 코드에서 좋아요 수 등록을 하지 않으면, 배포 환경과 유사한 처리 시간을 확인하였습니다.

즉 배포 환경에서 좋아요 수가 증가하면, 테스트 코드에서 재연한 환경처럼, 처리 시간이 느려질 것입니다.

<br/>

따라서 좋아요 수에 대해 최적화를 진행한 뒤, 2번 방식을 다시 적용해보아야 합니다.

<br/>

## 3. 좋아요 수 (likes) 컬럼의 집계 데이터를 추가합니다.

도서 목록 조회의 좋아요 수 항목으로, API 호출마다 likes 테이블의 매핑 데이터를 집계 해오고 있습니다.

likes 테이블의 매핑 데이터는 유지한 채, books.likes 라는 집계 데이터를 추가할 것 입니다. 

매핑 데이터를 유지하는 이유는, 좋아요 여부 (liked) 데이터 제공 시, 필요하기 때문입니다.

3번을 적용한 상태에서, 2번 방식 적용 여부는 다음과 같습니다.

**[1000개 도서 - 5000명 회원] 도서 목록 조회 테스트 코드 결과**

<table>
<tr>
  <th>3번 방식 후</th>
  <th>2번 + 3번 방식 후</th>
</tr>
<tr>
  <td>

```
전체 조회  
  √ [선정: 조인 방식] 전체 조회 (1909 ms)
부분 조회 (첫 페이지)  
  √ [선정: 서브쿼리 방식] 부분 조회 (첫 페이지) (112 ms)
부분 조회 (중간 페이지)  
  √ [선정: 서브쿼리 방식] 부분 조회 (중간 페이지) (355 ms)
부분 조회 (마지막 페이지)  
  √ [선정: 서브쿼리 방식] 부분 조회 (마지막 페이지) (246 ms)
검색어 검색  
  √ [선정: 조인 방식] 검색어 검색 (전체 조회) (2229 ms)
  √ [선정: 조인 방식] 검색어 검색 (부분 조회) (1792 ms)
특정 카테고리 식별자 검색  
  √ [선정: 조인 방식] 특정 카테고리 식별자 검색 (전체 조회) (169 ms)
  √ [선정: 조인 방식] 특정 카테고리 식별자 검색 (부분 조회) (162 ms)
인기순 정렬  
  √ [선정: 조인 방식] 인기순 정렬 (전체 조회) (2096 ms)
  √ [선정: 조인 방식] 인기순 정렬 (부분 조회) (1741 ms)
다중 조건 검색  
  √ [선정: 조인 방식] 다중 조건 검색 (143 ms)
```
  </td>
  <td>

```
전체 조회  
  √ [선정: 조인 방식] 전체 조회 (905 ms)
부분 조회 (첫 페이지)  
  √ [선정: 서브쿼리 방식] 부분 조회 (첫 페이지) (56 ms)
부분 조회 (중간 페이지)  
  √ [선정: 서브쿼리 방식] 부분 조회 (중간 페이지) (58 ms)
부분 조회 (마지막 페이지)  
  √ [선정: 서브쿼리 방식] 부분 조회 (마지막 페이지) (48 ms)
검색어 검색  
  √ [선정: 조인 방식] 검색어 검색 (전체 조회) (82 ms)
  √ [선정: 조인 방식] 검색어 검색 (부분 조회) (47 ms)
특정 카테고리 식별자 검색  
  √ [선정: 조인 방식] 특정 카테고리 식별자 검색 (전체 조회) (43 ms)
  √ [선정: 조인 방식] 특정 카테고리 식별자 검색 (부분 조회) (32 ms)
인기순 정렬  
  √ [선정: 조인 방식] 인기순 정렬 (전체 조회) (76 ms)
  √ [선정: 조인 방식] 인기순 정렬 (부분 조회) (44 ms)
다중 조건 검색  
  √ [선정: 조인 방식] 다중 조건 검색 (32 ms)
```
  </td>
</tr>
</table>

## 결론

기존에 사용된 뷰는, 불필요한 레코드를 조회하고 있었습니다. 회원 증가. 정확히 promotion_users 테이블의 레코드가 많아질 수록 처리 시간이 느려졌습니다.

뷰를 유지한 채 DISTINCT 키워드를 사용한 1번 방식은, promotion_categories 테이블에 연관된 해결 방식으로, 본질을 해결할 수 없었습니다.

뷰를 인라인 뷰 서브쿼리로 대체한 2번 방식으로, 문제 해결을 기대해보았습니다.

하지만 기존에 사용된 좋아요 수를 집계하는 작업 때문에, 2번 방식의 전 후를 비교하기 어려웠습니다.

좋아요 수를 호출마다 집계하지 않도록, 집계 데이터를 추가한 3번 방식을 적용한 뒤, 2번 방식의 전 후를 비교하였고, 문제가 해결됨을 확인하였습니다.