## 배경

주문 API 에 대한 내용입니다. 주문 API 는 orders 테이블 외에도 cart_books 에 쓰기 작업을 합니다. 

먼저 ERD 를 확인하시면, 우측 상단 cart_books.id 와 같이 단일키를 사용하고 있습니다.

![project-2-cart-books](https://github.com/yongki150/project-2-repo/assets/53007747/7c63ed30-bf2a-4ec8-810b-6e56c5c038a2)

또한 API 사용자의 화면 단에는 주문 API 버튼 활성화에 앞서, 장바구니 선택 도서 API 를 사전에 조회해서 다음과 같은 값을 알고 있습니다.

```json
{
    "data": [
        {
            "cartBookID": 1,
            "bookID": 2,
            "count": 5
        },
        {
            "cartBookID": 2,
            "bookID": 3,
            "count": 10
        }
    ]
}
```

<br/>

두 가지 고민이 발생합니다. API 개발자의 I/O 작업을 추가 시키고, API 사용자의 요청값 세팅 작업을 줄일 것인가 (이하 상황 A). 또는 API 개발자의 I/O 작업을 추가 시키지 않고, API 사용자의 요청값 세팅 작업을 추가할 것 인가 (이하 상황 B) 입니다.

<table>
<tr>
<th>상황 A</th>
<th>상황 B</th>
</tr>

<tr>
<td>

요청값은 다음과 같습니다.
```json
{
    "cartBookIDs": [1, 2]    
}
```
</td>

<td>

요청값은 다음과 같습니다.
```json
{
    "books": [
        {            
            "cartBookID": 1,
            "bookID": 2,
            "count": 3
        },
        {
            "cartBookID": 2,
            "bookID": 3,
            "count": 5
        }
    ],
}
```
</td>
</tr>

<tr>
<td>

서비스 로직은 다음과 같습니다.
```js
try {
  ...
  const { insertId: orderID } = await ordersRepository.insertOrder(conn, param);
  param.orderID = orderID;

  const books = await cartBooksRepository.selectCartBooks(conn, param);
  param.books = books;
  /*
   insertOrderedBooks 내부에서 다음과 같은 values 를 필요로 합니다.

   const values = [
     param.books.map((book) => [param.orderID, book.bookID, book.count]),
   ];
  */
  await ordersRepository.insertOrderedBooks(conn, param),

  param.bookIDs = param.books.map((book) => book.bookID);
  await cartBooksRepository.deleteCartBooks(conn, param),
  ...
}
```
</td>

<td>

서비스 로직은 다음과 같습니다.
```js
try {
  ...
  const { insertId: orderID } = await ordersRepository.insertOrder(conn, param);
  param.orderID = orderID;

  /*
   insertOrderedBooks 내부에서 다음과 같은 values 를 필요로 합니다.

   const values = [
     param.books.map((book) => [param.orderID, book.bookID, book.count]),
   ];
  */
  await ordersRepository.insertOrderedBooks(conn, param),

  param.bookIDs = param.books.map((book) => book.bookID);
  await cartBooksRepository.deleteCartBooks(conn, param),
  ...
}
```
</td>
</tr>
</table>

## 결론

상황 B 를 선택합니다. 요청값 세팅은 어느 상황에서든 필요합니다. 이로써 상황 B 와 같이 추가 요청값 세팅 작업은 비용이라 생각되지 않습니다. 반면에 I/O 작업은 처리 시간에 영향을 줌으로 비용이 맞습니다. 

상황 B 선택에 더해서 cart_books.book_id 와 cart_books.user_id 를 복합키로 사용하면, 요청값 세팅 작업도 줄일 수 있습니다.

```json
{
    "books": [
        {            
            "bookID": 2,
            "count": 3
        },
        {
            "bookID": 3,
            "count": 5
        }
    ],
}
```