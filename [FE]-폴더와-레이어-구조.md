# 프로젝트 구조

폴더 구성과 레이어 아키텍처를 설명하는 문서입니다.
코드 작성 규칙은 [`코드 컨벤션`](https://github.com/luneyeo/shareit/wiki/%5BFE%5D-%EC%BD%94%EB%93%9C-%EC%BB%A8%EB%B2%A4%EC%85%98)를 참고하세요.

## 폴더 구조

```
src/
├── app/                # 라우팅 전용
│   ├── (public)/           # 비로그인 접근
│   │   ├── (auth)/             # 인증 (Kakao 로그인)
│   │   └── (landing)/          # 랜딩
│   ├── (private)/          # 로그인 필요
│   │   ├── (tab)/              # 탭 네비게이션 (대시보드·마이페이지)
│   │   └── (action)/           # 상세·폼 등 단일 액션 화면
│   └── api/                # Route Handlers
│
├── views/              # 페이지 조합용 (features·shared를 조합해 한 페이지 구성)
│   ├── auth/
│   ├── landing/
│   ├── dashboard/          # 목록·상세·상품 폼
│   └── mypage/             # 그룹 목록·상세
│
├── features/           # 도메인별 기능 단위 (ui·hooks·api·types)
│   ├── auth/
│   ├── landing/
│   ├── dashboard/          # 그룹·상품 (product-detail, product-form)
│   │   ├── ui/                 # 도메인 UI 컴포넌트
│   │   ├── hooks/              # React Query 훅
│   │   ├── api/
│   │   └── types.ts
│   └── mypage/             # group-list, group-detail
│
└── shared/             # 공통 리소스
    ├── ui/                 # 공통 컴포넌트 (button, dialog, dropdown 등)
    ├── api/                # 도메인 API 함수 (group, product, auth)
    ├── hooks/              # 공통 훅
    ├── lib/                # 외부 라이브러리 래퍼 (supabase)
    ├── store/              # 전역 상태 (Zustand)
    ├── providers/          # 컨텍스트 프로바이더
    ├── constants/          # 상수 (queryKey, category 등)
    ├── utils/              # 유틸 함수
    ├── styles/             # 전역 스타일
    ├── types/              # 전역 타입
    └── assets/             # 폰트·아이콘·로티
```

## 레이어 구조

`app` → `views` → `features` → `shared` 4개 레이어로 구성된 FSD(Feature-Sliced Design) 계열 구조입니다.

| 레이어       | 역할                                                | 대표 폴더                                |
| ------------ | --------------------------------------------------- | ---------------------------------------- |
| **app**      | 라우팅·페이지 진입점. App Router 경로를 정의하고 조립 | `(public)`, `(private)`, `api`           |
| **views**    | 페이지 단위 화면 조합. 여러 feature를 묶어 한 페이지 구성 | `landing`, `auth`, `dashboard`, `mypage` |
| **features** | 도메인별 기능 단위. UI·훅·API·타입을 자체 완결적으로 보유 | `dashboard`, `mypage`, `auth`, `landing` |
| **shared**   | 도메인에 종속되지 않는 전역 공통 자원                | `ui`, `api`, `hooks`, `utils`, `constants` |

- 의존은 위에서 아래로만 흐릅니다. (`app` → `views` → `features` → `shared`, 역참조·순환 금지)
- 데이터 레이어: DB 함수는 `shared/api/<domain>`(동사형, `createGroup`), React Query 훅은 `features/<feature>/hooks`(`useCreateGroup`)에 둡니다.
- feature 내부가 커지면 `product-detail`, `group-list`처럼 하위 슬라이스로 나눠 다시 `ui/hooks/types/apis`로 분리합니다.

## FSD를 선택한 이유

- 기능 단위로 로직을 나누면 관심사 분리가 명확해져 구조가 깔끔하고 확장·유지보수가 쉬워집니다.
- 다만 작은 프로젝트인 만큼 완전한 FSD 대신, Next.js 라우팅은 `app`을 그대로 쓰고 나머지에만 FSD를 적용했습니다.
- 이후 기능이 늘어도 기존 구조 변경 없이 폴더를 확장할 수 있다고 판단해 이 방식을 택했습니다.
