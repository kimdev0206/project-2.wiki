## 배경

다수의 서브 쿼리가 생기다보니 가독성이 좋지 않습니다. 서브 쿼리를 뷰로 정의해서 사용할 수 있지만, 동적 서브 쿼리라서 불가능합니다. 방안을 찾고 있습니다.

## 기존 쿼리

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