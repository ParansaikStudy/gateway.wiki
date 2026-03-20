# 🏗 백엔드 멀티모듈(멀티프로젝트) 구조 가이드

현재 백엔드 시스템은 `Discovery / Gateway / Auth / Stock` 등의 서비스 단위로 분리된 **멀티모듈(멀티프로젝트) 아키텍처**를 채택하고 있습니다. 

이 문서에서는 멀티모듈 구조가 가져다주는 실질적인 이점과 프로젝트의 구성 방식, 그리고 개발 시 유의할 점을 안내합니다.

---

## 💡 멀티모듈 구조의 주요 이점

### 1. 책임(관심사) 분리로 변경 영향 범위 감소
각 서비스 모듈이 고유한 책임에만 집중할 수 있어, 특정 기능을 수정할 때 타 서비스에 미치는 영향(Side Effect)이 줄어들고 디버깅과 코드 리뷰가 수월해집니다.
* **`Auth`**: 인증, JWT, 캐시 등 보안/인증 관심사
* **`Stock`**: KIS/Gemini 연동, 기술지표 계산, 규칙/분석 생성
* **`Gateway`**: 라우팅, 인증 위임, 로깅 등 요청 흐름 제어
* **`Discovery`**: 서비스 등록 및 조회

### 2. 의존성 관리 최적화 및 결합도 감소
* 각 모듈이 **자신에게 필요한 것만 참조하도록 강제**할 수 있습니다.
* 공용 DTO, 예외 처리, 유틸리티 등을 공유 모듈로 분리하여 서비스 간 중복 구현을 방지합니다.
* 순환 의존성이나 불필요한 직접 참조 같은 아키텍처 안티 패턴을 초기에 예방합니다.

### 3. 빌드 및 테스트 범위 축소로 개발 속도 개선
* **필요한 모듈만 독립적으로 빌드/테스트**할 수 있습니다.
* 예: `Stock` 모듈의 '탑 500 크론 배치 로직'만 수정한 경우, `Discovery`, `Auth`, `Gateway`를 매번 다시 빌드할 필요가 없어 MVP 고도화 등 잦은 변경이 일어날 때 체감 속도가 크게 향상됩니다.

### 4. 모듈 단위 회귀(Regression) 테스트 용이
* `Auth`의 인증 로직을 수정했다면 인증 관련 테스트만, `Stock`의 지표 계산 로직을 수정했다면 해당 도메인 테스트만 빠르게 실행하여 안전하게 검증할 수 있습니다.

### 5. 공통 코드 재사용 및 계약(Contract) 안정화
* 공통 DTO, 표준 응답 포맷, 예외 타입 등을 `common` 계열 모듈로 집중시켜 재사용성을 극대화합니다.
* 응답 포맷이 한 곳에서 관리되므로 "API 스펙 문서와 실제 응답이 불일치하는 문제"를 최소화할 수 있습니다.

### 6. CI/CD 및 배포 효율성 증대
* CI/CD 파이프라인에서 **변경이 감지된 모듈만 빌드 및 도커(Docker) 이미지로 생성**하도록 최적화하기 좋습니다. 
* 현재 `docker-compose` 배포 환경에서도 빌드 단계의 효율성을 높일 수 있습니다.

### 7. 자연스러운 도메인 경계 형성
* 도메인(비즈니스 로직)이 모듈 경계와 1:1로 매핑되어 장기적인 시스템 확장과 유지보수가 수월해집니다.

---

## 📂 프로젝트 구조 및 모듈 역할 (`settings.gradle.kts`)

본 프로젝트는 Gradle 멀티프로젝트로 구성되어 있으며, 모듈의 역할에 따라 레이어가 나뉘어 있습니다.

```kotlin
// settings.gradle.kts
include("api:auth")
include("api:discovery")
include("api:gateway")
include("api:stock")

include("domain:customer")
include("domain:dentistry")
include("domain:user")
include("domain:log")
include("domain:pc")
include("domain:notices")
include("domain:competitor")
include("domain:common")

include("storage:database")

include("support:core-exception")
include("support:core-web")
include("support:logging")
include("support:mail")
```

### 모듈 네이밍 및 역할
| 분류 | 설명 | 예시 |
| :--- | :--- | :--- |
| `api:*` | **실행되는 Spring Boot 서비스** (배포 단위) | `api:auth`, `api:stock` |
| `domain:*` | **도메인 계층** (엔티티, DTO, 비즈니스 규칙)을 묶은 공유 라이브러리 | `domain:user`, `domain:common` |
| `support:*` | **공통 인프라/기능** (예외 처리, 웹 유틸, 로깅, 메일 등) 라이브러리 | `support:core-exception` |
| `storage:*` | **데이터 퍼시스턴스** (DB 접근, 설정 등) 인프라 라이브러리 | `storage:database` |

### 🛠 아티팩트(Artifact) 생성 설정 (`bootJar` vs `jar`)

멀티모듈의 핵심은 **"서비스 애플리케이션"**과 **"공유 라이브러리"**를 구분하여 빌드하는 것입니다.

**1. 서비스 모듈 (`api:*`)**
독립적으로 실행되어야 하므로 `bootJar`를 활성화합니다.
```kotlin
tasks.getByName("bootJar") { enabled = true }
tasks.getByName("jar") { enabled = false }
```

**2. 공유 라이브러리 모듈 (`domain:*`, `support:*`, `storage:*`)**
다른 모듈에서 가져다 쓰는 용도이므로 `bootJar`를 끄고 일반 `jar`로 빌드합니다.
```kotlin
tasks.getByName("bootJar") { enabled = false }
tasks.getByName("jar") { enabled = true }
```

---

## ⚙️ 모듈 간 의존성 및 동작 방식

공유 모듈은 서비스 모듈에서 라이브러리처럼 끌어와 사용합니다. 빌드 시 공유 모듈의 컴파일 결과가 서비스의 클래스패스(Classpath)에 포함됩니다.

**예시: `api:auth`의 `build.gradle.kts` 의존성 설정**
```kotlin
dependencies {
    implementation(project(":domain:user"))
    implementation(project(":storage:database"))
    implementation(project(":support:core-exception"))
    implementation(project(":support:core-web"))
    implementation(project(":support:logging"))
    implementation(project(":support:mail"))
}
```

> **단일 프로젝트(Single Module)와의 체감 차이**
> 공통, 도메인, 서비스 코드가 한 덩어리에 섞여 있던 기존과 달리, 모듈을 물리적으로 분리하여 **"빌드/아티팩트/의존성"**을 철저히 통제합니다. 런타임에는 각 `api:*` 모듈이 독립적인 Spring Boot 애플리케이션(컨테이너)으로 실행됩니다.

---

## ⚠️ Trade-off (주의점)

멀티모듈 도입 시 아래와 같은 트레이드오프를 인지하고 관리해야 합니다.
* **초기 설정 비용**: 모듈 수가 늘어남에 따라 빌드 스크립트 및 구조 관리가 복잡해질 수 있습니다.
* **의존성 꼬임 방지**: 상위 모듈이 하위 모듈에 불필요하게 의존하거나, 라이브러리 모듈 간 순환 참조가 발생하지 않도록 의존 방향을 단방향으로 철저히 관리해야 합니다.
* **공통 코드 배치 고민**: "어떤 코드를 common에 둘 것인가?"에 대한 명확한 기준이 없으면 `common` 모듈이 비대해지는(Trash can) 문제가 발생할 수 있습니다.

---

## ✅ 개발 및 리뷰 체크리스트

새로운 기능을 추가하거나 모듈을 구성할 때 아래 항목을 확인해 주세요.

- [ ] `api:*`는 실행 서비스(`bootJar` 중심), `domain:* / support:* / storage:*`는 공유 라이브러리(`jar` 중심) 원칙을 준수했는가?
- [ ] 공유 모듈(도메인, 공통 코드)은 `implementation(project(":..."))` 방식으로 안전하게 가져와 사용하고 있는가? (직접 패키지를 참조하는 구조적 오류가 없는지 확인)
- [ ] `domain:*`과 `support:*`의 책임 경계가 명확한가? (예: 예외/응답 포맷 등 기술적 공통 사항은 `support`, 비즈니스 규칙 및 엔티티는 `domain`에 위치)