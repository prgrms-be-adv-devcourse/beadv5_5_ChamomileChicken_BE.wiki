# 어드민은 왜 다른 서비스 DB를 직접 참조하는가

Admin 서비스(port: 9007)는 운영팀 전용 백오피스다. 유저 관리, 상품 강제 내리기, 주문/정산 조회, 리뷰 삭제를 담당한다.

구현하면서 가장 먼저 부딪힌 질문은 "Admin이 다른 서비스의 데이터를 어떻게 읽을 것인가"였다.
MSA라면 각 서비스에 Internal API를 만들어서 호출하는 게 교과서적인 정답이다. 그런데 우리는 그렇게 하지 않았다. 왜 그런 결정을 했는지, 어디서 선을 그었는지를 정리한다.

---

## 데이터 접근 전략 — 왜 Internal API가 아닌가

Admin이 user/product/order/settlement 데이터를 읽어야 할 때 선택지는 두 가지다.

- **Internal API 호출**: 각 서비스에 Admin 전용 API를 만들고 HTTP로 호출
- **DB 직접 참조**: Admin 서비스에서 각 서비스 DB 테이블을 직접 읽기

Internal API가 원칙적으로 맞는 방향이지만, Admin 서비스의 특성을 고려했을 때 직접 참조가 더 실용적이라고 판단했다.

**Admin 트래픽의 특성:**
- 동시 요청이 거의 없다. 관리자는 많아야 수 명이다.
- 조회 요청이 대부분이다. 부작용이 없다.
- 응답 속도 SLA가 일반 서비스만큼 엄격하지 않다.

Internal API를 붙이면 각 서비스마다 Admin 전용 엔드포인트를 추가 구현해야 하고, 호출 체인이 길어져 장애 지점도 늘어난다. 트래픽이 현저히 낮은 Admin을 위해 그 비용을 치를 실익이 없다.

단, **부작용이 있는 기능은 직접 참조만으로 처리하지 않는다.** 기준은 다음과 같다.

| 기능 | 방식 | 이유 |
|------|------|------|
| 전체 유저/상품/주문/정산 조회 | DB 직접 참조 | 조회 전용, 부작용 없음 |
| 리뷰 삭제 | DB 직접 참조 (soft delete) | 단일 테이블, 연쇄 처리 불필요 |
| 상품 강제 내리기 | DB 직접 참조 + Kafka 이벤트 | DB soft delete 후 schedule 취소 + ES 삭제를 product 서비스에 위임 |
| 셀러 승인 | DB 직접 참조 + Kafka 이벤트 | role 변경 후 신규 셀러 프로모션 등록을 settlement 서비스에 위임 |

---

## 보안 — Gateway + Interceptor 이중 검증

Admin은 보안 최상급 영역이다. 단순히 JWT에 ADMIN role이 있다고 통과시키는 것으로는 부족하다고 판단해 이중 검증 구조를 적용했다.

```
클라이언트 (ADMIN 유저)
  → Authorization: Bearer <access_token>
  → API Gateway (:8080)
      JWT 검증 → X-User-Id, X-User-Role: ADMIN 헤더 주입
  → Admin 서비스 (:9007)
      AdminRoleInterceptor → X-User-Role == "ADMIN" 검증
      → 이하 비즈니스 로직 처리
```

- **1차 (Gateway)**: JWT 검증 + Redis 블랙리스트 체크 → `X-User-Role` 헤더 주입
- **2차 (Admin 서비스)**: `AdminRoleInterceptor`에서 `X-User-Role == ADMIN` 재확인

클라이언트가 `X-User-Role` 헤더를 임의로 조작해서 요청을 보내더라도, Gateway가 JWT claim 기반으로 헤더를 덮어쓰기 때문에 위조가 불가능하다. 별도의 Admin 엔티티는 존재하지 않고, User 테이블의 role 컬럼이 `ADMIN`인 유저가 Admin이다.

```java
@Component
public class AdminRoleInterceptor implements HandlerInterceptor {

    private static final String USER_ROLE_HEADER = "X-User-Role";

    @Override
    public boolean preHandle(HttpServletRequest request,
        HttpServletResponse response,
        Object handler) {
        String role = request.getHeader(USER_ROLE_HEADER);
        if (!"ADMIN".equals(role)) {
            throw new BusinessException(AdminErrorCode.FORBIDDEN);
        }
        return true;
    }
}
```

모든 `/api/v1/admins/**` 경로에 인터셉터를 걸어두었기 때문에, 서비스 레이어에서 별도의 권한 체크 없이 인터셉터 통과 = Admin 인증 완료로 간주한다.

---

## DataSource를 왜 하나로 통합했는가

Admin은 여러 서비스 DB를 직접 참조한다. 그런데 현재 프로젝트는 모든 서비스가 단일 DB(`jabadb`)를 공유하는 구조다.

서비스별로 DataSource를 분리하면 어떻게 될까:

```
userDataSource      → jabadb (HikariCP 기본 maximumPoolSize: 10)
productDataSource   → jabadb
orderDataSource     → jabadb
settlementDataSource → jabadb
──────────────────────────────
총 커넥션: 40개   ← 동일 DB에 40개 연결
```

같은 DB에 4번 연결하는 것이다. 불필요한 리소스 낭비다.

그래서 `AdminDataSourceConfig` 하나로 통합하고, EntityManagerFactory가 user/product/order/settlement/review 엔티티 패키지를 통합 스캔하도록 구성했다.

```
AdminApplication
  └── adminDataSource (AdminDataSourceConfig)
        → 단일 DB (jabadb)
        → EntityManagerFactory: 전 도메인 엔티티 패키지 통합 스캔
        → TransactionManager: adminTransactionManager

  maximumPoolSize: 2   ← 관리자 트래픽 특성상 동시 요청 거의 없음
  minimumIdle: 1       ← 유휴 시 최소 1개 커넥션 유지
```

MSA 원칙상 서비스 DB를 분리하는 게 맞지만, 단일 DB를 공유하는 현재 구조에서 DataSource 분리는 원칙을 흉내 내는 것에 불과하다. 실용적인 판단을 우선했다.

**엔티티 정의 주의사항**: Admin 모듈의 엔티티는 각 서비스 엔티티를 그대로 복사하지 않는다. Admin 기능에 필요한 필드만 포함한 가벼운 엔티티로 정의하고, `@Table(name = "...")` 으로 실제 테이블명을 명시한다. `ddl-auto: none`으로 설정해 Admin 서비스가 스키마를 건드리지 않는다.

---

## 상품 강제 내리기 — 왜 Kafka 이벤트로 위임했는가

상품 강제 내리기는 단순한 soft delete가 아니다. Admin DB의 `products`를 DISABLE 처리하는 것에서 끝나지 않고, Product 서비스 DB의 `products`와 `products_schedule`, 그리고 Elasticsearch 인덱스까지 연쇄 처리가 필요하다.

이걸 동기 방식(Internal API 호출)으로 처리하면 어떤 문제가 생기는가:

```
Admin 서비스
  → HTTP POST product 서비스 /internal/products/{id}/force-down
       Product 서비스 장애 시 → Admin 강제 내리기도 실패
```

Product 서비스가 다운된 순간 Admin은 상품을 강제 내릴 수 없다. 운영 긴급 조치가 외부 서비스 상태에 의존하게 된다. 강한 결합이다.

Outbox 패턴으로 처리하면 Admin은 자기 DB에 커밋하는 것으로 책임을 완료한다. Product 서비스 장애와 무관하게 HTTP 200을 반환하고, 복구 후 Kafka가 연쇄 처리를 이어간다.

### 전체 흐름

```
[Admin 서비스 — 동기, HTTP 응답 전]

PATCH /api/v1/admins/products/{productId}/force-down
  → AdminRoleInterceptor: X-User-Role == ADMIN 검증
  → ProductAdminService.forceDownProduct()  @Transactional
      1. Admin DB products 조회 (없으면 404)
      2. product.forceDown() → status=DISABLE, deleteDt=now()
      3. OutboxEvent.create() 저장 → admin_outbox_events: status=PENDING
      ↓ DB 커밋 (products + outbox 원자적)
  → HTTP 200 응답 반환

[Admin 서비스 — 비동기, OutboxEventPoller]

OutboxEventPoller  @Scheduled(fixedDelay=1000)
  → admin_outbox_events PENDING 조회 (FOR UPDATE SKIP LOCKED)
  → status=SENDING
  → kafkaTemplate.send(record).get()  ← 동기 발행
      성공: status=PUBLISHED
      실패: retryCount++ → status=PENDING
            retryCount >= 5: status=FAILED

[Product 서비스 — 비동기, Kafka]

Kafka 토픽: admin.product
  → AdminProductKafkaConsumer.consume()
      type == "FORCE_DOWN"
  → AdminProductEventHandler.processForceDown()  @Transactional
      4. Product DB products 조회
      5. product.changeStatus(DISABLE) + product.changeDelete()
      6. scheduleRepository.softDeleteByProductId()
      ↓ DB 커밋
  → productSearchRepository.deleteById()  ← ES 삭제 (트랜잭션 밖)
      실패 → RuntimeException → Kafka FixedBackOff 재시도 (1s × 3회)
```

| 처리 대상 | 시점 | 결과 |
|-----------|------|------|
| Admin DB `products` | HTTP 응답 전 (동기) | status=DISABLE, deleteDt=now() |
| Admin DB `admin_outbox_events` | 위와 같은 트랜잭션 | status=PENDING |
| Product DB `products` | Kafka 소비 후 (비동기) | status=DISABLE, deleteDt=now() |
| Product DB `products_schedule` | 위와 같은 트랜잭션 | delete_dt=now() (soft-delete) |
| Elasticsearch | DB 커밋 직후 | 인덱스 삭제 |

### Kafka 토픽 전략

토픽은 **모듈(대상 서비스)당 하나**로 관리하고, payload의 `type` 필드로 이벤트 종류를 구분한다. 이벤트가 추가되더라도 토픽은 그대로 유지하고 `type` 값만 늘리면 된다.

```
토픽: admin.product
payload: { "type": "FORCE_DOWN", "productId": "..." }
```

---

## 신뢰성 설계 — Outbox 패턴의 세부 결정들

### 이벤트 유실 방지

`@TransactionalEventListener(AFTER_COMMIT)` 방식으로 Kafka를 직접 발행하면, DB 커밋 이후 시점에 Kafka 브로커가 다운되어 있으면 이벤트가 영구 유실된다. DB는 이미 커밋됐기 때문에 롤백도 불가능하다.

Outbox 패턴은 이 문제를 DB 트랜잭션으로 해결한다. `products` soft delete와 `admin_outbox_events` 저장을 같은 트랜잭션으로 묶는다. Kafka 발행은 별도 스케줄러가 담당하고, Kafka가 다운되어 있어도 outbox에 PENDING 상태로 남아 복구 후 반드시 발행된다.

### 다중 인스턴스 중복 처리 방지

`OutboxEventPoller` 스케줄러가 여러 인스턴스에서 동시에 실행되면, 같은 outbox row를 여러 인스턴스가 동시에 조회해 Kafka에 중복 발행할 수 있다.

`FOR UPDATE SKIP LOCKED`를 적용해 한 인스턴스가 row를 점유하면 다른 인스턴스는 해당 row를 건너뛰도록 했다.

```sql
SELECT * FROM admin_outbox_events
WHERE status = 'PENDING'
   OR (status = 'SENDING' AND last_attempt_at < :threshold)
ORDER BY created_at ASC
LIMIT 100
FOR UPDATE SKIP LOCKED
```

`SENDING` + `last_attempt_at < threshold` 조건은 인스턴스가 죽어서 SENDING 상태에서 멈춘 이벤트를 5분 후 재처리하기 위함이다.

### Outbox 상태 전이

```
PENDING   → SENDING   (OutboxEventPoller 처리 시작)
SENDING   → PUBLISHED (Kafka 발행 성공)
SENDING   → PENDING   (발행 실패, retryCount < 5)
SENDING   → FAILED    (발행 실패, retryCount >= 5)
SENDING   → PENDING   (인스턴스 장애 후 5분 threshold 초과 시 재처리)
```

### ES 삭제 실패 시 보상 트랜잭션을 적용하지 않은 이유

Product 서비스에서 DB 처리(DISABLE + soft delete)는 성공했지만 ES 인덱스 삭제가 실패하는 케이스가 있다. 이때 보상 트랜잭션으로 DB를 되돌릴 수도 있지만, 그렇게 하지 않았다.

ES는 검색 전용 복사본이다. DB가 이미 `status=DISABLE`이므로 실제 비즈니스 로직(상품 조회, 주문)은 DB 기준으로 차단된다. ES에 잠시 노출되는 것은 허용 가능한 수준의 일시적 불일치다. 반대로 보상 트랜잭션으로 DB를 되돌리면 "강제 내리기가 취소된 것처럼 보이는" 더 큰 문제가 생긴다.

ES 삭제 실패는 Kafka FixedBackOff 재시도(1초 × 3회)와 DLQ로 처리한다.

---

## 셀러 승인 — Admin이 settlement DB를 직접 건드리지 않은 이유

셀러 승인은 user DB의 `role` 컬럼을 `SELLER`로 변경하는 것이 핵심이다. 그런데 승인 이후 settlement 서비스에서는 신규 셀러에게 프로모션을 할당해야 한다.

여기서 선택지는 두 가지였다.

- Admin이 user DB 변경 + settlement DB 직접 수정
- Admin은 user DB 변경만 담당하고, settlement 서비스가 이벤트를 소비해 직접 처리

Admin이 settlement DB를 직접 수정하면 서비스 간 책임이 섞인다. 프로모션 정책이 바뀌거나 settlement 스키마가 변경될 때 Admin도 함께 수정해야 한다. 결합이 강해진다.

그래서 Admin은 user DB 변경과 outbox 이벤트 저장을 같은 트랜잭션으로 묶고, settlement 서비스가 `USER_SELLER_APPROVED` 이벤트를 소비해 `seller_promotions`를 직접 등록하도록 분리했다.

```
[Admin 서비스]
  user.role = SELLER + OutboxEvent(topic=settlement.events, type=USER_SELLER_APPROVED) → 원자적 커밋

[Settlement 서비스]
  SettlementEventsConsumer.consume()
  → USER_SELLER_APPROVED
  → NewSellerPromotionService.register()
      1. settlement_promotions에서 NEW_SELLER active 정책 조회
      2. seller_promotions에 동일 seller/promotion 활성 여부 확인
      3. 없으면 seller_promotions 저장
```

---

## API 목록

### 유저 관리

| 기능 | Method | Path |
|------|--------|------|
| 전체 유저 목록 조회 | GET | /api/v1/admins/users |
| 특정 유저 상세 조회 | GET | /api/v1/admins/users/{userId} |
| 셀러 승인 | PATCH | /api/v1/admins/users/{userId}/approve-seller |

### 상품 관리

| 기능 | Method | Path |
|------|--------|------|
| 전체 상품 조회 | GET | /api/v1/admins/products |
| 상품 강제 내리기 | PATCH | /api/v1/admins/products/{productId}/force-down |

### 주문/정산 조회

| 기능 | Method | Path |
|------|--------|------|
| 전체 주문 조회 | GET | /api/v1/admins/orders |
| 정산 현황 조회 | GET | /api/v1/admins/settlements |

### 리뷰 관리

| 기능 | Method | Path |
|------|--------|------|
| 부적절한 리뷰 삭제 | DELETE | /api/v1/admins/reviews/{reviewId} |

---

## 결론

Admin 서비스는 기술적으로 화려한 서비스가 아니다. 그런데 그 안에서 몇 가지 실질적인 아키텍처 결정이 있었다.

**직접 참조 vs Internal API**: 트래픽이 낮고 조회 위주인 Admin은 Internal API 구축 비용보다 직접 참조의 실용성이 높다. 단, 부작용 있는 기능은 이벤트 기반으로 분리해 서비스 간 결합을 끊는다.

**DataSource 단일화**: 단일 DB를 공유하는 구조에서 DataSource를 도메인별로 나누는 것은 원칙을 흉내 내는 것에 불과하다. 커넥션 낭비를 줄이는 실용적 판단이 맞다.

**보상 트랜잭션 미적용**: ES는 검색 전용 복사본이다. DB 기준으로 차단된 상태에서 ES 일시적 불일치는 허용 가능하다. 보상 트랜잭션으로 강제 내리기를 취소하는 것이 더 큰 문제다.
