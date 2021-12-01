# 🦆 Duxcord 🦆

<img src="https://i.imgur.com/DCdfQJF.png" width="300px"/>

## 🐤 프로젝트 소개

> **DISCORD + SLACK + ZOOM**

### 🦆 오리들은 한다 협업을 꽥!! 🦆

[Figma - 프로토타입, 기획서](https://www.figma.com/file/ZXDGBL14spjQN5Sg5oNKmk/F4---Dukscord-team-library?node-id=0%3A1)

[Backlog - 프로젝트 백로그](https://docs.google.com/spreadsheets/d/1ZE9i0EBaLrRuUyG1Lm7QnRl2xQV2y2bbJFFlxtXfe3s/edit#gid=0)

[API 명세서](https://documenter.getpostman.com/view/14299488/UVJcncc2)

![](https://i.imgur.com/IpDCkOh.png)

![](https://i.imgur.com/MQ3C8qi.jpg)

****

## 🐤 팀원소개
|J018|J032|J060|J116|
|:---:|:---:|:---:|:---:|
|<img src="https://avatars.githubusercontent.com/u/73640737?v=4?s=460&u=dc79c2f93cc7fdc2c75696b59433bf429963ca29&v=4" width=300/>|<img src="https://avatars.githubusercontent.com/u/48249505?v=4?s=460&u=ed005162bf29e3c9b4b633d1ae9b1018a971fbb3&v=4" width=300/>|<img src="https://avatars.githubusercontent.com/u/77329061?v=4?s=460&u=f0a5173d2be366e80452962fbfaf7864cc80ab0f&v=4" width=300/>|<img src="https://avatars.githubusercontent.com/u/52554235?s=460&u=f0a5173d2be366e80452962fbfaf7864cc80ab0f&v=4" width=300/>|
|[김나정](https://github.com/Najeong-Kim)|[김서진](https://github.com/SeojinSeojin)|[김찬희](https://github.com/superLipbalm)|[신효근](https://github.com/shinhyogeun)|

## 🐤 Why?

- 협업 할 때 슬랙과 줌을 왔다갔다 하는게 번거롭다.
    - 여러가지 기능이 한 곳에서 가능하면 좋겠다!😭
    - 슬랙에도 디스코드 음성채널처럼 그냥 화상 회의실 채널이 있으면 안될까?
    - 디코는 음성 채널에서 화상 지원함!
- 슬랙의 대댓글 기능(스레드)이 디스코드에는 불편하게 구현되어 있음
    - 스레드를 쓰려면 메시지에 대한 스레드 생성 버튼을 눌러야함
    - 슬랙처럼 바로 쓸 수 있게 하고싶다.
- 어느 줌 회의실에 현재 누가있는지 들어가보기 전에는 알수가 없음
    - 디스코드는 음성대화채널 누가있는지 볼 수 있음
- 디스코드는 줌과 달리 음성채널 마다 채팅이 지원되지는 않음
    - 우리는 회의실 채널에도 줌처럼 간단한 텍스트 채팅 붙이자!
- 줌을 사용하기 위해서는 프로그램을 설치해야 한다
    - 웹 페이지에서도 동작할 수 있는 화상 회의 서비스를 만들자!

****

## 🐤 기술 스택

- Language : TypeScript
- Front : React, Redux, SWR, styled-components
- Back : node.js, express, TypeORM
- Test : Jest, React Testing Library
- Database : MySQL
- CI : Github Issue, Project
- CD : Github Action

****

## 🐤 유저 시나리오

### 그룹 관리자 - 회원가입 및 그룹 생성, 초대, 채널 관리
 - 계정 관련
     - 사용자는 회원가입을 할 수 있다.
     - 사용자는 닉네임 및 프로필 이미지를 설정할 수 있다.
 - 그룹 관련
     - 사용자는 원하는 그룹을 생성할 수 있다.
     - 사용자는 원하는 인원을 그룹에 초대할 수 있다.
     - 사용자는 회의/채팅 채널을 선택할 수 있다.
     - 사용자는 회의/채팅 채널 선택에 기반한 채널을 생성할 수 있다.
     - 사용자가 채널을 생성한 경우 삭제를 할 수 있다.
     - 사용자는 현재 그룹원의 접속 상태를 확인할 수 있다.

### 그룹 멤버

- 사용자는 초대 코드를 통해 그룹에 가입 한다.
- 그룹에 가입한 사용자는 해당 그룹의 채널들을 사용(메시지 보내기, 읽기)할 수 있다.
    - 채널목록은 좌측 사이드바에 분류에 따라 리스트로 표시되어 있다.
        - 클릭해 사용할 채널을 선택
- 그룹에 가입한 사용자는 채팅 채널에서 다음과 같은 활동을 할 수 있다.
    - 메시지를 클릭해 메시지에 다음과 같은 액션이 가능하다
        - slack과 같이 스레드를 작성할 수 있다.
        - 반응을 달 수 있다
    - 텍스트 뿐만 아니라 이미지 파일, pdf 파일 등을 보관할 수 있다. 
    - @식별자(채널, 유저)로 그룹 멤버들을 멘션할 수 있다.
    - 사용자 프로필사진, 이름을 클릭해 프로필을 확인할 수 있다.
- 그룹에 가입한 사용자는 화상통화 채널에서 다음과 같은 활동을 할 수 있다. 
    - 그룹원과의 실시간 화상채팅을 할 수 있다.
    - 화상통화 중에는 자신의 마이크, 스피커, 카메라를 제어할 수 있다.
    - 화상통화 중에는 자신의 모니터 화면을 공유할 수 있다.
    - 통화중에도 일반 채널을 사용가능하다.
        - 통화 종료버튼을 누르지 않으면 임의 종료되지 않는다.

****

## 🐤 주차별 계획

주차 | 계획
--|--
2주차 | 채팅
3주차 | 화상통화
4주차 | 회원가입 -> 회의
5주차 | 그룹/채널 생성/참가
