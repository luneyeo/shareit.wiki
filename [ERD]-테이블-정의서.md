## users
- 테이블명 : users
- 테이블 설명 : 유저 데이터가 있는 테이블

key | value 타입 | Null 허용 | 설명
-- | -- | -- | --
id | Uuid | N | 고유 아이디
email | Text | N | 유저 아이디
nickname | Text | N | 닉네임
profileImage_url | Text | N | 프로필 이미지 url
created_at | Timestamp | N | 생성일자


## groups
- 테이블명 : groups
- 테이블 설명 : 그룹 데이터가 있는 테이블


key | value 타입 | Null 허용 | 설명
-- | -- | -- | --
id | Uuid | N | 그룹 아이디
name | Text | N | 그룹명
ownerId | Uuid | N | 그룹 생성자 아이디
invite_code | Text | N | 그룹 입장 코드
memberCount | Integer | N | 멤버 수
productCount | Integer | N | 상품 수
created_at | Timestamp | N | 생성일자


## group_members
- 테이블명 : group_members
- 테이블 설명 : 그룹의 멤버 데이터가 있는 테이블

key | value 타입 | Null 허용 | 설명
-- | -- | -- | --
id | Uuid | N | PK
group_id | Uuid | N | 그룹 아이디
user_id | Uuid | N | 멤버 아이디
role | Text | N | 역할(owner / member)
joined_at | Timestamp | N | 생성일자

## products
- 테이블명 : products
- 테이블 설명 : 상품 데이터가 있는 테이블

key | value 타입 | Null 허용 | 설명
-- | -- | -- | --
id | Uuid | N | 상품 아이디
brandName | Text | Y | 브랜드 이름
prdName | Text | N | 상품 이름
price | Integer | Y | 상품 가격
description | Text | Y | 설명
imageUrl | Text | Y | 상품 이미지 url
tag | Text | Y | 태그
category | Text | N | 카테고리
userId | Uuid | N | 유저 아이디
groupId | Uuid | N | 공유되는 그룹 아이디
nickname | Text | N | 유저 닉네임(추천인)
store | Text | Y | 구매처
nextCursor | Text | N | 복합 인덱스
created_at | Timestamp | N | 생성일자

