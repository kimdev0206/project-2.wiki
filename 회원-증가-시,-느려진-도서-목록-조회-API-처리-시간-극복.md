## 1. 중복된 레코드에 DISTINCT 키워드를 사용합니다.

pu.promotion_id 가 1인 레코드는 pu.user_id 가 NULL 입니다. promotions (p) 와 promotion_users (pu) 테이블 간에 LEFT JOIN 을 사용하여, 회원 수만큼의 중복된 레코드가 조회됩니다.

활성화된 프로모션의 매핑 데이터가 모두 필요하므로, LEFT JOIN 을 수정할 수 없습니다. 따라서 중복된 레코드에 DISTINCT 키워드를 사용합니다.

### 코드

```sql
CREATE VIEW active_promotions AS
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

### [1000개 도서 - 1000명 회원] 도서 목록 조회 테스트 코드 결과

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

promotion_users 테이블로부터 회원 수만큼의 레코드 조회가 해결되어도,

promotion_categories 테이블로부터 회원 수만큼의 레코드 조회는 해결되지 않아, 회원 수가 더욱 많아졌을 때 다시 문제가 발생합니다.

### [1000개 도서 - 5000명 회원] 도서 목록 조회 테스트 코드 결과

<table>
<tr>
  <th>1번 방식 전</th>
  <th>1번 방식 후</th>
</tr>
<tr>
  <td>

```
  전체 조회  
  √ [선정: 조인 방식] 전체 조회 (47996 ms)
부분 조회 (첫 페이지)  
  √ [선정: 서브쿼리 방식] 부분 조회 (첫 페이지) (1710 ms)
부분 조회 (중간 페이지)    
  √ [선정: 서브쿼리 방식] 부분 조회 (중간 페이지) (1325 ms)
부분 조회 (마지막 페이지)    
  √ [선정: 서브쿼리 방식] 부분 조회 (마지막 페이지) (1368 ms)
검색어 검색      
  √ [선정: 조인 방식] 검색어 검색 (전체 조회) (59577 ms)
  √ [선정: 조인 방식] 검색어 검색 (부분 조회) (50645 ms)
특정 카테고리 식별자 검색      
  √ [선정: 조인 방식] 특정 카테고리 식별자 검색 (전체 조회) (17808 ms)
  √ [선정: 조인 방식] 특정 카테고리 식별자 검색 (부분 조회) (16657 ms)
인기순 정렬      
  √ [선정: 조인 방식] 인기순 정렬 (전체 조회) (42719 ms)
  √ [선정: 조인 방식] 인기순 정렬 (부분 조회) (49281 ms)
다중 조건 검색      
  √ [선정: 조인 방식] 다중 조건 검색 (735 ms)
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

1번 방식에서 promotion_users 테이블은 회원 수만큼의 레코드 조회가 문제였고, 해당 레코드는 중복이 존재했습니다.

온전히 해결되지 못한 것은, promotion_categories 테이블도 회원 수만큼의 레코드 조회가 문제이며, promotion_users 테이블과 다른 점은 중복이 존재하지 않습니다. 

그러면 user_id 와 일치한 조건을 추가하기 위해, 동적 파라미터를 사용해야합니다. 여기서 기존에 사용된 뷰는 동적 파라미터를 사용할 수 없습니다.

때문에 user_id 가 존재하는 promotion_id 는 회원 수만큼 레코드를 뷰에서 조회 한뒤, 주 쿼리에서 특정 user_id 와 일치한 조건을 적용했습니다.

뷰에서 회원 수만큼 레코드를 조회 하는 작업에서 처리 시간을 저하시키므로, 사용 형태는 비슷하면서 동적 파라미터도 사용할 수 있는 인라인 뷰 서브쿼리를 사용합니다.

### 코드

<table>
<tr>
  <th>조인 방식</th>
  <th>서브 쿼리 방식</th>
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
LEFT JOIN (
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
) AS ap
  ON b.category_id = ap.category_id
  OR ap.user_id = ?;
```
  </td>
  <td>

```sql
SELECT
  ...
  (SELECT 
    CONVERT(ROUND(b.price - b.price * sub.discountRate), SIGNED)
  FROM 
    (
      SELECT 
        MAX(p.discount_rate) AS discountRate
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
        (b.category_id = pc.category_id OR pu.user_id = ?)
        AND (p.start_at IS NULL OR NOW() BETWEEN p.start_at AND p.end_at)
    ) AS sub
  ) AS discountedPrice,  
  (
    SELECT 
      sub.discountRate
    FROM 
      (
        SELECT 
          MAX(p.discount_rate) AS discountRate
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
          (b.category_id = pc.category_id OR pu.user_id = ?)
          AND (p.start_at IS NULL OR NOW() BETWEEN p.start_at AND p.end_at)
      ) AS sub
  )AS discountRate
FROM
  books AS b;
```
  </td>
</tr>
</table>

### [1000개 도서 - 5000명 회원] 도서 목록 조회 테스트 코드 결과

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

개선되지 않음을 확인할 수 있습니다.

...

<br/>

2번 방식이 적용된 테스트 코드는, 실제 배포 환경에서 동작되는 처리 시간보다 느림이 확인됩니다. 

테스트 코드에서 재연한 환경은, 도서 마다 좋아요 수가 등록된 회원 수와 동일하다는 것입니다. 이는 배포 환경과 차이가 있습니다.

즉 배포 환경에서 좋아요 수가 증가하면, 도서 목록 조회 쿼리 처리 시간도 느려질 가능성이 있습니다.

이를 대비해서, 좋아요 수를 최적화 할 수 있는 방안이 필요합니다.