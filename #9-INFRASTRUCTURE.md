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

## 2-1. Docker 및 Docker compose 개념
```
# Docker 란?
  애플리케이션을 컨테이너 형태로 실행하기 위한 도구.
  어디서 실행하든 똑같이 동작하게 만들기 위해 사용.

# Container 란?
  애플리케이션을 실행하기 위한 독립된 실행 환경.

# Docker Compose 란?
  여러 Docker 컨테이너를 한 번에 관리하는 설정 파일.
  여러 Docker를 한 번에 쉽게 관리하려고 사용.

# Dockerfile 이란?
  Docker 이미지를 생성하기 위한 설정 파일입니다.
  애플리케이션 실행에 필요한 환경을 코드 형태로 정의합니다.

# docker daemon 설정을 하는 이유는?
  설정 없이 사용하면, 로그와 이미지 및 데이터 누적으로 디스크 용량이 부족할 수 있습니다.
  해당 파일을 설정 하는 이유는 관리하기 위함입니다.

  다음 문제들을 예방 할 수 있습니다.

  - Docker 로그 무한 증가 방지
  - 디스크 용량 부족 예방
  - Docker 데이터 저장 위치 관리
  - 운영 중인 서버 안정성 향상
```
### 전체 구성도
```
GitHub Actions
        ↓
Docker Image Build
        ↓
Docker Hub Push
  ↓
k3s Server Pull
        ↓
Deployment Update
        ↓
Service / Ingress 연결
```

## 2-2. Docker 및 Docker compose 설치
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

#### 6. Docker 설정 파일 수정
```
sudo nano /etc/docker/daemon.json
```
아래의 형식과 같이 저장합니다.
```
{
  "data-root": "/home/ubuntu/docker-data",
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "3"
  }
}
```
```
- data-root
  Docker 이미지, 컨테이너, 볼륨 등의 저장 위치를 지정

- log-driver
  Docker 로그 저장 방식을 지정합니다. 기본적으로 json-file을 사용

- max-size
  로그 파일 1개의 최대 크기

- max-file
  최대 로그 파일 개수입니다. 초과 시 오래된 로그부터 삭제
```
### - Dockerfile 생성
```
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app

COPY build/libs/*.jar app.jar

ENV SPRING_PROFILES_ACTIVE=prod

VOLUME /app/logs

EXPOSE 9007

ENTRYPOINT ["java", "-jar", "app.jar"]
```
```
- FROM
  사용할 기본 이미지, 여기서는 Java 21 환경을 사용

- WORKDIR
  컨테이너 내부 작업 디렉토리를 지정

- COPY
  빌드된 .jar 파일을 컨테이너 내부로 복사

- ENV
  환경 변수를 설정(prod 프로필 활성화)

- VOLUME
  로그 등 데이터를 외부 볼륨으로 분리할 수 있도록 설정

- EXPOSE
  컨테이너가 사용하는 포트를 명시

- ENTRYPOINT
  컨테이너 실행 시 수행할 기본 명령어
```

### - Docker Compose 설치
#### 1. 기존 설치 확인 후 삭제
```
rm -f ~/.docker/cli-plugins/docker-compose
```
#### 2. 폴더 만들기
```
mkdir -p ~/.docker/cli-plugins
```
#### 3. Compose 플러그인 다운로드 (v2.40.3 예시)
```
curl -SL https://github.com/docker/compose/releases/download/v2.40.3/docker‑compose‑linux‑x86_64 \
  -o ~/.docker/cli‑plugins/docker‑compose
```
#### 4. 실행 권한 추가
```
chmod +x ~/.docker/cli‑plugins/docker‑compose
```
### - Docker Compose yml
```
version: '3.8'

services:
  app:
    build: .
    container_name: my-app

    ports:
      - "9007:9007"

    environment:
      SPRING_PROFILES_ACTIVE: prod

    volumes:
      - ./logs:/app/logs

    restart: always
```
```
- services
  실행할 컨테이너 목록

- build
  Dockerfile 기반 이미지 생성

- container_name
  컨테이너 이름 지정

- ports
  외부 포트와 내부 포트 연결

- environment
  환경 변수 설정

- volumes
  파일/로그 저장 위치 연결

- restart
  서버 재부팅 시 자동 실행 설정
```
<br/>

# 3. 파이널 배포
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

## Kubernetes(k3s) 배포 구조
### 왜 Kubernetes를 사용했을까?
```
Docker Compose는 단일 서버 기반 운영에는 간단하고 편리하지만,
서비스 규모 증가 및 운영 자동화를 위해 Kubernetes(k3s) 기반으로 전환하였습니다.
```
### 설치 방법
자세한 것은 md 참조
```
curl -sfL https://get.k3s.io | sh -
```
권한 문제가 발생 할 경우.
```
mkdir -p /home/ubuntu/.kube
sudo cp /etc/rancher/k3s/k3s.yaml /home/ubuntu/.kube/config
sudo chown ubuntu:ubuntu /home/ubuntu/.kube/config
```
### 전체 구성도
```
GitHub Actions
        ↓
Docker Image Build
        ↓
Docker Hub Push
        ↓
k3s Server Pull
        ↓
Deployment Update
        ↓
Service / Ingress 연결
```
### Kubernetes 주요 구성 요소
```
- Deployment
  애플리케이션 배포 및 관리

- Service
  내부 네트워크 연결

- Ingress
  외부 접근 처리

- ConfigMap
  설정 관리

- Secret
  민감 정보 관리

- NodePort
  Kubernetes 내부 서비스를 서버 포트를 통해 외부에 공개하는 방식
```
### ConfigMap, Secret 적용 목록
1. 모듈 공통 환경 변수
GitHub secret 관리
```
COMMON_CONFIG_ENV
COMMON_SECRET_ENV
```
2. 각 모듈
GitHub secret 관리
```
{service-name}_CONFIG_ENV
{service-name}_SECRET_ENV
```
4. Gateway Whitelist
GitHub yml 관리
```
gateway-rules-config
```
5. DB
EC2 직접 관리
```
db-secret
```

### 전체 배포 흐름
#### - Java 기반 모듈 배포 흐름
```
각 모듈들 코드 수정
        ↓
모듈에 해당되는 CI/CD workflow 실행
        ↓
Dockerfile build
        ↓
Docker Hub push builded Dockerfile
        ↓
EC2 self hosted runner
        ↓
EC2 내 특정 경로에 yml 파일 복사
        ↓
deploy-app.sh 실행
        ↓
Docker Hub 이미지 pull
        ↓
yml apply
        ↓
Health check
```

#### - 수정 된 환경 변수 적용
```
Git Hub Secret 수정
        ↓
Actions의 Deloy Gatewaty Rules Config
        ↓
모듈 or All select Box로 선택 후 적용할 ConfigMap, Secret 선택
        ↓
Run workflow
        ↓
apply-env.sh 실행
        ↓
작업 ENV 파일 확인 후 권한 부여
        ↓
쿠버네티스에 적용 가능한 ConfigMap, Secret으로 변환
        ↓
yml restart rollout restart
```
#### - 수정 된 gateway-rule 적용
```
yml 파일 수정
        ↓
자동으로 workflow 실행
        ↓
특정 경로로 yml 파일 cp
        ↓
쿠버네티스에 적용 가능한 ConfigMap 변환
        ↓
api-gateway rollout restart
```
## 모니터링
#### - 모니터링 대상
```
Java 기반 모듈
```
### Port 외부 접근
```
Java 모듈과 모니터링은 서로 다른 EC2에 존재하기 때문에,
외부 접근 허용이 필수.
```
어떻게?
```
medium -> large 접근 허용
medium private IP -> large 각 모듈의 NodePort 접근 허용

```
<br/>

# 3. 파이널 기준 md path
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