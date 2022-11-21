## API명세서
| 멤버 | 모집글| 검색| 채팅| 이벤트 | 마이페이지 |
| :--------: | :--------: | :--------: | :--------: | :--------: | :--------: |
| [member](#member) | [post](#post) | [search](#search) | [chatting](#chatting) | [event](#event) |[mypage](#mypage) |

---

## member
| Members | Descriptions |
|--|--|
| **POST** /v1/members/login | [로그인](#로그인-post-/v1/members/login) | 
| **POST** /v1/members/signup | [회원가입](#회원가입-post-/v1/members/signup) | 
| **POST** /v1/members/reissue | [토큰 재발급](#로그아웃-post-/v1/members/reissue) | 
| **POST** /v1/members/logout | [로그아웃](#로그아웃-post-/v1/members/logout) | 


## post
| Post | Descriptions |
|--|--|
| **POST** /v1/auth/posts | [모집글 등록](#모집글등록-post-/v1/auth/posts) | 
| **PUT** /v1/auth/posts/{id} | [모집글 수정](#모집글수정-put-/v1/auth/posts/{id}) | 
| **DELETE** /v1/auth/posts/{id} | [모집글 삭제](#모집글삭제-delete-/v1/auth/posts/{id) | 
| **GET** /v1/posts | [전체 모집글 조회](#모집글조회-get-/v1/posts) | 
| **GET** /v1/posts/category/{category} | [모집글카테고리별조회](#모집글카테고리별조회-get-/v1/posts/category/{category}) | 
| **GET** /v1/posts/{id} | [상세 모집글 조회](#모집글상세조회-get-/v1/posts/{id}) | 


---
## Search
| Search| Descriptions |
|--|--|
| **POST** /v1/posts/category/search | [카테고리검색](#카테고리검색-get-/v1/posts/category/search) | 
| **POST** /v1/posts/search | [대댓글등록](#상세글조회-get-/v1/posts/search) | 

## chatting
| chatting| Descriptions |
|--|--|
| **GET** /chat/channel/{roomId} | [채팅룸조회](#채팅룸조회-get-/chat/channel/{roomId}) | 
| **POST** /chat/channel/{roomId} | [채팅룸등록](#채팅룸등록-post-/chat/channel/{roomId}) | 
| **DELETE** /chat/channel/{roomId} | [채팅룸삭제](#채팅룸삭제-delete-/chat/channel/{roomId}) | 

## event
| event| Descriptions |
|--|--|
| **GET** /v1/events/{roomId} | [특정이벤트조회](#특정이벤트조회-GET-/v1/events/{roomId}) | 
| **GET** /v1/events | [이벤트 전체 조회](#이벤트전체조회-put-/v1/events) | 
| **POST** /v1/events | [이벤트 등록](#이벤트등록-put-/v1/events) | 
| **DELETE** /v1/events/{eventId} | [이벤트삭제](#이벤트삭제-put-/v1/events/{eventId}) | 
| **PUT** /v1/events/{eventId} | [이벤트수정](#이벤트수정-put-/v1/events/{eventId}) | 

## mypage
| Posts | Descriptions |
|--|--|
| **GET** /v1/auth/mypage | [마이페이지](#마이페이지-get-/v1/auth/mypage) | 

