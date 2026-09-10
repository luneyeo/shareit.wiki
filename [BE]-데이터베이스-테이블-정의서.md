# 데이터베이스 테이블 정의서

Supabase(PostgreSQL) 기준. 실제 스키마는 `supabase/sql/`의 정책·트리거·뷰·RPC 정의를 근거로 정리했다.
> RPC 선택한 이유 [RPC](https://github.com/luneyeo/shareit/wiki/%5BBE%5D-%ED%8A%B8%EB%A6%AC%EA%B1%B0-%EB%B0%A9%EC%8B%9D-vs-RPC-%EB%B0%A9%EC%8B%9D-%EC%A4%91-RPC%EB%A5%BC-%EC%84%A0%ED%83%9D%ED%95%9C-%EC%9D%B4%EC%9C%A0)

## 공통 규칙

### 컬럼 네이밍
- **DB 컬럼명은 스네이크케이스**다. (`owner_id`, `member_count`, `brand_name` …)
- 앱에서는 도메인 타입으로 **카멜케이스**(`ownerId`, `memberCount`)로 매핑해 쓴다. 매핑은 각 조회 함수(`src/shared/api/**`)에서 처리한다.
- 이 문서는 혼동을 막기 위해 **DB 원본 컬럼명(스네이크케이스)** 을 기준으로 적는다.

### `id` 타입과 text 캐스트
- **`id` 타입은 테이블마다 다르다.**
  - `users.id` : `uuid` — Supabase 인증 테이블(`auth.users`)의 id를 그대로 참조한다. 원래 문자열이라 아래 정밀도 문제가 없다.
  - `groups.id`, `products.id` : `bigint` (자동 증가) — DB 내부에서는 정수로 저장·조회한다.
- **`bigint` id는 클라이언트로 넘길 때 `text`로 캐스트해 반환한다.** (`id::text` — 뷰/RPC/PostgREST select 모두 동일)
  - 이유: `bigint`의 표현 범위는 최대 약 9.2×10^18인데, JSON에는 정수 타입이 없어 JavaScript에서 `number`(IEEE 754 double)로 파싱된다. 이 타입이 정확히 표현 가능한 정수는 **2^53 − 1(약 9×10^15, `Number.MAX_SAFE_INTEGER`)까지**라, 그보다 큰 id는 마지막 자릿수가 조용히 깨질 수 있다.
  - 문자열로 받으면 값 손상 없이 그대로 보존되고, URL 경로 파라미터(`/dashboard/[id]`)로도 바로 쓸 수 있다.
  - 따라서 앱 도메인 타입에서도 이 id들은 `number`가 아니라 **`string`** 이다.

### 보안 (RLS)
- 모든 테이블에 **RLS(Row Level Security)가 활성화**되어 있다. 접근 통제는 "자신이 속한 그룹" 단위가 기본이며, 멤버십 생성·그룹 조회 등 RLS만으로 처리하기 어려운 동작은 `security definer` RPC 함수로 우회 처리한다.
- 정책·트리거·뷰·RPC 상세 정의는 `supabase/sql/` 참고.

### 표기 규칙
- **Key** 열: `PK`(기본키) / `FK`(외래키) / `UQ`(유니크) / `CHECK`(체크 제약).
- **Null** 열: `N`(NOT NULL) / `Y`(NULL 허용).
- 타입은 PostgreSQL 기준으로 적는다. (`timestamptz` = `timestamp with time zone`, `text[]` = 텍스트 배열)

## 관계(ERD) 요약

```
users (uuid)
  ├─ 1:N ─ groups.owner_id           (그룹 생성자)
  ├─ 1:N ─ group_members.user_id     (멤버십)
  └─ 1:N ─ products.user_id          (등록자)

groups (bigint)
  ├─ 1:N ─ group_members.group_id    (ON DELETE CASCADE)
  └─ 1:N ─ products.group_id         (ON DELETE CASCADE)
```

---

## users

유저 데이터 테이블. `auth.users`와 `id`로 1:1 연결된다.

| 컬럼 | 타입 | Key | Null | 설명 |
| -- | -- | -- | -- | -- |
| id | uuid | **PK**, FK→auth.users | N | 고유 아이디 |
| email | text | | Y | 유저 이메일(로그인 아이디) |
| nickname | text | | N | 닉네임. 변경 시 트리거로 `auth.users`의 display_name에 동기화된다 |
| profile_image_url | text | | N | 프로필 이미지 URL |
| created_at | timestamptz | | N | 생성일자 (기본값 `now()`) |

---

## groups

그룹 데이터 테이블.

| 컬럼 | 타입 | Key | Null | 설명 |
| -- | -- | -- | -- | -- |
| id | bigint | **PK** | N | 그룹 아이디 (클라이언트엔 text로 반환) |
| name | text | | N | 그룹명 |
| owner_id | uuid | FK→users.id | N | 그룹 생성자 아이디 |
| invite_code | text | | N | 그룹 입장 코드. 기본값 `generate_invite_code()`로 **자동 생성** |
| member_count | integer | | N | 멤버 수. **트리거로 자동 동기화**(기본값 0) |
| product_count | integer | | N | 상품 수. **트리거로 자동 동기화**(기본값 0) |
| created_at | timestamptz | | N | 생성일자 (기본값 `now()`) |

> `member_count` / `product_count`는 직접 쓰는 값이 아니라 `group_members` / `products` 변화에 맞춰 트리거가 ±1 하는 **파생 컬럼**이다.

---

## group_members

그룹 멤버십 테이블.

| 컬럼 | 타입 | Key | Null | 설명 |
| -- | -- | -- | -- | -- |
| id | bigint | **PK** | N | 멤버십 행 아이디 |
| group_id | bigint | FK→groups.id (CASCADE), UQ† | N | 그룹 아이디 |
| user_id | uuid | FK→users.id, UQ† | N | 멤버 아이디 |
| role | text | CHECK | N | 역할. `CHECK (role IN ('owner','member'))`로 두 값만 허용. 기본값 `'member'` |
| joined_at | timestamptz | | N | 가입일자 (기본값 `now()`) |

> † `UNIQUE (group_id, user_id)` 복합 제약이 있어 한 유저가 같은 그룹에 중복 등록되지 않는다. 입장(`join_group_by_code`)은 `ON CONFLICT DO NOTHING`으로 멱등하게 처리된다.

---

## products

상품 데이터 테이블.

| 컬럼 | 타입 | Key | Null | 설명 |
| -- | -- | -- | -- | -- |
| id | bigint | **PK** | N | 상품 아이디 (클라이언트엔 text로 반환) |
| brand_name | text | | Y | 브랜드 이름 |
| prd_name | text | | N | 상품 이름 |
| price | integer | | Y | 상품 가격 |
| description | text | | Y | 설명 |
| image_url | text[] | | Y | 상품 이미지 URL 목록(배열) |
| tag | text[] | | Y | 태그 목록(배열) |
| category | text | | N | 카테고리 |
| user_id | uuid | FK→users.id | N | 등록한 유저 아이디 |
| group_id | bigint | FK→groups.id (CASCADE) | N | 공유되는 그룹 아이디 |
| store | text | | Y | 구매처 |
| created_at | timestamptz | | N | 생성일자 (기본값 `now()`) |

> **`nickname`, `nextCursor`는 products의 실제 컬럼이 아니다.**
> - `nickname`(추천인) : products에 저장하지 않고, `products_with_recommender` 뷰가 `users`를 조인해 만드는 **파생 값**이다. 조인 실패 시 `null`(화면에선 '알 수 없음' 폴백).
> - `nextCursor` : 테이블 컬럼이 아니라 목록 조회용 **페이지네이션 커서** 개념이다. `(created_at, id)` 기반으로 앱/쿼리에서 계산한다.

---

## (뷰) products_with_recommender

`products`에 등록자(추천인) 닉네임을 조인해 노출하는 뷰. `getProduct`가 이 뷰를 조회한다.

- `products.*` (id·group_id는 text로 캐스트) + `users.nickname`
- `products.user_id → users.id`를 **LEFT JOIN** → 등록자가 없거나 볼 수 없으면 `nickname`은 `null`(화면에선 '알 수 없음' 폴백).
- `security_invoker = on`으로 조회자 권한에서 실행되어 하위 테이블 RLS가 그대로 적용된다.
