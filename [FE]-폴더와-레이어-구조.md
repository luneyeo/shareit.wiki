## 폴더 구조
```
src/
├── app/                          # 라우팅 · 페이지 진입점 (Next.js App Router)
│   ├── (private)/                # 인증 필요 영역
│   │   ├── (action)/             # 상세·생성·수정 등 액션 페이지
│   │   └── (tab)/                # 탭 바 기반 메인 페이지
│   ├── (public)/                 # 비인증
│   │   ├── (auth)/auth/          # 로그인 · 인증
│   │   └── (landing)/            # 랜딩
│   └── api/auth/                 # Route Handler (인증)
│
├── views/                        # 페이지 단위 화면 조합
│   ├── auth/
│   ├── landing/
│   ├── dashboard/                # productuct-new
│   └── mypage/                   # group-detail · group-list
│
├── features/                     # 도메인별 기능 단위
│   ├── auth/                     
│   ├── dashboard/                
│   ├── landing/                  
│   └── mypage/                   
│
└── shared/                       # 전역 공통 자원
    ├── ui/                       # button · form · feedback ...
    ├── api/                      # auth · group · product (DB 함수)
    ├── lib/supabase/             # 외부 클라이언트
    ├── hooks/  utils/
    ├── constants/
    ├── providers/  store/
    ├── styles/  types/
    └── assets/                   # font · icons · logo · lottie
```

### 핵심 컨벤션
- 의존은 app → views → features → shared 단방향으로만 흐름
- 데이터 레이어: DB 함수는 shared/api/<domain>, React Query 훅은 features/<feature>/hooks
- feature 내부가 커지면 product-detail, group-list처럼 하위 슬라이스로 다시 ui/hooks/types/apis 분리

## 레이어 구조

이 프로젝트는 `app` → `views` → `features` → `shared` 4개 레이어로 구성된 FSD(Feature-Sliced Design) 계열 구조입니다.

| 레이어 | 역할 | 대표 폴더 |
|--------|------|-----------|
| **app** | 라우팅·페이지 진입점. Next.js App Router의 경로(라우트 그룹)를 정의하고 페이지를 조립 | `(private)`, `(public)`, `api` |
| **views** | 페이지 단위 화면 조합. 여러 feature를 묶어 하나의 완성된 페이지 UI를 구성 | `landing`, `auth`, `dashboard`, `mypage` |
| **features** | 도메인별 기능 단위. 해당 기능의 UI·훅·API·타입을 자체 완결적으로 보유 | `dashboard`, `mypage`, `auth`, `landing` |
| **shared** | 전역 공통 자원. 도메인에 종속되지 않는 재사용 요소 (UI 컴포넌트, 유틸, API 레이어 등) | `ui`, `api`, `hooks`, `utils`, `constants`, `providers` |

레이어 의존 방향은 위에서 아래로만 흐릅니다 (`app` → `views` → `features` → `shared`).

데이터 레이어는 DB 함수를 `shared/api/<domain>`에, React Query 훅을 `features/<feature>/hooks`에 두는 컨벤션을 따릅니다.

---
### FSD 방식을 선택한 이유
- FSD 방식은 기능 단위로 로직을 분리할 수 있고 관심사 분리가 명확하기때문에 구조가 깔끔해지고 확장성과 유지보수 효율이 올라가는 장점이 있다. 작은 프로젝트라서 완전한 FSD 방식이 아닌 Next.js 라우팅은 app 그대로 사용하고 나머지만 FSD를 적용시키는 방식을 선택했습니다. 이후 프로젝트가 커져 기능이 추가될 때도 기존 구조 변경 없이 폴더를 확장하기에도 좋다고 판단하여 선택하게됐습니다.