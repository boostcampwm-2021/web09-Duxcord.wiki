## User

METHOD | 기능 | URL | 완성
--|--|--|--
POST|<a href="https://github.com/boostcampwm-2021/web09-Duxcord/wiki/%ED%9A%8C%EC%9B%90%EA%B0%80%EC%9E%85">회원가입</a>|`/user/signup`|✅
POST|<a href="https://github.com/boostcampwm-2021/web09-Duxcord/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8">로그인</a>|`/user/signin`|✅
POST|<a href="https://github.com/boostcampwm-2021/web09-Duxcord/wiki/%EB%A1%9C%EA%B7%B8%EC%95%84%EC%9B%83">로그아웃</a>|`/user/signout`|✅
GET|<a href="https://github.com/boostcampwm-2021/web09-Duxcord/wiki/%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EB%90%9C-%EC%82%AC%EC%9A%A9%EC%9E%90-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C">로그인된 사용자 정보 조회</a>|`/user`|✅
GET|<a href="https://github.com/boostcampwm-2021/web09-Duxcord/wiki/%EC%9C%A0%EC%A0%80%EA%B0%80-%EC%86%8D%ED%95%9C-%EB%AA%A8%EB%93%A0-%EA%B7%B8%EB%A3%B9-%EC%A1%B0%ED%9A%8C">유저가 속한 그룹 조회</a>|`/user/groups`|✅
GET|<a href="https://github.com/boostcampwm-2021/web09-Duxcord/wiki/%EC%9C%A0%EC%A0%80-%EC%A0%95%EB%B3%B4-%EC%A1%B0%ED%9A%8C">유저 정보 조회</a>|`/user/:userId/profile`|✅
PATCH|<a href="https://github.com/boostcampwm-2021/web09-Duxcord/wiki/%EC%9C%A0%EC%A0%80-%EC%A0%95%EB%B3%B4-%EC%88%98%EC%A0%95">유저 정보 수정</a>|`/user/profile`|✅


## Group

METHOD | 기능 | URL | 완성
--|--|--|--
GET|<a href="https://github.com/boostcampwm-2021/web09-Duxcord/wiki/%EA%B7%B8%EB%A3%B9%EC%97%90-%EC%86%8D%ED%95%9C-%EB%AA%A8%EB%93%A0-%EC%9C%A0%EC%A0%80-%EC%A1%B0%ED%9A%8C">그룹에 속한 모든 유저 조회</a>|`/group/:groupId/members`|✅
POST|<a href="https://github.com/boostcampwm-2021/web09-Duxcord/wiki/%EA%B7%B8%EB%A3%B9-%EC%83%9D%EC%84%B1%ED%95%98%EA%B8%B0-:-POST--group-create">그룹 생성</a>|`/group/create`|✅
POST|<a href="https://github.com/boostcampwm-2021/web09-Duxcord/wiki/%EA%B7%B8%EB%A3%B9%EC%97%90-%EC%B1%84%EB%84%90-%EC%83%9D%EC%84%B1-:-POST-group-:groupId-channel-create">그룹에 채널 생성</a>|`/group/:groupId/channel/create`|✅
POST|<a href="https://github.com/boostcampwm-2021/web09-Duxcord/wiki/%EA%B7%B8%EB%A3%B9-%EA%B0%80%EC%9E%85">그룹에 가입</a>|`/group/join`|✅

## Chat

METHOD | 기능 | URL | 완성
--|--|--|--
GET|<a href="https://github.com/boostcampwm-2021/web09-Duxcord/wiki/%EC%B1%84%ED%8C%85-%EC%B1%84%EB%84%90%EC%9D%98-%ED%8E%98%EC%9D%B4%EC%A7%95%EB%90%9C-%ED%85%8D%EC%8A%A4%ED%8A%B8-%EC%A1%B0%ED%9A%8C-:-channel-:textChannelId-%3Fpage=1">채팅 채널의 페이징된 텍스트 조회</a>|`/channel/:textChannelId?page=1`|✅
POST|<a href="https://github.com/boostcampwm-2021/web09-Duxcord/wiki/%EC%B1%84%ED%8C%85-%EC%B1%84%EB%84%90%EC%97%90-%EC%B1%84%ED%8C%85-%EC%83%9D%EC%84%B1-:-channel-:textChannelId-create">채팅 채널에 채팅 생성</a>|`/channel/:textChannelId/create`|✅

## Text

METHOD | 기능 | URL | 완성
--|--|--|--
POST|<a href="https://github.com/boostcampwm-2021/web09-Duxcord/wiki/%EC%B1%84%ED%8C%85%EC%97%90-%EC%8A%A4%EB%A0%88%EB%93%9C-%EC%83%9D%EC%84%B1-:-text-:textId-thread-create">채팅 채널에 쓰레드 생성</a>|`/text/:textId/thread/create`|✅