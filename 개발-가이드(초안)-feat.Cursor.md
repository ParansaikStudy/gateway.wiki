# 개발 계획서

## 기술 스택
- Framework: Next.js App Router
- Style: Tailwind + shadcn/ui
- 상태관리: React Query (tanstack-query)
- 폼: react-hook-form + zod
- API: OpenAPI → 타입 자동생성

## 워크플로우

### 1. 서비스의 프론트 아키텍처 규칙을 정의해줘

```
frontend-rules.md
design-system.md
api-contract.md
```

#### 예시 (frontend-rules.md)
- 모든 페이지는 Server Component
- 데이터 fetch는 server action 금지 → react-query only
- 폼은 react-hook-form만 사용
- UI는 shadcn/ui만 사용 (custom CSS 금지)
- mutation 후 invalidate 규칙 명시

### 2. 화면 생성은 `페이지`가 아니라 `단위 작업`으로 요청

> ❌ 잘못된 요청
> - 게시판 페이지 만들어줘

> ⭕ 올바른 요청 구조
> 1. API 훅 생성
> 1. 리스트 컴포넌트
> 1. 아이템 카드
> 1. 페이지 조합

#### 실제 프롬프트 예시

```
usePosts 훅을 만들어라.
tanstack-query를 사용하고, api.ts 타입을 사용해라.
GET /posts 를 호출한다.
staleTime은 30초로 한다.
```

```
PostCard 컴포넌트를 만들어라.
shadcn/ui Card만 사용한다.
props는 Post 타입이다.
링크 이동만 담당하고 데이터 fetch 금지.
```

```
/posts 페이지를 만들어라.
Server Component로 작성한다.
usePosts 훅을 사용해 렌더링한다.
로딩은 Skeleton을 사용한다.
```

### 3. 수정은 코드가 아니라 `의도`로 요청

> ❌ 잘못된 요청
> - margin 좀 줄여줘

> ⭕ 올바른 요청 구조
> - density를 compact로 변경해라

- 즉, 항상 UI 의미 단위로 지시

### 4. API 명세서 생성

> ❌ 잘못된 요청
> - 백엔드 → 프론트 → 맞추기 → 깨짐 → 수정 반복

> ⭕ 올바른 요청 구조
> - 백엔드 → 명세 export → 타입 생성 → 프론트 자동 생성 → 바로 동작
