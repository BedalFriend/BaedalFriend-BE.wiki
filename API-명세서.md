## API명세서
| 멤버 | 카카오멤버 | 모집글 | 검색  | 최근검색어| 채팅 | 이벤트 | 마이페이지 | 리뷰 |
| :--------: | :--------: | :--------: | :--------: | :--------: | :--------: |  :--------: | :--------: | :--------: |
| [member](#member) | [kakaoMember](#kakaoMember) | [post](#post) | [search](#search) | [keyword](#keyword) |[chatting](#chatting) |[event](#event) |[mypage](#mypage) | [review](#review) |

---

## member
| Members | Descriptions |
|--|--|
| **POST** /v1/members/login | [로그인](#로그인-post-/v1/members/login) | 
| **POST** /v1/members/signup | [회원가입](#회원가입-post-/v1/members/signup) | 
| **POST** /v1/members/reissue | [토큰 재발급](#로그아웃-post-/v1/members/reissue) | 
| **POST** /v1/members/logout | [로그아웃](#로그아웃-post-/v1/members/logout) | 

## kakaoMember
| kakaoMember | Descriptions |
|--|--|
| **POST** /v1/members/kakao/callback | [카카오로그인](#카카오로그인-post-/v1/members/kakao/callback) | 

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
| **GET** /v1/posts/category/search | [카테고리별검색](#카테고리별검색-get-/v1/posts/category/search) | 
| **GET** /v1/posts/entireCategory/search | [전체카테고리검색](#전체카테고리검색-get-/v1/posts/entireCategory/search) | 
| **GET** /v1/posts/popular/search | [인기검색](#인기검색-get-/v1/posts/popular/search) | 
| **GET** /v1/posts/region/search | [지역검색](#지역검색-get-/v1/posts/region/search) | 
| **GET** /v1/posts/regionCategory/search | [지역카테고리검색](#지역카테고리검색-get-/v1/posts/regionCategory/search) | 
| **GET** /v1/posts/regionEntireCategory/search | [지역전체카테고리검색](#지역전체카테고리검색-get-/v1/posts/regionEntireCategory/search) | 
| **GET** /v1/posts/search | [제목검색](#제목검색-get-/v1/posts/search) | 

## Keyword
| Keyword| Descriptions |
|--|--|
| **POST** /v1/posts/keyword/create | [최근검색어저장](#최근검색어저장-post-/v1/posts/keyword/create) | 
| **DELETE** /v1/posts/keyword/delete | [최근검색어삭제](#최근검색어삭제-post-/v1/posts/keyword/delete) | 
| **GET** /v1/posts/keyword/my | [최근검색어조회](#최근검색어조회-post-/v1/posts/keyword/my) | 

## chatting
 
<a href="https://github.com/BedalFriend/BaedalFriend-BE/issues/135">더 상세한 api</a>
| chatting| Descriptions |
|--|--|
| **GET** /chat/channel/{roomId} | [채팅방조회](#채팅방조회-get-/chat/channel/{roomId}) | 
| **POST** /chat/channel/{roomId} | [채팅방입장](#채팅방입장-post-/chat/channel/{roomId}) | 
| **PUT** /chat/channel/close/{roomId} | [공동구매종료](#공동구매종료-put-/chat/channel/close/{roomId}) | 
| **DELETE** /chat/channel/{roomId} | [채팅룸나가기](#채팅룸나가기-delete-/chat/channel/{roomId}) | 

## event
| event| Descriptions |
|--|--|
| **GET** /v1/events/{roomId} | [특정이벤트조회](#특정이벤트조회-GET-/v1/events/{roomId}) | 
| **GET** /v1/events | [이벤트 전체 조회](#이벤트전체조회-put-/v1/events) | 
| **POST** /v1/events | [이벤트 등록](#이벤트등록-put-/v1/events) | 
| **DELETE** /v1/events/{eventId} | [이벤트삭제](#이벤트삭제-put-/v1/events/{eventId}) | 
| **PUT** /v1/events/{eventId} | [이벤트수정](#이벤트수정-put-/v1/events/{eventId}) | 

## mypage
| Mypages| Descriptions |
|--|--|
| **PUT** /v1/mypages/address/{memberId} | [마이페이지](#마이페이지-put-/v1/mypages/address/{memberId}) | 
| **PATCH** /v1/mypages/edit/{memberId} | [프로필이미지수정](#프로필이미지수정-get-/v1/mypages/edit/memberId) | 
| **GET** /v1/mypages/info/{memberId} | [회원정보조회](#회원정보조회-get-/v1/mypages/info/memberId) | 
| **GET** /v1/mypages/posts/{memberId} | [내가쓴게시글조회](#내가쓴게시글조회-get-/v1/mypages/posts/memberId) |
| **DELETE** /v1/withdrawal/{memberId} | [회원탈퇴](#회원탈퇴-get-/v1/withdrawal/info/memberId) |

## review
| Review | Descriptions |
|--|--|
| **GET** /v1/auth/review/{postId} | [리뷰페이지조회](#리뷰페이지조회-get-/v1/auth/review/{postId}) | 
| **POST** /v1/auth/review/{postId} | [리뷰페이지등록](#리뷰페이지등록-post-/v1/auth/review/{postId}) | 


