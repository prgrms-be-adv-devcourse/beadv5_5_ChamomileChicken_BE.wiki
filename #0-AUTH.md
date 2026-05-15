# API Gateway 인증/인가 설계                                                                                                                                                                                                                                                
                                                                                                                                                                                                                                                                              
  ## 화이트리스트·RBAC 관리 방식의 진화
                                                                                                                                                                                                                                                                              
  인증 예외 경로와 역할 기반 접근 제어 정책을 어떻게 관리할 것인지가 처음부터 고민이었다.                                                                                                                                                                                     
   
  ### 1단계: RouteConfig 하드코딩                                                                                                                                                                                                                                             
                  
  처음에는 RouteConfig 클래스에 인증 예외 경로를 직접 작성했다.                                                                                                                                                                                                               
  경로가 하나 추가될 때마다 코드를 수정하고 전체를 재빌드·재배포해야 했다.
                                                                                                                                                                                                                                                                              
  ### 2단계: Flyway + SQL로 DB 관리
                                                                                                                                                                                                                                                                              
  DB에 경로 정보를 저장하면 코드 수정 없이 경로를 추가할 수 있다고 생각했다.                                                                                                                                                                                                  
  하지만 애플리케이션이 시작할 때 DB에서 경로를 읽어오는 구조라 여전히 재배포가 필요했다.
  거기에 DB 의존성까지 추가됐다.                                                                                                                                                                                                                                              
                                                                                                                                                                                                                                                                              
  ### 3단계: ConfigMap + GitHub Workflow                                                                                                                                                                                                                                      
                                                                                                                                                                                                                                                                              
  결론은 YAML 파일로 정책을 관리하고 k3s ConfigMap으로 마운트하는 방식이었다.                                                                                                                                                                                                 
   
  | 환경 | 로드 방식 | 반영 방법 |                                                                                                                                                                                                                                            
  |------|-----------|-----------|
  | dev | classpath:gateway-rules.yml | 앱 재시작 |                                                                                                                                                                                                                           
  | prod | ConfigMap 볼륨 마운트 (/etc/config) | kubectl apply + 롤링 재시작 |                                                                                                                                                                                                
                                                                                                                                                                                                                                                                              
  prod에서는 `.github/k3s/gateway-rules-config.yml`을 수정해 dev 브랜치에 push하면                                                                                                                                                                                            
  GitHub Actions가 파일 변경을 감지해 자동으로 ConfigMap을 적용하고 api-gateway-service를 재시작한다.                                                                                                                                                                         
                                                                                                                                                                                                                                                                              
  gateway-rules-config.yml 수정 → dev push
    → GitHub Actions 트리거                                                                                                                                                                                                                                                   
    → kubectl apply -f gateway-rules-config.yml
    → kubectl rollout restart deployment/api-gateway-service                                                                                                                                                                                                                  
   
  이미지 재빌드 없이 라우팅·권한 정책만 교체된다.                                                                                                                                                                                                                             
                                                                                                                                                                                                                                                                              
  ---                                                                                                                                                                                                                                                                         
                                                                                                                                                                                                                                                                              
  ## RBAC 매칭 전략                                                                                                                                                                                                                                                           
                  
  RBAC 정책 파일에서 경로 패턴이 여러 개 매칭될 수 있다.                                                                                                                                                                                                                      
   
  예를 들어 `/api/v1/products/*`와 `/api/v1/products/my`가 모두 등록된 상태에서                                                                                                                                                                                               
  `GET /api/v1/products/my` 요청이 들어오면 두 패턴에 모두 매칭된다.
                                                                                                                                                                                                                                                                              
  이 경우 **패턴 길이 기준 내림차순 정렬** 후 가장 구체적인 정책 하나를 선택한다.                                                                                                                                                                                             
  `/api/v1/products/my`가 더 길므로 SELLER 전용 정책이 적용된다.                                                                                                                                                                                                              
                                                                                                                                                                                                                                                                              
  정책이 없는 경로는 인증만 통과하면 허용한다. 역할 제한이 필요한 경로만 정책 파일에 추가하면 된다.                                                                                                                                                                           
                                                                                                                                                                                                                                                                              
  ---                                                                                                                                                                                                                                                                         
                  
  ## enrichIfAuthenticated — 화이트리스트 경로의 선택적 인증                                                                                                                                                                                                                  
   
  화이트리스트 경로는 JWT 없이도 통과하지만, JWT가 있으면 user context를 주입하는 편이 낫다.                                                                                                                                                                                  
  상품 목록 조회는 비로그인도 가능하지만 로그인 상태라면 개인화된 응답을 줄 수 있다.
                                                                                                                                                                                                                                                                              
  `enrichIfAuthenticated()`는 화이트리스트 경로에서 유효한 JWT가 있을 때만                                                                                                                                                                                                    
  `X-User-Id`, `X-User-Role` 헤더를 주입한다.                                                                                                                                                                                                                                 
                                                                                                                                                                                                                                                                              
  Redis 또는 CB 장애 시에는 인증 없이 통과한다 **(fail-open)**.                                                                                                                                                                                                               
  이 경로는 인증이 필수가 아니므로 가용성을 우선했다.
                                                                                                                                                                                                                                                                              
  ---             
                                                                                                                                                                                                                                                                              
  ## Redis 장애 대응 — CB + TokenStatusClient fallback                                                                                                                                                                                                                        
   
  Gateway의 Redis 블랙리스트 조회는 Circuit Breaker로 보호된다.                                                                                                                                                                                                               
  CB가 OPEN 상태가 되면 User 서비스의 내부 API로 fallback한다.
                                                                                                                                                                                                                                                                              
  [정상]                                                                                                                                                                                                                                                                      
  Redis blacklist 조회 → 차단 or 통과                                                                                                                                                                                                                                         
                                                                                                                                                                                                                                                                              
  [장애 - CB OPEN]                                                                                                                                                                                                                                                            
  RedisCircuitOpenException 발생
    → TokenStatusClient.check()                                                                                                                                                                                                                                               
        GET /api/v1/auth/internal/token-status
        헤더: X-Token, X-User-Id, X-Token-Iat, X-Internal-Secret                                                                                                                                                                                                              
    → User 서비스 DB 기준으로 유효성 판단                                                                                                                                                                                                                                     
                                                                                                                                                                                                                                                                              
  한 가지 설계 포인트: `enrichIfAuthenticated`에서의 Redis 조회는 실패해도 fail-open 처리한다.                                                                                                                                                                                
  인증이 필수인 일반 경로의 Redis 조회 실패는 fallback → User 서비스로 확인한다.                                                                                                                                                                                              
  같은 Redis 장애 상황에서도 경로의 성격에 따라 다르게 동작한다.