# 🔨 Github Action CICD 빌드 파이프라인

## ✔️ step1. 서버에 Github action runner 설치
- 깃헙에서 서버를 조작할 수 있도록 함.  
- https://github.com/14-team13/acoe-backend/settings/actions/runners/new 에서 명령어 제공 
> ![actionRunner](https://user-images.githubusercontent.com/25236852/223942134-4965e137-2190-4f1f-a33e-e98fe3fab6b4.PNG)
> **❗ ssh로 서버 접속해서 설치, 설정(configuration), 실행**
> ![runnerSSH](https://user-images.githubusercontent.com/25236852/223942799-cef61e39-d99d-491b-aea7-883b8ab67720.PNG)

## ✔️ step2. secret 설정
- 🔑 github action 사용하여 자동 배포할때, 환경변수를 외부 노출없이 저장할 수 있음.  
- **new repository secret 생성 -> 환경변수 저장**
> ![secret](https://user-images.githubusercontent.com/25236852/223942199-1ee4fca4-3159-4e0a-bc4e-3939b7326f55.PNG)
> ![env](https://user-images.githubusercontent.com/25236852/223942220-26c5d79d-c0a8-4c74-a1cd-8f18239c4f5e.PNG)

## ✔️ step3. workFlow 설정
- 기본 튜토리얼은 작성해둔 [가이드](https://chartreuse-guava-e87.notion.site/CI-CD-7be77460ef95422990971361aa64521e) 참조  
- CI와 CD의 스크립트를 나눠서 PR은 CI, PUSH는 CD 스크립트가 트리거될 수 있도록 구성.  
- SCP로 파일 복사 후 디플로이 하는 방식 채용 -> 현재 dev만 적용, 추후 prod 분기처리.  
- SCP, SSH action은 마켓플레이스의 appleboy 사용🙏  
- YAML 스크립트 파일 확인 -> [ci.yml](https://github.com/14-team13/acoe-backend/blob/dev/.github/workflows/ci_dev.yml) / [cd.yml](https://github.com/14-team13/acoe-backend/blob/dev/.github/workflows/cd_dev.yml)  
> **👍 배포성공**  
> ![build](https://user-images.githubusercontent.com/25236852/223942688-b7bcaf4d-55cb-46dd-8244-1fab29a36ce7.PNG)  
> ![deploy](https://user-images.githubusercontent.com/25236852/223942753-4d8c6bf5-1f1a-4c0a-8e57-1a2280d35062.PNG)
