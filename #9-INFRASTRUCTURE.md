## 1. 서버 사양
- AWS EC2 t3.large
- AWS EC3 t3.medium
<br/>

## 2. 세미 기준 배포 방식 및 서버 역할
- 배포 방식 : Docker compose
<br/>

- t3.large
1. Java 기반 모듈 및 Frontend 소스
2. DB
3. KafKa
<br/>

## 3. 파이널 기준 배포 방식 및 서버 역할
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