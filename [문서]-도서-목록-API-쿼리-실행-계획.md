## 배경

베스트 셀러 데이터를 위해 필터링 된 도서 목록 API 쿼리를 비교 분석합니다. 주요 비교 대상 칼럼은 `discountedPrice (할인가)` 와 `discountRate (할인율)` 입니다.

```
/api/books/authorized?isBest=true&page=1&limit=10
```

## 잠정적 결론

조인 방식이 좋은 성능을 기대할 수 있습니다. 테이블에 대한 접근 방식이 스칼라 서브쿼리 방식은 ALL 이지만, 조인 방식은 index 이기 때문입니다.

하지만 실제 처리 시간은 스칼라 서브 쿼리 방식 (`10 row(s) fetched - 0.011s`) 이 조인 방식 (`10 row(s) fetched - 0.917s`) 보다 나은 성능을 보여줍니다. 따라서 스칼라 서브 쿼리 방식을 선택하였습니다.

## 사전 작업

주 쿼리 가독성을 위해 promotions 와 연관된 테이블은 뷰를 사용합니다.

```sql
CREATE VIEW active_promotions AS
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
  (p.start_at IS NULL OR NOW() BETWEEN p.start_at AND p.end_at);
```

## 스칼라 서브쿼리 방식

### 쿼리

```sql
EXPLAIN SELECT  
  CONVERT(ROUND(b.price - b.price * (
    SELECT
      MAX(ap.discount_rate)
    FROM
      active_promotions AS ap
    WHERE
      (
        ap.user_id = 1
        OR b.category_id = ap.category_id
      )
  )), SIGNED) AS discountedPrice,
  (
    SELECT
      MAX(ap.discount_rate)
    FROM
      active_promotions AS ap
    WHERE
      (
        ap.user_id = 1
        OR b.category_id = ap.category_id
      )
  ) AS discountRate
FROM
  books AS b
  ORDER BY    
    b.pub_date DESC
LIMIT 10 OFFSET 0;
```

### 쿼리 실행 계획

```txt
id|select_type       |table|partitions|type|possible_keys|key    |key_len|ref           |rows|filtered|Extra                   |
--+------------------+-----+----------+----+-------------+-------+-------+--------------+----+--------+------------------------+
 1|PRIMARY           |b    |          |ALL |             |       |       |              | 600|   100.0|Using filesort          |
 3|DEPENDENT SUBQUERY|p    |          |ALL |             |       |       |              |   2|    75.0|Using where             |
 3|DEPENDENT SUBQUERY|pu   |          |ref |PRIMARY      |PRIMARY|4      |project-2.p.id|   7|   100.0|Using index             |
 3|DEPENDENT SUBQUERY|pc   |          |ref |PRIMARY      |PRIMARY|4      |project-2.p.id| 334|   100.0|Using where; Using index|
 2|DEPENDENT SUBQUERY|p    |          |ALL |             |       |       |              |   2|    75.0|Using where             |
 2|DEPENDENT SUBQUERY|pu   |          |ref |PRIMARY      |PRIMARY|4      |project-2.p.id|   7|   100.0|Using index             |
 2|DEPENDENT SUBQUERY|pc   |          |ref |PRIMARY      |PRIMARY|4      |project-2.p.id| 334|   100.0|Using where; Using index|
```

## 조인 방식

### 쿼리

```sql
EXPLAIN SELECT
	CONVERT(ROUND(b.price - b.price * MAX(ap.discount_rate)), SIGNED) AS discountedPrice,  
  (
    SELECT
      MAX(ap.discount_rate)
    FROM
      active_promotions AS ap
    WHERE
      (
        ap.user_id = 1
        OR b.category_id = ap.category_id
      )
  ) AS discountRate  
FROM
  books AS b
JOIN
  categories AS c 
  ON c.id = b.category_id
LEFT JOIN
  active_promotions AS ap 
  ON (ap.user_id = 1 OR b.category_id = ap.category_id)
GROUP BY
  b.id
ORDER BY
  b.pub_date DESC
LIMIT 10 OFFSET 0;
```

### 쿼리 실행 계획

```txt
id|select_type       |table|partitions|type |possible_keys       |key         |key_len|ref           |rows|filtered|Extra                                       |
--+------------------+-----+----------+-----+--------------------+------------+-------+--------------+----+--------+--------------------------------------------+
 1|PRIMARY           |c    |          |index|PRIMARY             |PRIMARY     |4      |              |   3|   100.0|Using index; Using temporary; Using filesort|
 1|PRIMARY           |b    |          |ref  |PRIMARY,books_ibfk_1|books_ibfk_1|4      |project-2.c.id| 200|   100.0|                                            |
 1|PRIMARY           |p    |          |ALL  |                    |            |       |              |   2|   100.0|Using where                                 |
 1|PRIMARY           |pu   |          |ref  |PRIMARY             |PRIMARY     |4      |project-2.p.id|   7|   100.0|Using index                                 |
 1|PRIMARY           |pc   |          |ref  |PRIMARY             |PRIMARY     |4      |project-2.p.id| 334|   100.0|Using where; Using index                    |
 2|DEPENDENT SUBQUERY|p    |          |ALL  |                    |            |       |              |   2|    75.0|Using where                                 |
 2|DEPENDENT SUBQUERY|pu   |          |ref  |PRIMARY             |PRIMARY     |4      |project-2.p.id|   7|   100.0|Using index                                 |
 2|DEPENDENT SUBQUERY|pc   |          |ref  |PRIMARY             |PRIMARY     |4      |project-2.p.id| 334|   100.0|Using where; Using index                    |
```