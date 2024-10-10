<html>
<body>
<!--StartFragment--><h5>User</h3>
<p>사용자 정보를 저장하는 테이블</p>

필드 | 타입 | 설명
-- | -- | --
id | String(PK) | 아이디
address_id | String(FK) | 주소 id
nickname | String | 별명
password | String | 비밀번호
name | String | 이름
email | String(UK) | 유저의 이메일
phoneNumber | String | 핸드폰 번호
createdAt | DateTime | 계정 생성 시각
updatedAt | DateTime | 계정 정보 수정 시각
lastLoginDate | DateTime | 마지막 로그인 시각
deletedAt | DateTime | 계정 삭제 시각

<html>
<body>
<!--StartFragment--><h5>Address</h3>

필드 | 타입 | 설명
-- | -- | --
user_id | int(FK) | 사용자 id
streetAddress | String | 도로명 주소
detailAddress | String | 상세 주소
postCode | String | 우편 번호
updatedAt | DateTime | 주소 정보 수정 시각


<html>
<body>
<!--StartFragment--><h5>Product</h3>
<p>상품 정보를 담는 테이블</p>

필드 | 타입 | 설명
-- | -- | --
product_name | String (PK) | 상품 이름
category | String(FK) | 카테고리
price | int | 상품 가격
product_status | Enum | 판매가능, 판매불가, 재고없음
availableQuantity | int | 판매 가능 개수
registeredAt | DateTime | 상품 등록 시각
updatedAt | DateTime | 상품 정보 수정 시각
soldAt | DateTime | 상품 판매 시각
description | String | 상품 설명

<html>
<body>
<!--StartFragment--><h5>Category</h3>
<p>상품의 카테고리를 담는 테이블</p>

필드 | 타입 | 설명
-- | -- | --
category_id | String(PK) | 카테고리 id
name | String | 카테고리 이름
createdAt | DateTime | 카테고리 등록 시간
updatedAt | DateTime | 카테고리 수정 시간
parent_id | String(FK) | 부모 자식 카테고리 자기 참조 방식


<html>
<body>
<!--StartFragment--><h5>Cart</h3>
<p>장바구니 테이블</p>

필드 | 타입 | 설명
-- | -- | --
user_id | int(PK) | 사용자 id
name | String | 카테고리 이름
createdAt | DateTime | 장바구니 등록 시간
updatedAt | DateTime | 장바구니 수정 시간
parent_id | String(FK) | 부모 자식 카테고리 자기 참조 방식

<html>
<body>
<!--StartFragment--><h5>CartItem</h3>
<p>장바구니에 담기는 상품들 정보 테이블</p>

필드 | 타입 | 설명
-- | -- | --
cart_id | int(FK) | 장바구니 id
product_id | int(FK) | 상품 id
quantity | int | 수량
price | int | 가격

<html>
<body>
<!--StartFragment--><h5>Orders</h3>
<p>주문 정보를 담는 테이블</p>

필드 | 타입 | 설명
-- | -- | --
user_id | int(FK) | 사용자 id
orderItems | String | 카테고리 이름
createdAt | DateTime | 카테고리 등록 시간
updatedAt | DateTime | 카테고리 수정 시간
parent_id | String(FK) | 부모 자식 카테고리 자기 참조 방식

<html>
<body>
<!--StartFragment--><h5>OrderItems</h3>
<p>하나의 주문에 담기는 상품들 담는 테이블</p>

필드 | 타입 | 설명
-- | -- | --
order_id | int(FK) | 주문 id
product_id | int(FK) | 상품 id
orderPrice | int | 주문 가격
count | int | 개수

<html>
<body>
<!--StartFragment--><h5>Delivery</h3>
<p>배달 정보 담기는 테이블</p>

필드 | 타입 | 설명
-- | -- | --
order_id | int(FK) | 주문 id
address_id | String(FK) | 주소 id
status | Enum | 배달 상태



<!-- notionvc: 7973011d-001a-49e7-96b0-0c494e65c856 --><!--EndFragment-->
</body>
</html>