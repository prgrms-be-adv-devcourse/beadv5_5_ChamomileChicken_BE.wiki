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


# 3. Redis 장애 대응 — Circuit Breaker + DB Fallback                                                                                                                                                                                                                        
                                                                                                                                                                                                                                                                              
  ## 기존 설계의 문제                                                                                                                                                                                                                                                         
   
  초기에는 Refresh Token과 Blacklist를 Redis에만 저장했다.                                                                                                                                                                                                                    
                  
  이 구조에서 Redis가 다운되면 모든 토큰 검증이 불가능해져                                                                                                                                                                                                                    
  인증 자체가 막히고 서비스 전체가 다운되는 상황이 발생했다.
                                                                                                                                                                                                                                                                              
  Redis 지연이 길어지면 인증 대기가 쌓여                                                                                                                                                                                                                                      
  서버 전체 성능이 함께 저하되는 문제도 있었다.                                                                                                                                                                                                                               
                                                                                                                                                                                                                                                                              
  Redis 장애가 곧 서버 장애로 전파되는 구조였다.




  ## 해결 — DB-first + 3단 레이어 Fallback

  Refresh Token과 Blacklist를 **DB와 Redis 양쪽에 저장**하는 방식으로 전환했다.                                                                                                                                                                                               
   
  Redis는 캐시 역할이고 DB가 source of truth다.                                                                                                                                                                                                                               
  Redis가 다운되어도 DB를 통해 인증을 이어갈 수 있다.
                                                                                                                                                                                                                                                                              
  ```             
  [Gateway] Redis blacklist 조회
      → Redis CB OPEN
          → User 서비스 내부 API 호출 (GET /api/v1/auth/internal/token-status)
              → DB 조회 (TokenBlacklist + User.forceLogoutAt)
                  → Caffeine 60초 캐시 적용
                    (Gateway 다중 노드에서 반복 요청 시 DB 부하 방지)
  ```                                                                                                                                                                                                                                                                         
             
     
                                                                                                                                                                                                                                                                
                  
  ## CB 설정을 극단적으로 잡은 이유

  CB 설정을 느슨하게 두면 CB가 열리기 전까지                                                                                                                                                                                                                                  
  Redis 실패 응답이 클라이언트에게 503으로 그대로 전달되고
  클라이언트가 retry를 해야만 정상 응답을 받을 수 있었다.                                                                                                                                                                                                                     
                                                                                                                                                                                                                                                                              
  이를 방지하기 위해 **1번 실패 시 즉시 OPEN → fallback으로 전환**되도록 설정했다.                                                                                                                                                                                            
                                                                                                                                                                                                                                                                              
  **Gateway CB (redis-auth)**                                                                                                                                                                                                                                                 
                  
  ```yaml                                                                                                                                                                                                                                                                     
  sliding-window-size: 3
  minimum-number-of-calls: 1
  failure-rate-threshold: 34%   # 3번 중 1번 실패(33%) → 즉시 OPEN
  wait-duration-in-open-state: 30s
  permitted-number-of-calls-in-half-open-state: 2
  ```
                                                                                                                                                                                                                                                                              
  **User 서비스 CB (redis-read / redis-write)**                                                                                                                                                                                                                               
   
  ```java                                                                                                                                                                                                                                                                     
  // read
  slidingWindowSize: 1
  minimumNumberOfCalls: 1
  failureRateThreshold: 60%   // 1번 실패 = 100% > 60% → 즉시 OPEN
  waitDurationInOpenState: 20s

  // write
  slidingWindowSize: 1
  minimumNumberOfCalls: 1
  failureRateThreshold: 80%   // 1번 실패 = 100% > 80% → 즉시 OPEN
  waitDurationInOpenState: 30s
  ```
     
         


  ## read / write CB를 분리한 이유

  장애 성격이 다르기 때문이다.                                                                                                                                                                                                                                                
   
  | 구분 | 장애 성격 | CB OPEN 시 처리 |                                                                                                                                                                                                                                      
  |------|-----------|-----------------|
  | read | 가용성 저하 | null 반환 → DB fallback으로 조회 |                                                                                                                                                                                                                   
  | write | 정합성 저하 | skip → DB는 이미 저장된 상태이므로 기능 영향 없음 |                                                                                                                                                                                                 
                                                                                                                                                                                                                                                                              
  write는 항상 DB에 먼저 저장한 뒤 Redis에 저장하므로                                                                                                                                                                                                                         
  Redis write가 실패해도 DB는 정상 상태가 보장된다.                                                                                                                                                                                                                           
                                                                                                                                                                                                                                                                              


                                                                                                                                                                                                                                                                              
  ## 전체 흐름 요약

  **정상 상태**                                                                                                                                                                                                                                                               
   
  ```                                                                                                                                                                                                                                                                         
  Redis blacklist 조회 → 차단 or 통과
  ```                                                                                                                                                                                                                                                                         
   
  **Gateway Redis CB OPEN**
  
  ```
  RedisCircuitOpenException 발생
      → TokenStatusClient.check()
          GET /api/v1/auth/internal/token-status
          헤더: X-Token, X-User-Id, X-Token-Iat, X-Internal-Secret
          timeout: 3s, 1회 retry (100ms delay)
      → User 서비스: DB로 블랙리스트 + forceLogout 검증
      → 결과 Caffeine 캐시 (TTL: 60초)
  ```                                                                                                                                                                                                                                                                         

  **User 서비스 Redis read CB OPEN**                                                                                                                                                                                                                                          
   
  ```
  reissue() 요청
      → Redis 조회 실패 → null 반환
      → DB에서 User.refreshToken 직접 조회
      → 이후 RTR 검증 정상 진행
  ```                                                                                                                                                                                                                                                                         
                  
  **User 서비스 Redis write CB OPEN**                                                                                                                                                                                                                                         
                  
  ```
  로그인 / 재발급 / 로그아웃
      → DB 저장 완료 (이미 커밋됨)
      → Redis write skip → 로그 기록 후 정상 응답