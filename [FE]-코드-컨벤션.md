# 코드 컨벤션

프로젝트에서 지키는 코드 작성 규칙을 정리한 문서입니다.
폴더·레이어 구조는 [`폴더와 레이어 구조`](https://github.com/luneyeo/shareit/wiki/%5BFE%5D-%ED%8F%B4%EB%8D%94%EC%99%80-%EB%A0%88%EC%9D%B4%EC%96%B4-%EA%B5%AC%EC%A1%B0)를 참고하세요.

## 기술 스택

- Next.js 16 (App Router) · React 19 · TypeScript 5
- 스타일링은 Tailwind CSS v4만 사용합니다.

## 네이밍

- 디렉토리·에셋 파일 : kebab-case (`user-profile/`, `arrow-icon.svg`)
- 컴포넌트/페이지 파일 : PascalCase (`UserCard.tsx`), 페이지 함수는 `Page` 접미사
- 훅·유틸·API 파일 : camelCase (`useAuth.ts`)
- 전역 상수 : UPPER_SNAKE_CASE
- 이벤트 핸들러 : 내부 선언 `handle*`, prop 전달 `on*`
- Boolean : `is`/`has` 접두사 (`isLoading`)

## 작성 규칙

- 경로는 `@/` 절대 경로 별칭을 사용합니다.
- 객체 타입은 `interface`, 유니온·복잡한 타입은 `type`.
- 컴포넌트는 함수 선언식, 훅·유틸은 화살표 함수.
- 컴포넌트 상단에는 `/** ... */` TSDoc으로 역할을 설명합니다.

## 포매팅 (Prettier)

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
