# Server

## NCP Server (= AWS EC2)

- 콘솔에서 Server 인스턴스 생성
- AWS EC2에 비해 생성 옵션이 적지만 그만큼 생성하기 쉬움

## NCP Server 인스턴스 생성

- 대시보드 좌측 메뉴 중 ‘**Server**’ → **서버 생성**
- 부팅디스크의 크기 (aws의 루트 디바이스 볼륨)
- 이미지 타입 (aws의 기본ami와 마켓플레이스 ami)
- OS 이미지 타입 - 리눅스의 CentOS기반, Ubuntu 기반 또는 Windows 서버
- 최신 버전인 **Ubuntu-16-04**를 선택

![image](https://user-images.githubusercontent.com/50897259/224488644-668d2d8e-c020-4c9c-bb8f-05559f3e0445.png)

- 서버 기본 정보 설정

![image](https://user-images.githubusercontent.com/50897259/224488697-c74f156b-fc08-4b23-bcdb-9a443ed7313a.png)

- 인증키 설정
    - AWS의 Key 정책과 동일하며, 다른 점이라면, aws에서는 해당 키파일을 가지고 ec2에 ssh 접속을 할 수 있었던 점에 비해, ncp Server는 발급받은 key파일로 해당 서버의 root 계정 비밀번호를 발급받아 접속하는 방식
    - 발급한 KEY가 없으면 ‘인증키 생성 버튼’ 클릭

![image](https://user-images.githubusercontent.com/50897259/224488746-4d4410ff-6971-41d7-96cb-80eb2789a2ba.png)

- 네트워크 접근 설정
    - ACG 설정 (= AWS EC2 보안 그룹)
        - 인바운드 설정 (HTTP 80, SSH 22)

![image](https://user-images.githubusercontent.com/50897259/224488794-39420bb7-b594-4a42-b288-4b1015a7e4eb.png)

- 설정 확인 → 생성 클릭

- 3~5분 후 서버 ‘운영중’으로 변경되면 정상 생성

## NCP Server 인스턴스 접속

- SSH 접속 위한 포트포워딩 설정
    - 포트포워딩 설정 클릭 → 22번 SSH 포트를 오픈하면 인스턴스의 Key파일로 직접 접속 가능한 AWS EC2와 달리 NCP Server는 포트 포워딩 설정으로 별도 IP/PORT 생성

- 내부 포트 22번을 커스텀 포트로 설정하여 임의로(화면에선 3500) 설정 (보안 강화)

- ROOT 계정 PW 확인
    - 관리자 비밀번호 확인 클릭

- 최초 서버 생성 시 발급받은 Key 파일을 업로드 후 비밀번호 확인 버튼 클릭

- ROOT 비번 별도로 저장

- SSH 접속
    - 서버 작업하기 위해 별도 user 생성해야 함