# 1. 서버 사양
- AWS EC2 t3.large
- AWS EC3 t3.medium
<br/>

# 2. 세미 배포
- 배포 방식 : Docker compose
<br/>

- t3.large
1. Java 기반 모듈 및 Frontend 소스
2. DB
3. KafKa
<br/>

## 2-1. Docker 및 Docker compose 설치
```
# Docker 란?
  애플리케이션을 컨테이너 형태로 실행하기 위한 도구.
  어디서 실행하든 똑같이 동작하게 만들기 위해 사용.

# Container 란?
  애플리케이션을 실행하기 위한 독립된 실행 환경.

# Docker compose 란?
  여러 Docker 컨테이너를 한 번에 관리하는 설정 파일.
  여러 Docker를 한 번에 쉽게 관리하려고 사용.
```
설치 방법은 아래와 같습니다.

### - Docker 설치
```
Ubuntu 기본 저장소의 docker.io 패키지는 최신 버전이 아닐 수 있습니다.

추후 Kubernetes(K8s) 및 최신 Docker 기능 사용을 위해
Docker 공식 저장소를 등록하여 최신 버전으로 설치하였습니다.
```

#### 1. 기존 docker.io 대신 Docker 공식 저장소 사용
```
sudo apt-get install ca-certificates curl gnupg lsb-release
```

#### 2. Docker GPG Key 등록
```
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | \
sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

#### 3. Docker Repository 등록
```
echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

#### 4. 패키지 목록 갱신
```
sudo apt-get update
```

#### 5. Docker 설치
```
sudo apt-get install docker-ce docker-ce-cli containerd.io \
docker-buildx-plugin docker-compose-plugin
```
### - Docker compose 설치




## 3. 파이널 배포
- 배포 방식 : Kubernetes(k3s 사용)
<br/>

- t3.large
1. Java 기반 모듈
2. Vue.js 기반 Frontend 소스
3. DB
4. Kafka
5. Redis
6. Elasticsearch
<br/>

- t3.medium
1. 모니터링
<br/>

## md path
01. K3s 설치 : [k3s-install.md](https://github.com/prgrms-be-adv-devcourse/beadv5_5_ChamomileChicken_BE/blob/dev/docs/12_k3s/k3s-install.md)
02. K3s 간단 개념 :  [k3s-concept.md](https://github.com/prgrms-be-adv-devcourse/beadv5_5_ChamomileChicken_BE/blob/dev/docs/12_k3s/k3s-concept.md)
03. Java 기반 모듈 yml : [k3s-yml.md](https://github.com/prgrms-be-adv-devcourse/beadv5_5_ChamomileChicken_BE/blob/dev/docs/12_k3s/k3s-yml.md)
04. 인프라 Data yml : [k3s-infra-data-yml-reference.md](https://github.com/prgrms-be-adv-devcourse/beadv5_5_ChamomileChicken_BE/blob/dev/docs/12_k3s/k3s-infra-data-yml-reference.md)
05. Gateway 화이트 리스트 ConfigMap : [gateway-rules-config-workflow.md](https://github.com/prgrms-be-adv-devcourse/beadv5_5_ChamomileChicken_BE/blob/dev/docs/12_k3s/gateway-rules-config-workflow.md)
06. 모듈 외부 접근 설정 yml : [k3s-ssl-ingress.md](https://github.com/prgrms-be-adv-devcourse/beadv5_5_ChamomileChicken_BE/blob/dev/docs/12_k3s/k3s-ssl-ingress.md)
07. K3s 서비스 배포 구조 : [k3s-service-deployment-structure.md](https://github.com/prgrms-be-adv-devcourse/beadv5_5_ChamomileChicken_BE/blob/dev/docs/12_k3s/k3s-service-deployment-structure.md)
08. 배포 스크립트 : [k3s-sh.md](https://github.com/prgrms-be-adv-devcourse/beadv5_5_ChamomileChicken_BE/blob/dev/docs/12_k3s/k3s-sh.md)
09. 환경 변수 적용 workflow : [deploy-env-workflow.md](https://github.com/prgrms-be-adv-devcourse/beadv5_5_ChamomileChicken_BE/blob/dev/docs/13_CICD/deploy-env-workflow.md)
10. Java 기반 모듈 배포 workflow : [k3s-cicd-final-guide.md](https://github.com/prgrms-be-adv-devcourse/beadv5_5_ChamomileChicken_BE/blob/dev/docs/13_CICD/k3s-cicd-final-guide.md)
11. gateway 화이트 리스트 적용 workflow : [gateway-rules-config-deploy.md](https://github.com/prgrms-be-adv-devcourse/beadv5_5_ChamomileChicken_BE/blob/dev/docs/13_CICD/gateway-rules-config-deploy.md)
12. 모듈 CI/CD 전체 설명(gateway 제외) : [service-cicd-optimization.md](https://github.com/prgrms-be-adv-devcourse/beadv5_5_ChamomileChicken_BE/blob/dev/docs/13_CICD/service-cicd-optimization.md)
13. K3s CI/CD 최종 가이드 : [k3s-cicd-final-guide.md](https://github.com/prgrms-be-adv-devcourse/beadv5_5_ChamomileChicken_BE/blob/dev/docs/13_CICD/k3s-cicd-final-guide.md)
14. 모니터링 yml : [k3s-monitoring.md](https://github.com/prgrms-be-adv-devcourse/beadv5_5_ChamomileChicken_BE/blob/dev/docs/12_k3s/k3s-monitoring.md)