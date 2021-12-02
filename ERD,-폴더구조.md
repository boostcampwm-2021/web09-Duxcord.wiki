# ERD 설계

![image](https://user-images.githubusercontent.com/48249505/144345143-8596d849-9ea5-4d97-bdcf-10f06b4f1ca7.png)

# 폴더구조

## client

```
client
├── public
│   ├── fonts
│   ├── images
│   └── sounds
└── src
    ├── assets
    ├── components
    │   ├── ChannelHeader
    │   ├── Chat
    │   │   ├── ChatInput
    │   │   ├── ChatList
    │   │   │   └── ChatItem
    │   │   │       ├── AddChatReaction
    │   │   │       ├── ChatReaction
    │   │   │       └── ThreadPreview
    │   │   ├── FileItem
    │   │   ├── Thread
    │   │   │   └── ThreadItem
    │   │   └── UserConnection
    │   ├── Meet
    │   │   ├── MeetChat
    │   │   └── MeetVideo
    │   │       ├── FocusedVideo
    │   │       ├── MeetButton
    │   │       ├── MyVideo
    │   │       └── OtherVideo
    │   ├── Modal
    │   ├── SideBar
    │   │   ├── Channels
    │   │   │   ├── ChannelListItem
    │   │   │   │   └── ChannelMeetingCount
    │   │   │   └── MeetingUserList
    │   │   ├── GroupNav
    │   │   ├── GroupSetting
    │   │   └── Profile
    │   └── common
    │       ├── Background
    │       ├── Empty
    │       ├── Icons
    │       ├── RestrictedRoute
    │       └── Toast
    │           └── Item
    ├── hooks
    ├── pages
    │   ├── Loading
    │   ├── Main
    │   ├── NotFound
    │   ├── SignIn
    │   └── SignUp
    ├── redux
    ├── styles
    ├── types
    └── utils
        ├── api
        ├── constants
        └── test
```

## server

```
src
├── controllers
│   └── socket
├── db
│   ├── entities
│   └── repositories
├── loaders
├── messages
├── routes
│   └── api
├── types
│   └── socket
└── utils
    └── validators
```