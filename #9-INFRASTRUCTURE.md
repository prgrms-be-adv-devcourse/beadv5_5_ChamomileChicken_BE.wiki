## 서버 사양
- AWS EC2 t3.large
- AWS EC3 t3.medium
<br/>

## 세미 기준 배포 방식 및 서버 역할
- 배포 방식 : Docker compose
<br/>

- t3.large
1. Java 기반 모듈 및 Frontend 소스
2. DB
3. KafKa
<br/>

## 파이널 기준 배포 방식 및 서버 역할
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
1. K3s 설치 : [k3s-install.md](https://github.com/prgrms-be-adv-devcourse/beadv5_5_ChamomileChicken_BE/blob/dev/docs/12_k3s/k3s-install.md)
