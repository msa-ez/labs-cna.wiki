# Theia-ide ---> Visual Studio Code (VS Code)

현재 랩 환경의 통합 개발 도구인 theia-ide 는 클라우드 개발 환경으로 가장 많이 쓰이는 VS code 의 gui 와 사용법 및 숏컷 키보드 매핑이 동일한 카피캣입니다. 따라서 로컬 환경에 VS code 를 설치하시면 학습한 내용을 동일하게 사용하실 수 있습니다

- VS code + 자바 설치법: https://niceman.tistory.com/198

# 도커와 쿠버네티스

현재 가상랩 환경에는 기본적으로 도커엔진과 도커 명령어 그리고 쿠버네티스 엔진과 명령어가 기본 설치되어 제공되나 여러분의 로컬 환경에서는 이들을 직접 설치해야 합니다. 미니큐브는 여러분이 퍼블릭 클라우드의 쿠버네티스(Amazon EKS, MS Azure AKS or Google GKE)를 아예 사용하시지 못하는 경우 로컬에 간단히 설치하여 테스트 가능한 환경입니다.

- 도커 설치법: (윈도우) https://steemit.com/kr/@mystarlight/docker
- kubectl 명령어 설치법: https://kubernetes.io/ko/docs/tasks/tools/install-kubectl/
- 쿠버네티스(미니큐브) 설치법: https://kubernetes.io/ko/docs/tasks/tools/install-minikube/

# 클라우드 플랫폼 별 명령어

클라우드 플랫폼 별로 사용되는 자체 명령어는 해당 클라우드 플랫폼 설명에서 찾아 설치하시면 됩니다. 예를들어 azure 플랫폼의 경우 'az', google 의 경우 'gcloud' 라는 명령어를 설치해주셔야 합니다.

- 구글 SDK: https://cloud.google.com/sdk/
- 애져 SDK: https://docs.microsoft.com/en-us/cli/azure/install-azure-cli
- 아마존 SDK: https://aws.amazon.com/ko/cli/

# 카프카

가상랩 환경에는 카프카와 카프카 실행을 위한 주키퍼가 기본 실행된 채로 제공됩니다. 로컬 개발환경에는 카프카를 직접 설치하시고 서버 실행을 해 주셔야합니다

- 카프카 설치 및 서버 실행방법: https://github.com/event-storming/docs#%EC%B9%B4%ED%94%84%EC%B9%B4-%EC%84%A4%EC%B9%98

# 기타 도구들

- httpie 설치법: https://aonee.tistory.com/m/entry/HTTPie-%EC%9C%88%EB%8F%84%EC%9A%B0-%EC%84%A4%EC%B9%98%EB%B0%A9%EB%B2%95
- siege 설치는 PC 환경에서 설치가 까다롭기 때문에 쿠버네티스 상에서 실행(kubectl exec) 하시는 것이 편합니다: https://workflowy.com/s/siege-order-load-te/H9W5ElbSO7IawQ5B