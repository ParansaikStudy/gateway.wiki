<!-- GitHub Wiki: 페이지 제목만 "QueryDSL" 로 두고 본문 붙여넣기 -->

<div align="left">

# QueryDSL

**타입 안전 쿼리** — JPQL 문자열 대신 **자바 코드**로 `WHERE`·`JOIN`·동적 조건을 조합한다.

JPA와 함께 쓰면 리팩터링·자동완성에 유리하다.

</div>

---

## 목차

1. [QueryDSL이란?](#1-querydsl이란)
2. [Q-Type과 빌드](#2-q-type과-빌드)
3. [JPAQueryFactory 빈](#3-jpaqueryfactory-빈)
4. [기본 쿼리](#4-기본-쿼리)
5. [조인 · 페치 조인](#5-조인--페치-조인)
6. [동적 쿼리](#6-동적-쿼리)
7. [정렬 · 페이징 · 카운트](#7-정렬--페이징--카운트)
8. [DTO 프로젝션](#8-dto-프로젝션)
9. [Spring Data JPA 연동 (Custom)](#9-spring-data-jpa-연동-custom)
10. [요청 → DB 흐름 (예시)](#10-요청--db-흐름-예시)

---

## 1. QueryDSL이란?

| 항목 | 설명 |
|:---:|:---|
| **역할** | 엔티티 메타모델(`Q클래스`) + 빌더 API로 쿼리 조합 |
| **장점** | 컴파일 타임 필드 참조, IDE 지원, 동적 조건 가독성 |
| **단점** | APT/빌드 설정, 팀 합의·학습 비용 |

> 💡 **한 줄**  
> “조건이 바뀔 때마다 SQL 모양이 달라지는 조회”를 **한 메서드**로 깔끔하게 쓰기 좋다.

---

## 2. Q-Type과 빌드

빌드 시 엔티티로부터 **`QMember`**, **`QTeam`** 같은 클래스가 생성된다.

```text
Member.java  →  QMember.java
  ├ name         ├ StringPath name
  ├ age          ├ NumberPath age
  └ team         └ QTeam team (조인·경로용)
```

**사용 예 (정적 import)**

```java
import static com.example.jpaexample.entity.QMember.member;
import static com.example.jpaexample.entity.QTeam.team;

// member.name, member.age, member.team …
```

> ⚠️ Q클래스가 없으면 import 컴파일 에러다.  
> `gradlew compileJava` 또는 IDE **Build Project**로 생성 확인.

---

## 3. JPAQueryFactory 빈

`EntityManager`를 감싸 QueryDSL API의 시작점이다.

```java
@Configuration
public class QuerydslConfig {

    @Bean
    public JPAQueryFactory jpaQueryFactory(EntityManager entityManager) {
        return new JPAQueryFactory(entityManager);
    }
}
```

```java
@RequiredArgsConstructor
public class MemberRepositoryCustomImpl implements MemberRepositoryCustom {

    private final JPAQueryFactory queryFactory;
}
```

---

## 4. 기본 쿼리

```java
import static com.example.jpaexample.entity.QMember.member;

public List<Member> findByNameExact(String name) {
    return queryFactory
            .selectFrom(member)
            .where(member.name.eq(name))
            .fetch();
}
```

자주 쓰는 표현 (예시):

| 코드 | 의미 |
|:---|:---|
| `member.name.eq("kim")` | `=` |
| `member.name.contains("kim")` | `LIKE %kim%` |
| `member.age.goe(20)` | `>=` |
| `member.age.between(10, 20)` | `BETWEEN` |

---

## 5. 조인 · 페치 조인

```java
import static com.example.jpaexample.entity.QMember.member;
import static com.example.jpaexample.entity.QTeam.team;

public List<Member> findByTeamName(String teamName) {
    return queryFactory
            .selectFrom(member)
            .join(member.team, team)
            .where(team.name.eq(teamName))
            .fetch();
}
```

**N+1 완화: `fetchJoin`**

```java
public List<Member> findAllWithTeam() {
    return queryFactory
            .selectFrom(member)
            .leftJoin(member.team, team).fetchJoin()
            .fetch();
}
```

---

## 6. 동적 쿼리

**핵심:** 파라미터 유무에 따라 `WHERE` 절이 달라진다.

### BooleanBuilder

```java
import com.querydsl.core.BooleanBuilder;

public List<Member> searchMembers(String name, Integer age, String teamName) {
    BooleanBuilder builder = new BooleanBuilder();

    if (name != null && !name.isBlank()) {
        builder.and(member.name.contains(name));
    }
    if (age != null) {
        builder.and(member.age.goe(age));
    }
    if (teamName != null && !teamName.isBlank()) {
        builder.and(member.team.name.eq(teamName));
    }

    return queryFactory
            .selectFrom(member)
            .leftJoin(member.team, team).fetchJoin()
            .where(builder)
            .fetch();
}
```

### 정적 쿼리 메서드와 비교

| 구분 | JPA 쿼리 메서드 | QueryDSL 동적 쿼리 |
|:---|:---|:---|
| WHERE 형태 | 고정 | `if`로 조합 |
| 조합 수 | 조건마다 메서드 폭증 가능 | **메서드 1개**로 처리 가능 |
| 타입 안전 | 메서드명 규칙 | **Q 필드** 참조 |

> 💡 **동적 쿼리 ≠ 변경 감지(Dirty Checking)**  
> 변경 감지는 **영속 엔티티 수정** 이야기이고, 동적 쿼리는 **SELECT 조건 조합** 이야기다.

---

## 7. 정렬 · 페이징 · 카운트

```java
public List<Member> findPage(int offset, int limit) {
    return queryFactory
            .selectFrom(member)
            .orderBy(member.name.asc(), member.id.desc())
            .offset(offset)
            .limit(limit)
            .fetch();
}

public long countAll() {
    Long c = queryFactory
            .select(member.count())
            .from(member)
            .fetchOne();
    return c != null ? c : 0L;
}
```

> 📌 사용 중인 **QueryDSL 버전**에 따라 `fetchResults()` 등 API가 deprecated 될 수 있다. 공식 문서·릴리즈 노트를 함께 적어두면 좋다.

---

## 8. DTO 프로젝션

```java
import com.querydsl.core.types.Projections;

public class MemberTeamDto {
    private final String memberName;
    private final String teamName;

    public MemberTeamDto(String memberName, String teamName) {
        this.memberName = memberName;
        this.teamName = teamName;
    }
    // getter …
}

public List<MemberTeamDto> findMemberTeamDtos() {
    return queryFactory
            .select(Projections.constructor(MemberTeamDto.class,
                    member.name,
                    team.name))
            .from(member)
            .join(member.team, team)
            .fetch();
}
```

| 방식 | 비고 |
|:---|:---|
| `Projections.constructor` | 생성자 인자 순서 일치 필요 |
| `bean` / `fields` | 기본 생성자·setter 등 제약 있음 |

---

## 9. Spring Data JPA 연동 (Custom)

Spring이 `JpaRepository` 구현체를 만들어주지만, **QueryDSL 본문은 직접** 작성한다.  
그래서 **`Repository` + `Custom` + `CustomImpl`** 패턴을 쓴다.

### 인터페이스

```java
public interface MemberRepository
        extends JpaRepository<Member, Long>, MemberRepositoryCustom {
    List<Member> findByName(String name);
}
```

```java
public interface MemberRepositoryCustom {
    List<Member> searchMembers(String name, Integer age, String teamName);
}
```

### 구현체 이름 규칙

| 타입 | 이름 규칙 |
|:---|:---|
| 커스텀 인터페이스 | `{이름}Custom` |
| 구현 클래스 | `{이름}CustomImpl` |

> ⚠️ `CustomImpl` 접미사가 틀리면 Spring이 빈을 못 붙인다.

### 구조 한눈에

```text
MemberRepository (interface)
├── JpaRepository          → Spring 기본 구현
├── MemberRepositoryCustom → 내가 선언한 메서드
└── 실제 구현              → MemberRepositoryCustomImpl (QueryDSL)
```

---

## 10. 요청 → DB 흐름 (예시)

웹에서 **동적 검색**(이름·나이·팀명 등 조건 조합) 요청이 들어온 경우를 가정한다.

```text
[Client]
   ↓
Controller        (요청 파라미터 수신)
   ↓
Service           (DTO 변환 등)
   ↓
Repository        (interface)
   ↓
…CustomImpl       (QueryDSL 실행)
   ↓
JPAQueryFactory → SQL 실행 → DB
   ↓
엔티티/DTO → JSON 응답
```

<details>
<summary><strong>실행 시 WHERE 예시</strong></summary>

```text
searchMembers("kim", null, null)
  → name LIKE '%kim%'

searchMembers("kim", 20, null)
  → name LIKE '%kim%' AND age >= 20

searchMembers(null, null, null)
  → (추가 조건 없음) 전체 조회
```

</details>

---
