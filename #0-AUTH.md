# API Gateway 인증/인가 설계                                                                                                                                                                                                                                                
   
  # 1. 화이트리스트·RBAC 관리 방식의 진화                                                                                                                                                                                                                                     
                  
  인증 예외 경로와 역할 기반 접근 제어 정책을 어떻게 관리할 것인지가 처음부터 고민이었다.                                                                                                                                                                                     
                  
  ## 1단계 — RouteConfig 하드코딩                                                                                                                                                                                                                                             
                  
  처음에는 `RouteConfig` 클래스에 인증 예외 경로를 직접 작성했다.                                                                                                                                                                                                             
                  
  경로가 하나 추가될 때마다 코드를 수정해야 했고,                                                                                                                                                                                                                             
  전체 애플리케이션을 다시 빌드·재배포해야 했다.
                                                                                                                                                                                                                                                                              
  ## 2단계 — Flyway + SQL 기반 관리                                                                                                                                                                                                                                           
                                                                                                                                                                                                                                                                              
  이후에는 DB에 경로 정보를 저장하는 방식을 고려했다.                                                                                                                                                                                                                         
                  
  코드 수정 없이 경로를 추가할 수 있다는 장점은 있었지만,                                                                                                                                                                                                                     
  애플리케이션 시작 시 DB에서 경로를 읽어오는 구조였기 때문에
  여전히 재배포 또는 재시작이 필요했다.                                                                                                                                                                                                                                       
                  
  또한 Gateway가 정책 관리를 위해 DB에 의존하게 되는 문제도 생겼다.                                                                                                                                                                                                           
                  
  ## 3단계 — ConfigMap + GitHub Actions                                                                                                                                                                                                                                       
                  
  최종적으로는 YAML 기반 정책 파일을 Kubernetes ConfigMap으로 마운트하는 구조를 선택했다.                                                                                                                                                                                     
                  
  | 환경 | 로드 방식 | 반영 방법 |                                                                                                                                                                                                                                            
  |------|-----------|-----------|
  | dev | `classpath:gateway-rules.yml` | 앱 재시작 |                                                                                                                                                                                                                         
  | prod | ConfigMap Volume Mount (`/etc/config`) | `kubectl apply` + Rolling Restart |                                                                                                                                                                                       
                                                                                                                                                                                                                                                                              
  prod 환경에서는                                                                                                                                                                                                                                                             
  `.github/k3s/gateway-rules-config.yml` 수정 후 `dev` 브랜치에 push하면                                                                                                                                                                                                      
  GitHub Actions가 변경을 감지해 자동으로 ConfigMap을 반영한다.                                                                                                                                                                                                               
                  
  ```text
  gateway-rules-config.yml 수정 → dev push
      → GitHub Actions 트리거
      → kubectl apply -f gateway-rules-config.yml
      → kubectl rollout restart deployment/api-gateway-service
  ```                                                                                                                                                                                                                                                                         
                  
  이를 통해 이미지 재빌드 없이                                                                                                                                                                                                                                                
  라우팅 정책 및 권한 정책만 독립적으로 교체할 수 있게 되었다.
 <br><br/><br><br/>


  # 2. RBAC 매칭 전략                                                                                                                                                                                                                                                         
                                                                                                                                                                                                                                                                              
  RBAC 정책 파일에서는 하나의 요청 경로가 여러 패턴과 동시에 매칭될 수 있다.                                                                                                                                                                                                  
                  
  예를 들어 아래와 같은 정책이 존재한다고 가정한다.                                                                                                                                                                                                                           
                  
  ```text                                                                                                                                                                                                                                                                     
  /api/v1/products/*
  /api/v1/products/my
  ```
                                                                                                                                                                                                                                                                              
  이 상태에서 아래 요청이 들어오면:                                                                                                                                                                                                                                           
   
  ```http
  GET /api/v1/products/my
  ```

  두 패턴 모두 매칭된다.                                                                                                                                                                                                                                                      
   
  이 경우 정책 충돌을 방지하기 위해                                                                                                                                                                                                                                           
  **패턴 길이 기준 내림차순 정렬** 후 가장 구체적인 정책 하나만 선택한다.
                                                                                                                                                                                                                                                                              
  따라서 `/api/v1/products/my` 가 더 구체적인 정책으로 판단되어                                                                                                                                                                                                               
  `SELLER` 전용 정책이 적용된다.                                                                                                                                                                                                                                              
                                                                                                                                                                                                                                                                              
  정책이 존재하지 않는 경로는 인증만 통과하면 허용된다.                                                                                                                                                                                                                       
                                                                                                                                                                                                                                                                              
  즉, 역할 제한이 필요한 경로만 정책 파일에 명시적으로 추가하면 된다.                                                                                                                                                                                                         
 <br><br/><br><br/>


  # 3. enrichIfAuthenticated — 화이트리스트 경로의 선택적 인증                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                              
  화이트리스트 경로는 JWT 없이도 접근 가능하다.                                                                                                                                                                                                                               
   
  그러나 로그인 상태라면 단순히 통과시키는 것보다                                                                                                                                                                                                                             
  userId를 함께 전달하는 편이 더 유용한 경우가 있다.
                                                                                                                                                                                                                                                                              
  예를 들어 상품 상세 조회(`GET /api/v1/products/{productId}`)는 비로그인 사용자도 접근할 수 있지만,                                                                                                                                                                          
  로그인 상태라면 해당 조회가 유저 활동으로 기록되어 AI 추천 데이터로 축적된다.                                                                                                                                                                                               
                                                                                                                                                                                                                                                                              
  ```
  GET /api/v1/products/{productId}  ← whitelist 경로

  enrichIfAuthenticated()
    JWT 있음 → X-User-Id 주입
    JWT 없음 → 그냥 통과

  ProductService.searchById(productId, userId)
    userId != null → ProductViewedEvent 발행
                      → Kafka → AI 서비스 유저 활동 기록
    userId == null → 이벤트 없음
  ```                                                                                                                                                                                                                                                                         
                                                                                                                                                                                                                                                                              
  이를 위해 product 서비스의 상품 상세 컨트롤러는                                                                                                                                                                                                                             
  `@CurrentUser(required = false)`로 선언되어 있어 userId가 없어도 에러가 발생하지 않는다.
                                                                                                                                                                                                                                                                              
  `enrichIfAuthenticated()`는 Redis 또는 Circuit Breaker 장애 상황에서는                                                                                                                                                                                                      
  인증 실패로 처리하지 않고 그대로 요청을 통과시킨다 (`fail-open`).                                                                                                                                                                                                           
                                                                                                                                                                                                                                                                              
  화이트리스트 경로는 인증이 필수가 아니므로,                                                                                                                                                                                                                                 
  보안보다 가용성을 우선하는 방향으로 설계했다.                                                                                                                                                                                                                               
 <br><br/><br><br/>


  # 4. Redis 장애 대응 — Circuit Breaker + TokenStatusClient Fallback
                                                                                                                                                                                                                                                                              
  Gateway의 Redis 블랙리스트 조회는 Circuit Breaker로 보호된다.                                                                                                                                                                                                               
   
  CB가 `OPEN` 상태가 되면                                                                                                                                                                                                                                                     
  User 서비스의 내부 API를 통해 fallback 검증을 수행한다.

  ## 정상 흐름                                                                                                                                                                                                                                                                
   
  ```text                                                                                                                                                                                                                                                                     
  Redis blacklist 조회
      → 차단 또는 통과
  ```

  ## 장애 흐름 (CB OPEN)

  ```text
  RedisCircuitOpenException 발생
      → TokenStatusClient.check()

          GET /api/v1/auth/internal/token-status

          헤더:
          - X-Token
          - X-User-Id
          - X-Token-Iat
          - X-Internal-Secret

      → User 서비스 DB 기준으로 토큰 유효성 판단
  ```                                                                                                                                                                                                                                                                         
   
  ## 설계 포인트                                                                                                                                                                                                                                                              
                  
  같은 Redis 장애 상황이라도 경로의 성격에 따라 다르게 동작하도록 설계했다.

  ### `enrichIfAuthenticated()`                                                                                                                                                                                                                                               
   
  - 인증이 선택 사항인 화이트리스트 경로                                                                                                                                                                                                                                      
  - Redis 조회 실패 시 `fail-open`
  - 사용자 정보 주입만 생략하고 요청은 통과
                                                                                                                                                                                                                                                                              
  ### 일반 인증 필수 경로
                                                                                                                                                                                                                                                                              
  - 인증이 반드시 필요한 경로                                                                                                                                                                                                                                                 
  - Redis 조회 실패 시 fallback 수행
  - User 서비스 기준으로 토큰 유효성 재검증                                                                                                                                                                                                                                   
                  
  즉, 선택적 인증 경로는 **가용성 우선**, 인증 필수 경로는 **보안 우선** 전략으로 분리했다.