# User 서비스 인증 설계                                                                 
                                                                                                                                                                                                                                                                              
  # 1. BCrypt 병목 — 트랜잭션 분리로 개선                                                                                                                                                                                                                                     
                                                                                                                                                                                                                                                                              
  ## 문제                                                                                                                                                                                                                                                                     
                                                                                                                                                                                                                                                                              
  로그인 요청이 몰릴 때 응답 지연이 발생했다.                                                                                                                                                                                                                                 
   
  원인은 BCrypt 비밀번호 검증이었다.                                                                                                                                                                                                                                          
  BCrypt는 의도적으로 느리게 설계된 알고리즘으로 검증에 200~300ms가 소요된다.
  기존에는 `@Transactional` 안에서 BCrypt를 실행했기 때문에                                                                                                                                                                                                                   
  BCrypt가 실행되는 동안 DB 커넥션이 점유된 채 유지됐다.                                                                                                                                                                                                                      
                                                                                                                                                                                                                                                                              
  HikariCP 최대 커넥션이 20개인 환경에서 동시 로그인 요청이 몰리면 커넥션 풀이 BCrypt 대기 중인 요청들에게 묶여
  다른 API 전체의 응답 지연으로 이어졌다.
                                                                                                                                                                                                                                                                              
  ## 개선 — NOT_SUPPORTED + LoginWriter 분리                                                                                                                                                                                                                                  
                                                                                                                                                                                                                                                                              
  `AuthService.login()`에 `@Transactional(propagation = NOT_SUPPORTED)`를 적용했다.                                                                                                                                                                                           
                                                                                                                                                                                                                                                                              
  트랜잭션 없이 실행되므로 BCrypt 수행 중 DB 커넥션을 점유하지 않는다.                                                                                                                                                                                                        
  DB 쓰기는 BCrypt 검증이 끝난 후 `LoginWriter.commitLoginWrites()`에서만 열린다.                                                                                                                                                                                             
                                                                                                                                                                                                                                                                              
  ```             
  AuthService.login()  ← @Transactional(NOT_SUPPORTED)
    1. UserRepository.findByEmailAndSocialType()   ← Spring Data 자체 TX (즉시 반납)
    2. BCrypt 검증 (~200~300ms)                    ← DB 커넥션 미점유
    3. isNewDevice 판별
    4. 토큰 생성
    5. LoginWriter.commitLoginWrites()              ← 여기서만 TX 열림
         user.updateRefreshToken()
         user.updateLastLogin()
    6. Redis write (write CB 경유)
    7. 새 기기 알림 (비동기)
  ```                                                                                                                                                                                                                                                                         




  ## 모니터링으로 확인                                                                                                                                                                                                                                                        
                  
  개선 전후를 로컬이 아닌 **실제 prod 환경**에서 검증했다.                                                                                                                                                                                                                    
   
  prod에서 Prometheus + Grafana를 통해 HikariCP 커넥션 사용량과 로그인 API 응답 시간을 모니터링했으며,
  트랜잭션 분리 적용 후 동시 요청 상황에서 커넥션 점유 시간이 줄어들고 응답 지연이 개선된 것을 수치로 확인했다.                                                                                                                                                                                                                           
<br><br/><br><br/>
  # 2. RTR — 토큰 탈취 대응

  ## RTR이란                                                                                                                                                                                                                                                                  
   
  Refresh Token Rotation의 약자로,                                                                                                                                                                                                                                            
  재발급 시 Refresh Token도 함께 교체하는 방식이다.
                                                                                                                                                                                                                                                                              
  이미 사용된 Refresh Token이 다시 제출되면                                                                                                                                                                                                                                   
  누군가 탈취한 토큰을 재사용하는 시도로 간주하고                                                                                                                                                                                                                             
  해당 계정의 모든 토큰을 즉시 무효화한다.                                                                                                                                                                                                                                    
                  

  ## 구현의 핵심 — noRollbackFor                                                                                                                                                                                                                                              
                  
  RTR 감지 시 예외를 던지면서도 DB write는 반드시 커밋되어야 한다.                                                                                                                                                                                                            
                  
  기본적으로 예외가 발생하면 트랜잭션이 rollback된다.                                                                                                                                                                                                                         
  `forceLogout()`과 `refreshToken = null` 처리도 같이 rollback되면
  탈취된 토큰이 무효화되지 않은 채 401만 응답하는 상황이 생긴다.                                                                                                                                                                                                              
                                                                                                                                                                                                                                                                              
  `@Transactional(noRollbackFor = AuthException.class)`로                                                                                                                                                                                                                     
  예외가 발생해도 DB write는 rollback 없이 커밋되도록 보장한다.

  ```java
  @Transactional(noRollbackFor = AuthException.class)
  public TokenResult reissue(String refreshToken) {

      // stored != 제출된 RT → RTR 감지
      if (!stored.equals(refreshToken)) {
          user.forceLogout();            // forceLogoutAt = now() — rollback되면 안 됨
          user.updateRefreshToken(null); // refreshToken = null  — rollback되면 안 됨
          executeWriteWithCb(() -> redisTemplate.opsForValue().set(
              FORCE_LOGOUT_PREFIX + userId, ...
          ));
          throw new AuthException(SUSPECTED_TOKEN_THEFT);  // 401 응답
      }
  }
  ```                                                                                                                                                                                                                                                                         




  ## 탈취 감지 이후 흐름                                                                                                                                                                                                                                                      
   
  RTR이 감지되면 `forceLogoutAt`이 DB에 기록된다.                                                                                                                                                                                                                             
  Gateway가 이 계정의 Access Token을 검증할 때 (Redis CB 정상 또는 OPEN 시 fallback 모두)
  `tokenIssuedAt <= forceLogoutMillis`이면 토큰을 차단한다.                                                                                                                                                                                                                   
                                                                                                                                                                                                                                                                              
  ```                                                                                                                                                                                                                                                                         
  RTR 감지
    → DB: user.forceLogoutAt = now()
    → DB: user.refreshToken = null
    → Redis: force_logout:{userId} = epochMillis
    → Redis: DELETE refresh:{userId}
    → 401 SUSPECTED_TOKEN_THEFT

  이후 모든 Access Token 요청
    → Gateway: tokenIssuedAt <= forceLogoutAt → 차단
  ```                                                                                                                                                                                                                                                                         
   
  즉 탈취된 Access Token이 아직 만료되지 않았더라도 `forceLogoutAt` 기준으로 이전에 발급된 토큰은 전부 차단된다.
                                                                                                                                                                                                                                                                              
  ## 새 기기 감지 + 토큰 탈취 신고                                                                                                                                                                                                                                            
                                                                                                                                                                                                                                                                              
  로그인 시 IP / User-Agent 변경을 감지하면 보안 알림 이메일을 비동기로 발송한다.
                                                                                                                                                                                                                                                                              
  이메일에 포함된 링크를 클릭하면 `report-theft` API가 호출되어 RTR 감지와 동일하게 `forceLogout()`이 실행된다.                                                                                                                                                                                                                             
                                                                                                                                                                                                                                                                              
  한 가지 주의할 점은 `isNewDevice` 판별 시점이다.
  `loginWriter.commitLoginWrites()`가 `lastLoginIp`를 갱신하므로                                                                                                                                                                                                              
  **반드시 commitLoginWrites 이전에** 판별해야 한다.                                                                                                                                                                                                                          
  이후에 판별하면 항상 동일 기기로 나와 새 기기 감지가 동작하지 않는다.                                                                                                                                                                                                       
<br><br/><br><br/>

  # 3. Redis 장애 대응 — Circuit Breaker

  read / write를 분리해 두 개의 CB를 운용한다.                                                                                                                                                                                                                                
   
  ```java
  // redis-read
  slidingWindowSize: 1 / minimumNumberOfCalls: 1
  failureRateThreshold: 60%   // 1번 실패 → 즉시 OPEN
  waitDurationInOpenState: 20s

  // redis-write
  slidingWindowSize: 1 / minimumNumberOfCalls: 1
  failureRateThreshold: 80%   // 1번 실패 → 즉시 OPEN
  waitDurationInOpenState: 30s
  ```
                                                                                                                                                                                                                                                                              
  **분리한 이유**: write 장애는 정합성 문제, read 장애는 가용성 문제로 성격이 다르다.                                                                                                                                                                                         
   
  | 구분 | CB OPEN 시 처리 |                                                                                                                                                                                                                                                  
  |------|-----------------|
  | read | null 반환 → DB fallback (reissue: user.getRefreshToken()) |                                                                                                                                                                                                        
  | write | 예외 삼키고 스킵 → DB는 이미 커밋된 상태 |                                                                                                                                                                                                                        
                                                                                                                                                                                                                                                                              
  **예외 — theft_report 조회**                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                              
  `theft_report:{token}`은 Redis에만 저장되는 데이터다.
  DB fallback이 없으므로 read CB OPEN 시 `THEFT_REPORT_TOKEN_EXPIRED(401)`을 반환한다.                                                                                                                                                                                        
  Redis 의존도가 높은 유일한 케이스이며, 보안 기능이라 fail-open보다 fail-closed가 맞다고 판단했다.                                                                                                                                                                           
<br><br/><br><br/>                                                                                                                                                                                                                                                                    
                                                                                                                                                                                                                                                            
  # 4. OAuth2 state 저장 — Redis 장애 시 HMAC 쿠키 Fallback

  ## 기본 설계

  STATELESS 세션에서 OAuth2 인증 요청 state를 관리하기 위해 Redis 서버사이드 저장 방식으로 직접 구현했다.

  Spring Security 기본 구현(`HttpSessionOAuth2AuthorizationRequestRepository`)은 세션 기반이라 동작하지 않고,
  쿠키 기반 대안은 `SerializationUtils`를 사용해 역직렬화 RCE 취약점에 노출된다.

  ```
  state 저장:
    OAuth2AuthorizationRequest
      → OAuth2AuthorizationRequestDto (Jackson JSON)
      → Redis: oauth2:state:{state} 저장 (TTL: 60초)
      → 쿠키: state 값(조회 키)만 저장

  state 조회:
    쿠키에서 state 추출 → Redis 조회 → JSON → DTO → OAuth2AuthorizationRequest 재구성
  ```                                                                                                                                                                                                                                                                         


  ## Redis 장애 시 Fallback — HMAC 서명 쿠키

  Redis가 다운되면 소셜 로그인 자체가 불가능해지는 문제가 있다.

  이를 해결하기 위해 Redis 저장 실패 시 state 전체를 쿠키에 직접 담는 fallback을 구현했다.
  단, 쿠키 직접 저장은 변조 위험이 있으므로 HMAC으로 서명한다.

  ```
  Redis 장애 시:
    JSON → Base64 인코딩
    HMAC-SHA256(Base64, jwtSecret) 계산
    쿠키: "fb:{Base64}.{HMAC}" 저장

  조회 시:
    "fb:" 접두사 감지 → fallback 쿠키
    HMAC 재계산 → 불일치 시 변조로 판단하고 null 반환
    일치 시 Base64 디코딩 → JSON → DTO → OAuth2AuthorizationRequest
  ```                                                                                                                                                                                                                                                                         


  HMAC 서명에 JWT secret을 재사용하므로 별도 키 관리 없이 변조 감지가 가능하다.

  `OAuth2AuthorizationRequestDto`를 별도로 만든 이유는
  `OAuth2AuthorizationRequest`가 Jackson 역직렬화가 불가능한 구조이기 때문이다.



                                                                                                                                                                                                                                          
  ## Access Token 전달 — URL Fragment

  소셜 로그인은 OAuth2 인증 완료 후 반드시 브라우저 리다이렉트가 발생한다.
  `OAuth2SuccessHandler`에서 응답 body를 직접 쓸 수 없다.

  URL fragment(`#token=accessToken`)를 선택했다.
  fragment는 서버 로그에 남지 않고 리다이렉트 시 서버로 전송되지 않는다.

  ```
  OAuth2SuccessHandler
    → Refresh Token: HttpOnly Cookie (SameSite=Strict, path=/api/v1/auth)
    → Access Token: {redirectUri}#token={accessToken} 리다이렉트

  [Vue]
    window.location.hash에서 Access Token 추출
    → Pinia 저장
    → history.replaceState()로 URL 정리
  ``` 