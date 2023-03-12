# 🔒 Github Submodule로 계정정보 관리
> 🍃 Spring Project 기준.  
> private 으로 설정한 repository를 submodule로 두어 프로젝트 설정 정보를 보호한다.  
> gradle build시에 서브모듈의 yaml을 복사하는 task를 추가하여 빌드때에 서브모듈의 yaml설정파일을 참조하도록 설정함.
> CICD 파이프라인에도 연결하여 배포에도 적용되도록 설정.

## step1. private repository에 application.yml push
- profile별로 분리했다면 모든 YAML 파일 프라이빗 레포지토리에 업로드

## step2. Spring Project에서 해당 Repo를 서브모듈화 한다.
- terminal에 `git submodule add ${git_repo_link} ${dir_name}` 명령어 입력  
- ![git_modules_cmd](https://user-images.githubusercontent.com/25236852/224520582-1db47d83-31e2-4cdd-a94f-ae38f1464327.png)
- .gitmodules 파일과 지정한 dir명으로 생성된 submodule 확인
- ![submodules_dir](https://user-images.githubusercontent.com/25236852/224520607-f7547fc4-c875-4c50-9e17-9ec8f8921ad2.png)
- github push 하여 변경사항 저장.
- <img width="927" alt="3_3" src="https://user-images.githubusercontent.com/25236852/224520621-75d2e53a-3f90-47b6-8266-aa584375fc76.png">


## step3. submodule로 설정한 Pirvate repo의 변경사항 가져오기
- `git submodule update --remote --merge`
- ![submodule_remote_merge](https://user-images.githubusercontent.com/25236852/224520603-067f24e9-4527-43d5-9a25-61a4bb223a18.png)

## step4. Gradle task 추가
- ![스크린샷 2023-03-12 11 13 13](https://user-images.githubusercontent.com/25236852/224520627-58857981-2806-41aa-9f14-97b91f9fe133.png)

## step5. CI/CD 파이프라인에 추가
- 소스 체크아웃시 깃헙 토큰 시크릿 추가 및 submodules 속성 true로 설정
- ![스크린샷 2023-03-12 11 16 23](https://user-images.githubusercontent.com/25236852/224520631-889f5780-0153-4874-9d28-40a7b546a4f0.png)
- gradle build 스텝에서 build 전에 copy task 추가
- ![스크린샷 2023-03-12 11 16 38](https://user-images.githubusercontent.com/25236852/224520641-86b28d77-5401-4f94-9a9f-9da81a649b08.png) 


