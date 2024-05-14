## 배경

쿼리가 적절히 사용되는지 비교 분석합니다. 비교 대상이 되는 칼럼은 `discountedPrice (할인가)`, `likes (좋아요 수)`, `liked(좋아요 여부)` 입니다. 

## 결론

두 방식 모두 promotions 테이블을 ALL 접근 방식을 사용합니다. 레코드가 많다면 비용이 높아질 것 입니다. (현재 레코드 2개)

promotion_users 와 promotion_categories 테이블은 ref 접근 방식을 사용하여 적절한 인덱스를 사용합니다. 이때 JOIN 방식은 promotion_users 테이블은 eq_ref 접근 방식을 사용하여 ref 나 ALL 접근 방식 보다 효율적으로 조회하고 있습니다.

## 사전 작업

주 쿼리 가독성을 위해 `discountedPrice (할인가)` 와 연관된 테이블은 뷰를 사용합니다.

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
  ) AS discountRate,
  (
    SELECT
      COUNT(*)
    FROM
      likes
    WHERE
      liked_book_id = b.id
  ) AS likes,
  (
    SELECT EXISTS (
      SELECT
        *
      FROM
        likes
      WHERE
        user_id = 1
        AND liked_book_id = b.id
    )
  ) AS liked
FROM
  categories AS c
JOIN
  books AS b
  ON c.id = b.category_id
WHERE
  b.id = 643;
```

### 쿼리 실행 계획

```txt
id|select_type       |table|partitions|type |possible_keys       |key         |key_len|ref           |rows|filtered|Extra                         |
--+------------------+-----+----------+-----+--------------------+------------+-------+--------------+----+--------+------------------------------+
 1|PRIMARY           |b    |          |const|PRIMARY,books_ibfk_1|PRIMARY     |4      |const         |   1|   100.0|                              |
 1|PRIMARY           |c    |          |const|PRIMARY             |PRIMARY     |4      |const         |   1|   100.0|Using index                   |
 6|DEPENDENT SUBQUERY|     |          |     |                    |            |       |              |    |        |no matching row in const table|
 4|DEPENDENT SUBQUERY|likes|          |ref  |PRIMARY,likes_ibfk_2|likes_ibfk_2|4      |const         |   1|   100.0|Using index                   |
 3|DEPENDENT SUBQUERY|p    |          |ALL  |                    |            |       |              |   2|    75.0|Using where                   |
 3|DEPENDENT SUBQUERY|pu   |          |ref  |PRIMARY             |PRIMARY     |4      |project-2.p.id|   7|   100.0|Using index                   |
 3|DEPENDENT SUBQUERY|pc   |          |ref  |PRIMARY             |PRIMARY     |4      |project-2.p.id| 334|   100.0|Using where; Using index      |
 2|DEPENDENT SUBQUERY|p    |          |ALL  |                    |            |       |              |   2|    75.0|Using where                   |
 2|DEPENDENT SUBQUERY|pu   |          |ref  |PRIMARY             |PRIMARY     |4      |project-2.p.id|   7|   100.0|Using index                   |
 2|DEPENDENT SUBQUERY|pc   |          |ref  |PRIMARY             |PRIMARY     |4      |project-2.p.id| 334|   100.0|Using where; Using index      |
```

## JOIN 방식

### 쿼리

```sql
EXPLAIN SELECT    
  CONVERT(ROUND(b.price - b.price * MAX(p.discount_rate)), SIGNED) AS discountedPrice,
  MAX(p.discount_rate) AS discountRate,    
  (
    SELECT 
      COUNT(*) 
    FROM 
      likes 
    WHERE 
      liked_book_id = b.id
  ) AS likes,
  (
    SELECT EXISTS (
      SELECT
        *
      FROM 
        likes 
      WHERE 
        user_id = 1 
        AND liked_book_id = b.id
    )
  ) AS liked    
FROM
  books AS b
JOIN
  categories AS c 
  ON c.id = b.category_id
LEFT JOIN
  promotions AS p 
  ON (p.start_at IS NULL OR NOW() BETWEEN p.start_at AND p.end_at)
LEFT JOIN
  promotion_users AS pu 
  ON p.id = pu.promotion_id 
  AND pu.user_id = 1
LEFT JOIN
  promotion_categories AS pc 
  ON p.id = pc.promotion_id 
  AND b.category_id = pc.category_id
WHERE
  b.id = 643
GROUP BY
  b.id;
```

### 쿼리 실행 계획

```txt
id|select_type       |table|partitions|type  |possible_keys       |key         |key_len|ref                 |rows|filtered|Extra                         |
--+------------------+-----+----------+------+--------------------+------------+-------+--------------------+----+--------+------------------------------+
 1|PRIMARY           |b    |          |const |PRIMARY,books_ibfk_1|PRIMARY     |4      |const               |   1|   100.0|                              |
 1|PRIMARY           |c    |          |const |PRIMARY             |PRIMARY     |4      |const               |   1|   100.0|Using index                   |
 1|PRIMARY           |p    |          |ALL   |                    |            |       |                    |   2|   100.0|Using where                   |
 1|PRIMARY           |pu   |          |eq_ref|PRIMARY,user_id     |PRIMARY     |8      |project-2.p.id,const|   1|   100.0|Using index                   |
 1|PRIMARY           |pc   |          |ref   |PRIMARY,category_id |category_id |8      |const,project-2.p.id| 334|   100.0|Using where; Using index      |
 4|DEPENDENT SUBQUERY|     |          |      |                    |            |       |                    |    |        |no matching row in const table|
 2|DEPENDENT SUBQUERY|likes|          |ref   |PRIMARY,likes_ibfk_2|likes_ibfk_2|4      |const               |   1|   100.0|Using index                   |
```