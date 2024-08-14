## Cloud Migrator configuration with docker-compose


```
1. 각 Framework 담당자는 README(추천) 또는 별도의 문서에 ETRI Docker Hub 기반 Docker 이미지와
   내부에서 사용하는 연계된 Docker 이미지(예:MySQL) 기반으로 구동하는 방법에 대한 가이드를 제공.
   ETRI Docker Hub : https://hub.docker.com/u/cloudbaristaorg

2. 메가존은 제공된 각 가이드 기반으로 docker-compose.yaml 파일을 구성 및 테스트
   최종 정식 : https://github.com/cloud-barista/cm-mayfly/blob/main/conf/docker/docker-compose.yaml
   작업 중 : https://github.com/MZC-CSC/cm-mayfly/blob/develop/conf/docker/docker-compose.yaml

3. 각 Framework 담당자는 2.에서 만들어진 docker-compose.yaml 파일을 보고 함께 보완
   토론 및 취합 : https://github.com/cloud-barista/cm-mayfly/issues/17
```

### 각 Framework별 현황
Framework별로 **[ETRI Docker Hub](https://hub.docker.com/u/cloudbaristaorg) 기반 Docker 이미지와 연계된 Docker 이미지(예:MySQL) 기반으로 구동하는 방법**에 대한 가이드(README) 필요 함.  

- [cb-spider](https://github.com/cloud-barista/cb-spider): [Docker 이미지](https://hub.docker.com/r/cloudbaristaorg/cb-spider) 및 [가이드](https://github.com/cloud-barista/cb-spider/wiki/Docker-based-Start-Guide) 제공 중

- [cb-tumblebug](https://github.com/cloud-barista/cb-tumblebug): [Docker 이미지](https://hub.docker.com/r/cloudbaristaorg/cb-tumblebug) 및 [가이드](https://github.com/cloud-barista/cb-tumblebug?tab=readme-ov-file#2-run-cb-tb-and-all-related-components) 제공 중   
  [docker-compose.yaml](https://github.com/cloud-barista/cb-tumblebug/blob/main/docker-compose.yaml)

- [cm-beetle](https://github.com/cloud-barista/cm-beetle): [Docker 이미지](https://hub.docker.com/r/cloudbaristaorg/cm-beetle) 및 [Docker 기반 가이드](https://github.com/cloud-barista/cm-beetle/discussions/105) 제공 중   
  [Docker 이미지](https://hub.docker.com/r/cloudbaristaorg/cm-beetle) 제공 / [일반 실행 가이드](https://github.com/cloud-barista/cm-beetle/discussions/73)
  / [docker-compose](https://github.com/cloud-barista/cm-beetle/tree/main/deployments/docker-compose)

- [cm-butterfly](https://github.com/cloud-barista/cm-butterfly): Docker 이미지 기반 실행 가이드 필요 함.   
  [Docker 이미지](https://hub.docker.com/r/cloudbaristaorg/cm-butterfly) 제공
  / [docker-compose.yaml](https://github.com/cloud-barista/cm-butterfly/blob/main/docker-compose.yaml)

- [cm-honeybee](https://github.com/cloud-barista/cm-honeybee): **cm-honeybee-agent docker 이미지 필요 함** / Docker 이미지 기반 실행 가이드 필요 함.   
  [Docker 이미지](https://hub.docker.com/r/cloudbaristaorg/cm-honeybee) 제공   
  [server/docker-compose.yaml](https://github.com/cloud-barista/cm-honeybee/blob/main/server/docker-compose.yaml)   
  [agent/docker-compose.yaml](https://github.com/cloud-barista/cm-honeybee/blob/main/agent/docker-compose.yaml)   
  *✻ EC2에서 빌드 에러 발생* - [이슈#17](https://github.com/cloud-barista/cm-mayfly/issues/17#issuecomment-2270525756)   


- [cm-cicada](https://github.com/cloud-barista/cm-cicada): Docker 이미지 및 Docker 이미지 기반 실행 가이드 필요 함.   
  [Docker 이미지](https://hub.docker.com/r/cloudbaristaorg/cm-cicada) 제공   
  **airflow-server docker 이미지 필요함.**   
  [docker-compose.yaml](https://github.com/cloud-barista/cm-cicada/blob/main/docker-compose.yaml)   
  [_airflow/docker-compose.yml](https://github.com/cloud-barista/cm-cicada/blob/main/_airflow/docker-compose.yml)

- [cm-grasshopper](https://github.com/cloud-barista/cm-grasshopper): Docker 이미지 기반 실행 가이드 필요 함.  
  [Docker 이미지](https://hub.docker.com/r/cloudbaristaorg/cm-grasshopper) 제공   
  [docker-compose.yaml](https://github.com/cloud-barista/cm-grasshopper/blob/main/docker-compose.yaml)   
  *✻ 실행시 out of memory 에러 발생* - [이슈#17](https://github.com/cloud-barista/cm-mayfly/issues/17#issuecomment-2275017535)   

- [cm-ant](https://github.com/cloud-barista/cm-ant): Docker 이미지 기반 실행 가이드 필요 함.   
  [Docker 이미지](https://hub.docker.com/r/cloudbaristaorg/cm-ant) 제공   
  [docker-compose.yaml](https://github.com/cloud-barista/cm-ant/blob/main/docker-compose.yaml)

- [cm-damselfly](https://github.com/cloud-barista/cm-damselfly): Docker 이미지 및 Docker 이미지 기반 실행 가이드 필요 함.

- [cm-centipede](https://github.com/cloud-barista/cm-centipede): Docker 이미지 및 Docker 이미지 기반 실행 가이드 필요 함.



### 현재 상황
- 대부분의 Docker 이미지는 제공되고 있으며, 제공되는 자체 docker-compose나 쉘 스크립트가 있어서 해당 정보들 기반으로 분석하면서 [docker-compose.yaml](https://github.com/MZC-CSC/cm-mayfly/blob/develop/conf/docker/docker-compose.yaml) 파일을 작성 중이지만,
- 자체 빌드 방식의 docker-compose나 쉘 스크립트로는 최종 docker-compose 환경 구성에 어려움이 많기에 **[ETRI Docker Hub](https://hub.docker.com/u/cloudbaristaorg) 기반 Docker 이미지와 연계된 Docker 이미지(예:MySQL) 기반으로 구동하는 방법**에 대한 가이드가 필요 함.(가급적 README에 내용 추가)
   
### 제안사항
- 각 담당 메인테이너 분들은 [ETRI Docker Hub](https://hub.docker.com/u/cloudbaristaorg)에 Docker 이미지를 배포해야 함.(Git Actions로 배포 가능.)
- 각 담당 메인테이너 분들은 빠른 시일 내에 **[ETRI Docker Hub](https://hub.docker.com/u/cloudbaristaorg) 기반 Docker 이미지와 연계된 Docker 이미지(예:MySQL) 기반으로 구동하는 방법**에 대한 가이드 제공 필요(가급적 README에 내용 추가)
  - 빠른 docker-compose.yaml 작성을 위해 가이드 작성 시간이 오래 걸리면 **docker-compose.yaml 파일을 먼저 제공**해주셔도 좋습니다.   
  - 가급적 환경 설정 변경은 파일 기반이 아닌 **환경변수(environment)로 설정**할 수 있도록 해주세요.

- cb-tumblebug처럼 PR(커밋) 단위의 edge 버전 Docker 이미지 제공 (이미 대다수 프레임워크는 Git Actions로 적용되어 있음)   
  (예시) [continuous-integration.yaml](https://github.com/cloud-barista/cb-tumblebug/blob/main/.github/workflows/continuous-integration.yaml) / 
[continuous-delivery.yaml](https://github.com/cloud-barista/cb-tumblebug/blob/main/.github/workflows/continuous-delivery.yaml)


### 최종 docker-compose.yaml
- 최종 파일 : [docker-compose.yaml](https://github.com/cloud-barista/cm-mayfly/blob/main/conf/docker/docker-compose.yaml)   
- 배포전 작업 중 : [docker-compose.yaml](https://github.com/MZC-CSC/cm-mayfly/blob/develop/conf/docker/docker-compose.yaml)   

위 [docker-compose.yaml](https://github.com/cloud-barista/cm-mayfly/blob/main/conf/docker/docker-compose.yaml) 파일의 내용을 참고해서 각 프레임워크의 메인테너분들은 **잘 못되었거나 추가**되어야 할 내용들을 [Docker Compose 작성 관련 토론및 취합](https://github.com/cloud-barista/cm-mayfly/issues/17) 이슈 글에 알려 주세요.   


---
### 1. Docker-Compose 관리 개요
- 각 Framework별로 자체 docker 이미지 및 연관된 **docker 이미지 기반 실행 가이드**를 제공한다.
- 메가존에서 각 Framework에서 제공된 가이드 기반으로 docker-compose를 작성하며, 메인테이너분들은 **잘 못되었거나 추가**되어야 할 내용들을 알려 주세요.
- 완성된 [docker-compose.yaml](https://github.com/cloud-barista/cm-mayfly/blob/main/conf/docker/docker-compose.yaml) 기반으로 readyz api로 1차 테스트를 진행하며, 각 Framework의 변경에 따른 Docker-Compose 변경이 필요할 때 메인테이너 분들은 변경 사항을 [Docker Compose 작성 관련 토론및 취합](https://github.com/cloud-barista/cm-mayfly/issues/17) 이슈 글에 알려 주세요.      

### 2. 로드맵
- 1차 취합 ( ~ 8월 첫째주)   
    [Docker Compose 작성 관련 토론및 취합](https://github.com/cloud-barista/cm-mayfly/issues/17)
    - 각 Framework에서 dockerfile 및 docker 이미지 제공 시점 공지
    - 각 framework에서 설정 가이드 제공 시점 공지
    - cm-mayfly에서 각 framework 제공 일정에 따라 docker-compose 파일 보완. (환경변수, 선행 framework 등)

- 1차 Test ( cm-mayfly )
    - cm-mayfly에서 docker-compose를 실행하여 각 framework 별 readyz 호출하여 OK 확인
    - failed framework에 대한 보완

- 2차 Test ( 각 Framework )
    - 1차 Test를 통과한 Framework에 대하여 해당 Framework 담당자가 정상 동작하는지 Check.
