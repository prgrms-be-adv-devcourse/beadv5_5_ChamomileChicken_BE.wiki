# 검색 기능에 Elasticsearch를 도입하기까지

이 글에서는 Elasticsearch(이하 ES)를 어떻게 도입했는지, 어떤 문제를 겪었고 어떻게 해결했는지를 정리한다.

---

## ES를 모든 검색에 쓸 필요는 없다

처음 ES를 도입하면서 팀 내에서 가장 먼저 논의한 것은 "어디에 쓸 것인가"였다.

ES는 강력하지만, 쓸수록 복잡도와 운영 비용이 늘어난다. 무조건 붙이는 게 능사가 아니다. 그래서 ES와 RDB의 역할을 명확하게 나눴다.

### ES가 유리한 경우

- 자연어 기반 풀텍스트 검색
- 형태소 분석이 필요한 한국어 검색
- 오타 허용, 유사도 기반 랭킹
- 대용량 로그/이벤트 검색

### RDB가 유리한 경우

- `WHERE user_id = ?` 같은 정확한 PK/FK 조회
- JOIN이 중심인 관계형 쿼리
- 트랜잭션이 보장되어야 하는 조회
- 단순 필터 조건(status, 날짜 범위 등)

결론적으로 아래 기능들은 처음부터 RDB 담당으로 정리했다.

| 기능 | 이유 |
|------|------|
| 카테고리 검색 | `WHERE category = ?` 단순 일치 |
| 시간대 검색 | `WHERE start_time BETWEEN ? AND ?` 범위 조회 |
| 평점순 정렬 | `ORDER BY rating DESC` 단순 정렬 |
| 내 예약 목록 조회 | `user_id` 필터 기반 |
| 정산/결제 내역 조회 | 정확한 금액/상태값 중심 |
| 리뷰 검색 | 리뷰는 검색의 도착점이지 출발점이 아님 |

리뷰 검색을 ES에 넣지 않은 이유를 좀 더 설명하면 — 사용자 행동 흐름은 "상품 검색 → 상품 상세 진입 → 리뷰 확인" 순서다. 리뷰 자체를 검색어로 시작하는 경우는 없다. ES 도입 실익이 없다.

### 아키텍처 패턴
<img width="845" height="299" alt="image" src="https://github.com/user-attachments/assets/3124d402-61ca-4f14-8dc3-f529ac345427" />

```
검색어 있음 → ES로 상품 ID 목록 조회 → RDB에서 상세 조회 + 필터/정렬
검색어 없음 → RDB 직접 조회 + 필터/정렬
```

ES와 RDB의 역할이 명확히 분리된 구조다. PostgreSQL이 원본(source of truth), ES는 검색용 복사본이다.

---

## 왜 ES인가 — k6 부하 테스트

"ES가 빠르다"는 이야기를 믿고 그냥 붙이는 것은 위험하다. t3.large 단일 EC2 환경에서 ES는 기본 설정만으로 메모리 1GB 이상을 점유한다. 제한된 리소스 환경에서 정말 ES가 필요한지를 수치로 검증했다.

검토 순서는 다음과 같다.

1. DB LIKE 풀스캔 성능 측정
2. PostgreSQL GIN 트라이그램 인덱스 적용 후 재측정
3. 그래도 한계가 명확하면 ES 도입 결정

### 테스트 환경

| 항목 | 내용 |
|------|------|
| 부하 테스트 도구 | k6 |
| 대상 서비스 | product 서비스 (port 9004) |
| VU 시나리오 | 30s→10VU / 1m→100VU / 3m→100VU 유지 / 30s→0 |
| 검색 키워드 | 카리나, 윈터, 닝닝, 지젤 (에스파 멤버 이름으로 특정 인물 집중 검색 시뮬레이션) |
| 데이터 규모 | 1,000건 / 100,000건 / 1,000,000건 |

키워드를 일반 명사가 아닌 인물명으로 쓴 이유가 있다. 실제 서비스에서 사용자는 "클래스"처럼 모든 상품에 해당하는 단어보다 특정 강사 이름으로 검색하는 경우가 많다. 선택도(selectivity)가 높은 현실적인 패턴이다.

### 결과 요약

**100만 건 / 100 VU 기준**

| 지표 | ES | DB 풀스캔 | DB + GIN 인덱스 |
|------|-----|-----------|----------------|
| avg | ~729ms | 1,094ms | 1,014ms |
| p(95) | **1,294ms** | 1,879ms | 1,654ms |
| 실패율 | **0%** | 0% | 0.08% |

GIN 트라이그램 인덱스(`pg_trgm`)를 적용하면 DB p(95)가 12% 개선되지만, ES는 DB+GIN 대비 여전히 22% 빠르고 실패율도 0%다. 극한 부하에서 GIN은 오히려 탐색 오버헤드가 역효과를 낼 가능성이 있다.

**DB가 느린 이유**

`LIKE '%keyword%'`는 앞에 `%`가 붙어 B-Tree 인덱스를 타지 못한다. 전체 행을 순회하는 풀스캔이 발생하고 데이터 규모에 비례해 O(N)으로 비용이 늘어난다.

**ES가 빠른 이유**

역색인(Inverted Index) 구조로 검색어에서 문서 ID를 O(1)에 근접하게 조회한다. nori 형태소 분석기가 한국어 토크나이징을 처리하므로 부분 일치도 정확하다. 데이터가 늘어도 응답 시간 증가 폭이 완만하다.

---

## ES 색인 동기화 — Kafka 비동기 전환

초기 구현은 DB 트랜잭션 안에서 ES 색인을 직접 호출하는 방식이었다.

```java
// 초기 방식 (ProductService.create)
Product saved = productRepository.save(product);  // DB 저장
productSearchRepository.save(ProductDocument.from(saved, seller.name()));  // ES 색인 (트랜잭션 내부)
```

두 가지 문제가 있다.

**문제 1 — DB 커넥션 낭비**

ES는 외부 시스템으로 HTTP 통신이 필요하다. ES 응답이 느려지면 DB 트랜잭션이 끝나지 않아 DB 커넥션이 그 시간만큼 불필요하게 점유된다. 동시 요청이 많아지면 커넥션 풀(보통 10~20개)이 ES 응답을 기다리며 꽉 차버릴 수 있다.

**문제 2 — 데이터 불일치**

DB 커밋은 성공했는데 ES 색인이 실패하면 고객이 방금 등록한 상품을 검색으로 찾을 수 없다. 반대로 ES 장애 때문에 상품 등록 자체가 실패하는 것도 문제다.

### 해결 — Kafka 비동기 색인

```
[변경]
DB 저장 → (DB 커밋 완료 후) → Kafka 발행 → Kafka Consumer → ES 색인
```

핵심은 `@TransactionalEventListener(AFTER_COMMIT)`이다. DB 트랜잭션이 커밋된 이후에만 Kafka 메시지를 발행한다.

```
1. ProductService.create() / update() / delete()
   └─ DB 저장/수정/삭제 (트랜잭션)
   └─ publisher.publishEvent(ProductEsSaveEvent or ProductEsDeleteEvent)

2. ProductEsKafkaProducer  ← @TransactionalEventListener(AFTER_COMMIT)
   └─ DB 커밋 확인 후에만 실행 (별도 스레드 @Async)
   └─ kafkaTemplate.send("product.es.index", productId, payload)

3. Kafka 토픽: product.es.index
   └─ 메시지 형식: { operation: "SAVE" or "DELETE", document: {...}, productId: "..." }

4. ProductEsKafkaConsumer  ← @KafkaListener
   └─ SAVE: productSearchRepository.save(document)
   └─ DELETE: productSearchRepository.deleteById(productId)
   └─ 실패 시 FixedBackOff 재시도 (1초 × 3회)
```

`@Async`를 함께 쓰는 이유는 Kafka 발행을 별도 스레드에서 처리해 응답 속도에 영향을 주지 않기 위해서다.

Kafka 메시지에 productId만 담지 않고 `ProductDocument` 전체를 담는 방식을 선택했다. `ProductService`는 create/update 시점에 이미 product와 sellerName을 모두 가지고 있어 Consumer에서 추가 조회 없이 바로 ES 색인이 가능하다.

**Kafka key로 productId 사용**

Kafka는 동일 key를 항상 동일 파티션으로 라우팅한다. key 없이 발행하면 같은 상품의 SAVE/DELETE 메시지가 서로 다른 파티션으로 가서 순서가 역전될 수 있다. productId를 key로 지정해 파티션 내 순서를 보장한다.

---

## 색인 신뢰성 강화 — Outbox 패턴 + DLQ

Kafka 비동기 전환으로 1차 문제는 해결됐지만, 멘토님 PR 리뷰를 통해 더 깊은 문제가 드러났다.

### 기존 방식의 한계

| 문제 | 원인 | 결과 |
|------|------|------|
| 이벤트 유실 | Kafka 장애 시 catch에서 로그만 남기고 버림 | DB 커밋 후 ES 미반영 — 영구 불일치 |
| 순서 역전 | Kafka key 없이 발행 → 라운드 로빈 파티셔닝 | 같은 상품의 SAVE/DELETE가 다른 파티션으로 가서 순서 보장 불가 |

### Outbox 패턴 도입

Kafka에 직접 발행하지 않고 먼저 DB에 저장한다.

```
[ProductService - @Transactional]
  product DB 저장
  + product_outbox_events 저장 (PENDING) ← 같은 트랜잭션, 원자적 커밋

[OutboxPublisher - 1초 주기 스케줄러]
  outbox 폴링 → Kafka 동기 발행 → PUBLISHED
  발행 실패 → retryCount++ → PENDING (재시도)
  retryCount >= 5 → FAILED (무한 재시도 방지)
```

Kafka가 다운되어 있어도 outbox에 PENDING 상태로 남아 복구 후 반드시 발행된다.

**Outbox 상태 전이**

```
PENDING   → SENDING   (OutboxPublisher 처리 시작)
SENDING   → PUBLISHED (Kafka 발행 성공)
SENDING   → PENDING   (발행 실패, retryCount < 5)
SENDING   → FAILED    (발행 실패, retryCount >= 5)
SENDING   → PENDING   (인스턴스 장애 후 5분 threshold 초과 시 재처리)
```

**FOR UPDATE SKIP LOCKED**

스케줄러가 여러 인스턴스에서 동시에 실행될 경우 동일 row를 중복 처리하지 않도록 폴링 쿼리에 `FOR UPDATE SKIP LOCKED`를 적용했다.

```sql
SELECT * FROM product_outbox_events
WHERE status = 'PENDING'
   OR (status = 'SENDING' AND last_attempt_at < :threshold)
ORDER BY reg_dt ASC
LIMIT 100
FOR UPDATE SKIP LOCKED
```

### DLQ — Consumer 측 무한 재시도 방지

Consumer에서 처리 실패 시 `FixedBackOff`로 1초 간격 3회 재시도하고, 초과 시 `product.es.index.dlq` 토픽으로 자동 라우팅한다.

### 추가 개선 — fuzziness 성능 최적화

ES 검색 쿼리에서 `fuzziness("AUTO")`를 title과 description 모두에 적용했는데, description은 긴 텍스트라 fuzzy 비용이 크다. nori가 이미 한국어 부분 매칭을 처리해 주므로 불필요하다.

변경 결과:
- `title`: `fuzziness("AUTO") + prefixLength(1)` — 첫 글자 일치 필수로 후보 수 제한
- `description`: 일반 `match` — nori 형태소 분석으로 충분

---

## Dynamic Mapping 이슈 — 서버 재시작마다 색인이 안되는 문제

팀 인프라 특성상 EC2 비용 관리를 위해 매일 서버를 껐다가 켜야 했다. 그런데 Product 서버와 ES 서버를 껐다가 켜면 색인이 안 되는 현상이 반복됐다.

원인은 **Dynamic Mapping** 이었다.

ES는 인덱스가 없는 상태에서 문서가 들어오면 자동으로 인덱스를 만들고 타입을 추론한다. 문제는 이 자동 추론 매핑에는 nori analyzer가 없다는 것이다.
<img width="1001" height="636" alt="image" src="https://github.com/user-attachments/assets/9b0cbbb0-b1e7-4707-8f48-89b252224080" />

```json
// Dynamic Mapping이 자동 추론한 결과
"name": { "type": "text" }  // nori analyzer 없음
```

그리고 핵심은 — **ES는 인덱스와 매핑 정보를 디스크에 영속화한다.** k3s로 운영 중인 파드를 껐다 켜는 것은 프로세스만 재시작하는 것이지 디스크를 초기화하는 게 아니다. 잘못 만들어진 매핑이 그대로 살아 돌아온다. "껐다 켰는데 왜 또 안 되지?"가 반복된 이유다.

### 1차 대응 — ElasticsearchIndexInitializer

`ApplicationRunner`를 구현해 서버 시작 시점에 인덱스를 초기화하는 클래스를 만들었다.

```java
@Slf4j
@Component
@RequiredArgsConstructor
public class ElasticsearchIndexInitializer implements ApplicationRunner {

    private final ElasticsearchOperations elasticsearchOperations;

    @Value("${spring.jpa.hibernate.ddl-auto:none}")
    private String ddlAuto;

    @Override
    public void run(ApplicationArguments args) {
        IndexOperations indexOps = elasticsearchOperations.indexOps(ProductDocument.class);

        if ("create".equals(ddlAuto) || "create-drop".equals(ddlAuto)) {
            if (indexOps.exists()) {
                indexOps.delete();
                log.info("products 인덱스 삭제 (DB 초기화 감지)");
            }
            indexOps.createWithMapping();
            log.info("products 인덱스 재생성 완료");
        } else if (!indexOps.exists()) {
            indexOps.createWithMapping();
            log.info("products 인덱스 생성 완료");
        }
    }
}
```

의도는 맞았지만 이 코드에도 두 가지 문제가 있었다.

### 문제 1 — JPA 설정으로 ES를 제어하는 구조

`spring.jpa.hibernate.ddl-auto`는 PostgreSQL 스키마 초기화 설정이다. ES와 아무 관계가 없다.

개발 환경에서 `ddl-auto: none`으로 설정하면 create/create-drop 분기를 타지 않아 잘못된 매핑이 남아있어도 아무것도 하지 않는다. 반대로 DB만 초기화하고 싶은 상황에서도 ES 인덱스가 같이 날아간다. 두 저장소의 초기화 생명주기가 완전히 다른데 하나의 설정값으로 묶인 것이다.

**개선 방향:**

```java
// 기존: JPA 설정에 의존
@Value("${spring.jpa.hibernate.ddl-auto:none}")
private String ddlAuto;

// 개선: ES 전용 설정으로 분리
@Value("${elasticsearch.index.recreate-on-startup:false}")
private boolean recreateOnStartup;
```

### 문제 2 — Kafka consumer와의 Race Condition
<img width="1073" height="709" alt="image" src="https://github.com/user-attachments/assets/8f984420-5dcb-4fa5-9377-aff17d590804" />

Spring Context 로딩이 완료되면 `ApplicationRunner`와 Kafka consumer가 거의 동시에 시작된다. 어느 쪽이 먼저 실행될지 보장되지 않는다.

```
Case 1 (정상):  ApplicationRunner.run() → 인덱스 생성 → Kafka consumer 메시지 consume
Case 2 (문제):  Kafka consumer 먼저 메시지 consume
                → 인덱스 없음 → ES가 Dynamic Mapping으로 자동 생성
                → nori analyzer 없는 잘못된 매핑 고착
```

이것이 Race Condition이다. 서버를 껐다가 켤 때마다 이 타이밍 경쟁이 매번 새로 벌어지기 때문에, 어떤 날은 되고 어떤 날은 안 되는 현상이 반복됐다.

**개선 방향 — `@PostConstruct`로 변경:**

`@PostConstruct`는 Spring Context 로딩 중 해당 Bean의 의존성 주입이 완료되는 시점에 실행된다. Kafka consumer는 Context 로딩이 끝난 후에 시작되므로, `@PostConstruct`로 변경하면 인덱스 초기화가 Kafka consumer 시작보다 반드시 먼저 완료된다.

```java
// 기존: ApplicationRunner implements
implements ApplicationRunner

// 개선: @PostConstruct
@PostConstruct
public void init() {
    // 인덱스 초기화 로직
}
```

---

## ES 장애 대응 — Circuit Breaker + DB Fallback + 자동 복구

ES가 다운되면 검색 API 전체가 500 에러를 반환한다. 서비스가 완전히 멈춘다. 이 문제를 해결하기 위해 Circuit Breaker + DB Fallback 구조를 도입했다.

### 전체 흐름

```
[정상 상태]
검색 요청 → ES 조회 → 응답

[ES 장애]
검색 요청 → ES 호출 실패 누적
         → Circuit OPEN → DB 조회로 자동 fallback → 응답

상품 등록 → OutboxEvent 저장 → Kafka 발행 → ES 색인 실패
         → OutboxEvent.status = FAILED

[ES 복구]
Circuit HALF-OPEN → ES 3회 시도 성공 → Circuit CLOSED
         → ElasticsearchCircuitBreakerEventListener 감지
         → FAILED 상태 OutboxEvent만 PENDING으로 리셋
         → OutboxPublisher 스케줄러(1초)가 자동 픽업 → Kafka 재발행 → ES 재색인
```

### Circuit Breaker 설정

```yaml
resilience4j:
  circuitbreaker:
    instances:
      elasticsearchCB:
        slidingWindowSize: 10
        minimumNumberOfCalls: 5
        failureRateThreshold: 50        # 실패율 50% 이상 → OPEN
        waitDurationInOpenState: 30s    # OPEN 유지 30초 후 HALF-OPEN
        permittedNumberOfCallsInHalfOpenState: 3
        automaticTransitionFromOpenToHalfOpenEnabled: true
```

### DB Fallback
<img width="872" height="284" alt="image" src="https://github.com/user-attachments/assets/4d419185-b2af-4182-9eeb-87b8bb835c26" />

`searchAll()` / `searchMy()`에 `@CircuitBreaker`를 적용하고 ES 실패 시 DB로 fallback하는 메서드를 추가했다.

```java
@Override
@CircuitBreaker(name = "elasticsearchCB", fallbackMethod = "searchAllFallback")
public SearchProductResponseDto searchAll(SearchProductRequestDto requestDto) {
    // ES 조회 (기존 로직 유지)
}

private SearchProductResponseDto searchAllFallback(SearchProductRequestDto requestDto, Throwable t) {
    log.warn("ES 장애 감지 — DB fallback 실행. 원인: {}", t.getMessage());
    // DB 조회로 대체 (title 검색만 가능, description 검색 불가)
}
```

ES는 title + description 둘 다 검색하지만 DB fallback은 title만 검색한다. 어디까지나 서비스 중단을 막기 위한 임시 처리이므로 기능 제한은 허용 범위다.

### ES 복구 시 자동 재색인

전체 재색인(`migrateToEs()`)은 상품 수에 비례한 DB + 서비스 + ES 동시 부하 스파이크가 발생한다. 그래서 FAILED 상태의 Outbox 이벤트만 PENDING으로 리셋하는 방식을 선택했다.

```java
// OutboxEvent
public void resetForRetry() {
    this.status = OutboxStatus.PENDING;
    this.retryCount = 0;  // 5회 재시도 기회 새로 보장
}
```

Circuit Breaker가 CLOSED 상태로 전환되는 이벤트를 구독해 자동으로 트리거한다. Resilience4j 내부 스레드 블로킹을 방지하기 위해 `@Async`로 별도 스레드에서 실행한다.

---

## ProductDocument 매핑 명세

```java
@Document(indexName = "products")
@Setting(settingPath = "elasticsearch/product-settings.json")
public class ProductDocument {

    @Id
    private String id;                                          // UUID

    @Field(type = FieldType.Text, analyzer = "nori")
    private String title;                                       // nori 형태소 분석

    @Field(type = FieldType.Text, analyzer = "nori")
    private String description;

    @Field(type = FieldType.Keyword)
    private String sellerId;                                    // 토크나이징 불필요

    @Field(type = FieldType.Keyword)
    private String sellerName;

    @Field(type = FieldType.Keyword)
    private String thumbnailPath;

    @Field(type = FieldType.Boolean)
    private boolean deleted;

    @Field(type = FieldType.Date, format = DateFormat.date_hour_minute_second)
    private LocalDateTime regDt;                                // 명시 안 하면 날짜 정렬이 사전순으로 동작
}
```

### 인덱스 설정 (product-settings.json)

| 설정 | 값 | 이유 |
|------|----|------|
| `number_of_shards` | 1 | 소규모 데이터, 생성 후 변경 불가이므로 명시 |
| `number_of_replicas` | 0 | 단일 노드 dev — 복제본 설정 시 yellow 상태 방지 |
| `refresh_interval` | 1s | 기본값 명시 |
| `max_result_window` | 10000 | 무한 페이징 방지 |

---

## 배운 것

**Dynamic Mapping은 편리하지만 위험하다.** 한 번 잘못 고착된 매핑은 변경이 불가능하고 ES 디스크에 영속화된다. nori analyzer처럼 커스텀 세팅이 필요한 경우엔 반드시 명시적 매핑을 먼저 생성해야 한다.

**ES 초기화 로직은 ES 전용으로 분리해야 한다.** JPA ddl-auto 같은 다른 저장소 설정에 묶으면 양쪽 생명주기가 충돌한다.

**Kafka consumer보다 먼저 실행되어야 한다.** `ApplicationRunner` 대신 `@PostConstruct`를 써야 초기화 순서를 보장할 수 있다.

**ES는 검색 전용 복사본이다.** PostgreSQL이 source of truth고, ES는 그 복사본이다. ES가 다운되어도 DB는 정상 저장되어야 하고, 복구 후 재색인이 가능해야 한다. 이 원칙을 지키면 ES 장애가 서비스 전체 장애로 번지지 않는다.

---

# S3 파일 업로드를 도입하기까지
                                              
  ## 왜 이 설계가 필요했나                

  상품 등록 시 이미지를 서버를 통해 전송하면 서버 메모리·트래픽 부담이 커진다.                                                                                                                                                                                                                     
  클라이언트가 S3에 직접 업로드하되, 서버가 업로드 권한을 제한적으로 발급하는
  **Presigned URL 방식**을 채택했다.                                                                                                                                                                                                                                                               
                                                                                                                                                                                                                                                                                                   
  ---                                     
                                                                                                                                                                                                                                                                                                   
  ## 흐름 한눈에 보기                                                                                                                                                                                                                                                                              
                                                                                                                                                                                                                                                                                                   
```
  Client → [1] POST /files/upload-request                                                                                                                                                                                                                                                          
               ↓  
           Product Service: DB에 PENDING 상태 file 저장                                                                                                                                                                                                                                            
           S3Uploader: Presigned PUT URL 발급 (contentType 서명 포함)
               ↓ URL 반환                     
  Client → [2] PUT {presignedUrl} (직접 S3 업로드)
               ↓                                                                                                                                                                                                                                                                                   
  Client → [3] PATCH /files/{fileId}/complete                                                                                                                                                                                                                                                      
               ↓                                                                                                                                                                                                                                                                                   
           Product Service: S3 headObject로 size·contentType 검증                                                                                                                                                                                                                                  
           → 성공: status = SUCCESS                                                                                                                                                                                                                                                                
           → 실패: status = FAIL, S3 객체 즉시 삭제
```
                                              
  ---                                                                                                                                                                                                                                                                                              
                  
  ## 핵심 설계 결정                                                                                                                                                                                                                                                                                
                                          
  ### 1. contentType을 Presigned URL 서명에 포함                                                                                                                                                                                                                                                   
                                                                                                                                                                                                                                                                                                   
  AWS SDK v2는 presignPost를 지원하지 않아서 Presigned PUT을 쓴다.
  PUT 서명 시 `contentType`을 포함시키면 클라이언트가 서명된 타입과 다른                                                                                                                                                                                                                           
  Content-Type으로 업로드할 경우 S3가 자체적으로 거부한다.
                                                                                                                                                                                                                                                                                                   
```java                                 
  .putObjectRequest(req -> req                                                                                                                                                                                                                                                                     
      .bucket(s3Properties.getBucket())                                                                                                                                                                                                                                                            
      .key(storagePath)                                                                                                                                                                                                                                                                            
      .contentType(contentType)   // 서명에 포함                                                                                                                                                                                                                                                   
  )
```
   
  ### 2. headObject로 사후 검증                                                                                                                                                                                                                                                                        
                                          
  S3 Presigned PUT은 파일 크기를 S3 레벨에서 강제할 수 없다.                                                                                                                                                                                                                                       
  업로드 완료 후 headObject로 실제 메타데이터를 조회해 size·contentType을                                                                                                                                                                                                                          
  서버에서 한 번 더 검증한다. 파일을 다운로드하지 않으므로 비용·지연이 최소화된다.
                                                                                                                                                                                                                                                                                                   
  ### 3. 트랜잭션과 롤백 전략                     
                                                                                                                                                                                                                                                                                                   
  completeUpload는 noRollbackFor = FileException.class를 설정한다.                                                                                                                                                                                                                                 
  검증 실패 시 confirmFail()로 상태를 FAIL로 바꿔야 하는데,                                                                                                                                                                                                                                        
  예외가 트랜잭션을 롤백하면 이 상태 변경도 함께 사라지기 때문이다.                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                                                   
  validateAndConfirm은 REQUIRES_NEW + noRollbackFor를 함께 사용한다.
  상품 등록 트랜잭션 안에서 호출되므로 파일 검증 실패가 상품 트랜잭션 전체를                                                                                                                                                                                                                       
  롤백시키면 안 된다. 별도 트랜잭션으로 격리해 파일 상태만 독립적으로 커밋한다.                                                                                                                                                                                                                    
                                                                                                                                                                                                                                                                                                   
  ### 4. S3 삭제는 트랜잭션 커밋 후                                                                                                                                                                                                                                                                    
                                                                                                                                                                                                                                                                                                   
  검증 실패 시 S3 객체를 삭제하는 시점을 @TransactionalEventListener(AFTER_COMMIT)으로 처리한다.                                                                                                                                                                                                   
  DB 커밋 전에 삭제하면, DB 롤백 시 S3에는 없고 DB에는 PENDING이 남는 불일치가 생긴다.                                                                                                                                                                                                             
                                                                                                                                                                                                                                                                                                   
  ```java         
  @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)                                                                                                                                                                                                                               
  public void handleFileCleanup(FileCleanupEvent event) {
      s3Uploader.deleteObject(event.storagePath());
  }
  ```                                            
                                                                                                                                                                                                                                                                                                   
  ### 5. 설정값 외부화                        
                                                                                                                                                                                                                                                                                                   
  허용 contentType 목록과 최대 파일 크기는 @ConfigurationProperties로 분리해                                                                                                                                                                                                                       
  코드 변경 없이 application.yml에서 관리한다.
                                                                                                                                                                                                                                                                                                   
```yaml
file:
  upload:
    allowed-content-types:
      - image/jpeg
      - image/png
    max-file-size: 10485760  # 10MiB
```

---

## 잔여 PENDING 파일 정리

업로드 요청 후 완료 API를 호출하지 않은 파일이 `PENDING` 상태로 남을 수 있다.

매일 새벽 3시 스케줄러가 24시간 이상 `PENDING` 상태인 파일을 일괄 `FAIL` 처리하고  
S3에서 삭제한다.

대량 데이터 처리 시에는 `Stream` + `@QueryHints(HINT_FETCH_SIZE = 1000)`를 사용하여  
메모리에 모든 데이터를 한꺼번에 적재하지 않고 처리한다.

---

## 허용 MIME 타입 / 크기 제한

| 항목 | 값 |
|---|---|
| 허용 타입 | `image/jpeg`, `image/png` |
| 최대 크기 | `10 MiB (10,485,760 bytes)` |
| Presigned URL 유효시간 | S3 설정값 기준 (분 단위) |
