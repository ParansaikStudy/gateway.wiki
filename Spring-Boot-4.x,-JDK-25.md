# Spring Boot 4.x

### 1️⃣ 기본값이 운영 기준으로 바뀜

- 보안 / Actuator / Observability
- 예전: 로컬 친화적 → 운영은 직접 설정
- 지금: 운영 친화적 → 필요 없는 것만 끄는 구조

```java
management.endpoints.web.exposure.include=health,metrics
```

> 의미: 신규 프로젝트에서 설정 고민 시간 감소
> 

---

### 2️⃣ 최신 Java 전제

- 최신 LTS + 최신 릴리스 기준으로 설계됨
- 예전처럼 옵션으로 버티는 구조 아님
- JDK 못 올리면 Boot도 같이 멈춤

> 체감: JVM 옵션으로 땜질하던 코드가 눈에 띄게 정리 대상이 됨
> 

---

### 3️⃣ 관측 가능성 체감 상승 (이해용 예제)

- 핵심은 **"이 메서드가 얼마나 걸렸고, 실패했는지 자동으로 남는다"**
- 로그 / 메트릭 / 트레이스를 한 덩어리로 묶어줌

### 예전 방식 (각자 따로)

```java
long start = System.currentTimeMillis();
try {
    logic();
    log.info("order success");
} catch (Exception e) {
    log.error("order fail", e);
} finally {
    log.info("time={}ms", System.currentTimeMillis() - start);
}
```

로그: Kibana
메트릭: Prometheus / Grafana
트레이스: Zipkin / Jaeg

- 로그는 남는데 메트릭 따로, 트레이스는 또 따로 붙여야 했음

---

### Observation 방식 (요즘 방식)

```java
Observation.createNotStarted("order", registry).observe(() -> logic());
```

### 이게 해주는 것

- 실행 시간 자동 수집
- 성공/실패 상태 기록
- 같은 traceId로 로그, 메트릭, 트레이스가 연결됨

---

# Java 25

### 1️⃣ 패턴 매칭이 실무에서 쓸 만해짐

- instanceof + 캐스팅 같이 쓰던 코드 정리됨
- 분기 로직에서 의미 파악이 빨라짐

```java
if (obj instanceof Order) {
    Order o = (Order) obj;
    handleOrder(o);
} else if (obj instanceof Cancel) {
    Cancel c = (Cancel) obj;
    handleCancel(c);
}
```

```java
switch (obj) {
    case Order o -> handleOrder(o);
    case Cancel c -> handleCancel(c);
    default -> {}
}
```

> 체감: 조건 분기 많은 서비스 코드에서 눈 덜 아픔
> 

---

### 2️⃣ 불변 데이터 표현이 기본 전제

- DTO 만들 때 고민 줄어듦
- equals/hashCode/toString 직접 안 만짐

```java
record User(String id, int age) {}

```

> 체감: 요청/응답 모델 만들 때 생각보다 시간 절약 큼
>