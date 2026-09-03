# 코드 컨벤션

> 코드를 작성할 때 따라야 할 규칙을 정리한 문서입니다.

---

## 1. 기술 스택 (버전 기준)

| 항목      | 버전/기술                   |
| --------- | --------------------------- |
| Framework | Next.js 16.2.4 (App Router) |
| Library   | React 19.2.4                |
| Language  | TypeScript ^5               |
| Styling   | Tailwind CSS v4             |
| 문법 기준 | ES6+                        |

하위 버전 문법이나 레거시 패턴 대신 위 버전을 기준으로 작성합니다.

---

## 2. 네이밍 컨벤션

| 대상                      | 규칙                                                              | 예시                    |
| ------------------------- | ----------------------------------------------------------------- | ----------------------- |
| 디렉토리                  | kebab-case                                                        | `user-profile/`         |
| 컴포넌트/페이지 파일      | PascalCase.tsx                                                    | `UserCard.tsx`          |
| 훅/유틸/API/일반 모듈     | camelCase.ts                                                      | `useAuth.ts`            |
| 에셋 파일                 | kebab-case                                                        | `arrow-icon.svg`        |
| 페이지 함수               | PascalCase + `Page` 접미사                                        | `MainPage`              |
| 컴포넌트 함수             | PascalCase                                                        | `UserCard`              |
| 일반 함수/변수            | camelCase                                                         | `getUserData`           |
| 전역 상수                 | UPPER_SNAKE_CASE (`cva` 등 스타일 상수는 camelCase 예외 허용)     | `API_BASE_URL`          |
| 이벤트 핸들러 (내부 선언) | `handle` + 동사                                                   | `handleSubmit`          |
| 이벤트 핸들러 (Prop 전달) | `on` + 동사                                                       | `onSubmit`              |
| Boolean 변수              | `is`/`has` 등 질문형 접두사                                       | `isLoading`, `hasToken` |

---
## 3. 포매팅(Prettier)
```json
{
  "semi": true,
  "singleQuote": false,
  "jsxSingleQuote": false,
  "tabWidth": 2,
  "trailingComma": "es5",
  "printWidth": 100,
  "bracketSpacing": true,
  "arrowParens": "always",
  "endOfLine": "lf"
}
```