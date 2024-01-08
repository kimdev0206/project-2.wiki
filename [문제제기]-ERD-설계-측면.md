## 1. 칼럼이 고유하다고 UNIQUE 키를 설정해야하는가

### 배경

강사님은 users.email 칼럼이 고유해서 UNIQUE 키를 설정하셨습니다.

고유성을 보장하는 의견에는 동의합니다. 하지만 users.email 칼럼을 기준으로 정렬하는 상황이 없다면, 불필요한 인덱스 테이블을 만듭니다.

### 추정

고유성만 보장하기 위해서는 쓰기 작업에 앞서 읽기 작업을 통해 유무 여부를 확인할 때, WHERE 조건을 추가하면 됩니다. 

예로 회원가입에 앞서 회원유무 여부를 조회할 때, users.email 을 WHERE 조건에 추가합니다.

## 2. 수정 작업이 없을 테이블인데, 정규화를 해야하는가

### 배경

다음은 강사님이 설게한 ERD 입니다. orders(주문)과 books(도서) 테이블은 M:N 관계라서, 매핑 테이블 ordered_books(주문이 확정된 도서) 을 만들어주었습니다. 

![project-2-erd](https://github.com/yongki150/project-2-repo/assets/53007747/4542a8f0-b123-4da9-90ae-1dab6f712be6)

하지만 쇼핑몰을 이용해보면 주문 이후에는 주문 대상의 상태를 바꿀 수 없습니다. 즉, 주문한 도서의 수량을 늘리거나 도서를 교체할 수 없습니다. 주문 취소 후 재주문을 해야합니다. 

### 추정

이러한 상황에서 ordered_books 테이블로 정규화하지 않아도 됩니다. 

ordered_books 테이블에서 관리하는 book_id 와 count 칼럼을 orders 테이블에서 books 라는 칼럼에서 JSON 문자열 타입으로 관리해도 충분합니다. 

이로써, 주문 취소 대상을 조회하는 상황에서 JOIN 을 타지 않습니다.

![project-2-orders-erd](https://github.com/yongki150/project-2-repo/assets/53007747/1b39024c-6ba5-4a54-9d94-969b4f67e50f)

## 3. VARCHAR vs TEXT

### 배경

강사님은 books.detail과 books.summary 칼럼의 타입을 TEXT로 지정하였습니다.

VARCHAR 와 TEXT 의 선택 기준은 칼럼이 8,100 Bytes 를 초과하는 지 여부 입니다. 최근 구입한 서적을 찾아보니, 책 소개글 (books.summary이라 판단) 은 1,411 Bytes 였습니다. books.summary 보다 긴 books.detail 도 2-3배 정도 길이라고 추정합니다.

TEXT 타입 설정 시, 칼럼의 읽기/쓰기 작업마다 필요한 만큼 메모리 할당 및 해제 비용이 더해집니다. 반대로 VARCHAR 타입 설정 시, 메모리 버퍼를 활용할 수 있어서 메모리-디스크 간의 I/O 를 줄일 수 있습니다. 메모리 버퍼는 처음 할당되면, 재사용이 가능하기 때문입니다.

### 추정

DBMS 로 향하는 모든 읽기 작업에서 books 테이블은 큰 비중을 차지 하고 있습니다. 때문에 TEXT 타입 설정은 최소화해야 합니다.

### 참고문헌

> https://medium.com/daangn/varchar-vs-text-230a718a22a1