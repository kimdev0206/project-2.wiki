## 배경

서브쿼리가 적절히 사용되는 지 상대적으로 비교해봅니다. 

서브쿼리로 도출되는 데이터는 `discountedPrice (할인가)`, `likes (좋아요 수)`, `liked(좋아요 여부)` 입니다. 

- `discountedPrice (할인가)` 는 서브쿼리의 결과가 다양한 값으로 변하는 경우 입니다.
- `likes (좋아요 수)` 는 서브쿼리 결과가 자주 변경되는 경우 입니다.

## (사용중) 스칼라 서브쿼리

### 쿼리

위에서 소개한 `discountedPrice (할인가)`, `likes (좋아요 수)` 데이터 특성 상, 스칼라 서브쿼리의 캐싱을 잘 사용하지 못하고 있습니다.

```sql
EXPLAIN SELECT
  b.id,
  b.title,
  c.id AS categoryID,
  c.category,
  b.img_id AS imgID,
  b.form,
  b.isbn,
  b.summary,
  b.detail,
  b.author,
  b.pages,
  b.contents,
  b.price,
  CONVERT(ROUND(b.price - b.price * (
    SELECT	
      MAX(p.discount_rate) AS discountRate
    FROM
      promotions AS p
    JOIN
      applied_promotions AS ap
      ON p.id = ap.promotion_id
    WHERE
      (
        p.start_at IS NULL
        OR 
        NOW() BETWEEN p.start_at AND p.end_at
      )
      AND user_id = 1
      AND book_id = 643
  )), SIGNED) AS discountedPrice,
  b.count,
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
  ) AS liked,
  b.pub_date AS pubDate
FROM
  categories AS c
JOIN
  books AS b
  ON c.id = b.category_id
WHERE
  b.id = 643;
```

### 쿼리 실행 계획

모든 테이블에 대해 const 접근을 사용하여 쿼리를 실행합니다. 이는 주 테이블 및 조인 된 테이블의 모든 행이 바로 사용 가능하고 추가적인 필터링이나 정렬이 필요하지 않음을 의미합니다. 

즉, 해당 테이블의 인덱스가 잘 설정되어 있고 최적화되어 있음을 나타냅니다.

```txt
id|select_type       |table|partitions|type  |possible_keys          |key         |key_len|ref                       |rows|filtered|Extra                         |
--+------------------+-----+----------+------+-----------------------+------------+-------+--------------------------+----+--------+------------------------------+
 1|PRIMARY           |b    |          |const |PRIMARY,books_ibfk_1   |PRIMARY     |4      |const                     |   1|   100.0|                              |
 1|PRIMARY           |c    |          |const |PRIMARY                |PRIMARY     |4      |const                     |   1|   100.0|                              |
 5|DEPENDENT SUBQUERY|     |          |      |                       |            |       |                          |    |        |no matching row in const table|
 3|DEPENDENT SUBQUERY|likes|          |ref   |PRIMARY,likes_ibfk_2   |likes_ibfk_2|4      |const                     |   1|   100.0|Using index                   |
 2|SUBQUERY          |p    |          |ALL   |PRIMARY                |            |       |                          |   2|    75.0|Using where                   |
 2|SUBQUERY          |ap   |          |eq_ref|PRIMARY,user_id,book_id|PRIMARY     |12     |project-2.p.id,const,const|   1|   100.0|Using index                   |
```

## 인라인 뷰

### 쿼리

```sql
EXPLAIN SELECT
  b.id,
  b.title,
  c.id AS categoryID,
  c.category,
  b.img_id AS imgID,
  b.form,
  b.isbn,
  b.summary,
  b.detail,
  b.author,
  b.pages,
  b.contents,
  b.price,
  CONVERT(ROUND(b.price - b.price * maxDiscountRate.discountRate), SIGNED) AS discountedPrice,
  b.count,
  IFNULL(bookLikes.likes, 0) AS likes,
  IFNULL(bookLiked.userLiked, 0) AS liked,
  b.pub_date AS pubDate
FROM
  categories AS c
JOIN
  books AS b
  ON c.id = b.category_id
LEFT JOIN (
  SELECT
    book_id,
    MAX(discount_rate) AS discountRate
  FROM
    promotions AS p
  JOIN
    applied_promotions AS ap 
    ON p.id = ap.promotion_id
  WHERE
    (p.start_at IS NULL OR NOW() BETWEEN p.start_at AND p.end_at)
    AND user_id = 1
  GROUP BY
    book_id
) AS maxDiscountRate 
  ON b.id = maxDiscountRate.book_id
LEFT JOIN (
  SELECT
    liked_book_id,
    COUNT(*) AS likes
  FROM
    likes
  GROUP BY
    liked_book_id
) AS bookLikes 
  ON b.id = bookLikes.liked_book_id
LEFT JOIN (
  SELECT
    liked_book_id,
    1 AS userLiked
  FROM
    likes
  WHERE
    user_id = 1
) AS bookLiked 
  ON b.id = bookLiked.liked_book_id
WHERE
  b.id = 643;
```

### 쿼리 실행 계획

- 각 서브쿼리와 주 쿼리가 Derived Table을 사용하여 데이터를 검색합니다. 이러한 Derived Table은 주 쿼리의 결과를 기반으로 생성되며 일반적으로 임시 테이블에 저장됩니다. 따라서 성능에 부정적인 영향을 줄 수 있습니다. 

- 또한 Using temporary 및 Using join buffer (hash join)과 같은 Extra 정보는 추가 작업이 필요하고 임시 저장소를 사용하고 있음을 나타냅니다. 이는 쿼리의 실행 속도를 느리게 만들 수 있습니다.

```txt
id|select_type|table     |partitions|type |possible_keys          |key         |key_len|ref        |rows|filtered|Extra                                     |
--+-----------+----------+----------+-----+-----------------------+------------+-------+-----------+----+--------+------------------------------------------+
 1|PRIMARY    |b         |          |const|PRIMARY,books_ibfk_1   |PRIMARY     |4      |const      |   1|   100.0|                                          |
 1|PRIMARY    |c         |          |const|PRIMARY                |PRIMARY     |4      |const      |   1|   100.0|                                          |
 1|PRIMARY    |<derived2>|          |ref  |<auto_key0>            |<auto_key0> |4      |const      |  10|   100.0|                                          |
 1|PRIMARY    |<derived3>|          |ref  |<auto_key0>            |<auto_key0> |4      |const      |   1|   100.0|                                          |
 1|PRIMARY    |likes     |          |const|PRIMARY,likes_ibfk_2   |PRIMARY     |8      |const,const|   1|   100.0|Using index                               |
 3|DERIVED    |likes     |          |index|PRIMARY,likes_ibfk_2   |likes_ibfk_2|4      |           |   2|   100.0|Using index                               |
 2|DERIVED    |ap        |          |ref  |PRIMARY,user_id,book_id|user_id     |4      |const      |1334|   100.0|Using index; Using temporary              |
 2|DERIVED    |p         |          |ALL  |PRIMARY                |            |       |           |   2|    50.0|Using where; Using join buffer (hash join)|
```