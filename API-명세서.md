
# API 명세서

# 목차

- [User](#User)
- [Follow, Unfollow](#follow-unfollow)
- [Post](#post)
- [Like, Unlike](#like-unlike)
- [Comment](#comment)
- [Study](#study)
- [Tag](#tag)
- [Notify](#notify)
- [Chat](#chat)

## User

- 회원가입
    - API: /user/join/
    
    ```
    POST /user/join/
    ```
    
    - **Request**
    
    ```json
    // header
    {
      	"Content-type": "application/json"
    }
    
    // body
    {
    	  "data": {
    		  "email": String,
    		  "password": String
      	}
    }
    ```
    
    - **Response**
        - Success
        
        ```json
        {
            "message": "회원가입 성공",
            "data": {
        		    "email": String,
        		    "profileImage": null,
                "nickname": String,
                "about": String,
        				"id": Int,
                "login_method": String
            }
        }
        ```
        
        - Fail
        
        ```json
        {
            "detail": "메소드(Method) \"GET\"는 허용되지 않습니다."
        }
        ```
        
        ```json
        {
            "password": [
                "이 필드의 글자 수가  적어도 8 이상인지 확인하십시오."
            ]
        }
        ```
- 이메일 OTP
    - API: /user/otp/
    
    ```
    POST /user/join/
    ```
    
    - **Request**
    
    ```json
    // header
    {
      	"Content-type": "application/json"
    }
    
    // body
    {
    	  "data": {
    		  "email": String,
      	}
    }
    ```
    
    - **Response**
        - Success
        
        ```json
        {
            "message": "인증 번호 생성",
            "otp": String
        }
        ```
        
        - Fail
        
        ```json
        {
            "message": "이메일 주소를 입력하세요."
        }
        ```
- 로그인
    - API: /user/login/email/
    
    ```
    POST /user/login/email/
    ```
    
    - **Request**
    
    ```json
    // header
    {
      	"Content-type": "application/json"
    }
    
    // body
    {
    	  "data": {
    		  "email": String,
    		  "password": String
      	}
    }
    ```
    
    - **Response**
        - Success
        
        ```json
        {
            "message": "로그인 성공",
            "token": {
                "access": "xxxx.yyyy.zzzz",
                "refresh": "xxxx.yyyy.zzzz"
            },
            "user_info": {
                "email": String,
                "profileImage": null,
                "nickname": String,
                "about": String,
                "id": Int,
                "login_method": String
            },
            "follower": [],
            "notify": []
        }
        ```
        
        - Fail
        
        ```json
        {
            "message": "이메일과 비밀번호를 다시 확인해 주세요."
        }
        ```
        
- 프로필
    - API: /user/profile/
    
    ```
    GET /user/profile/
    ```
    
    - **Request**
    
    ```json
    // header
    {
      	"Content-type": "application/json",
    		"Authorization": "Bearer ${access}",
    }
    ```
    
    - **Response**
        - Success
        
        ```json
        {
            "serializer": {
                "nickname": String,
                "about": String
            },
            "my_posts": [],
            "follower": [],
            "following": []
        }
        ```
        
        - Fail
        
        ```json
        {
            "detail": "자격 인증데이터(authentication credentials)가 제공되지 않았습니다."
        }
        ```
        
- 프로필 수정
    - API: /user/profile/update/
    
    ```
    PUT /user/profile/update/
    ```
    
    - **Request**
    
    ```json
    // header
    {
      	"Content-type": "application/json",
    		"Authorization": "Bearer ${access}",
    }
    
    // body
    {
    	  "data": {
    		  "nickname": String,
    			"profileImage": File,
    		  "about": String
      	}
    }
    ```
    
    - **Response**
        - Success
        
        ```json
        {
            "email": String,
            "profileImage": null,
            "nickname": String,
            "about": String,
            "id": Int,
            "login_method": String
        }
        ```
        
- 비밀번호 변경
    - API: /user/profile/change-password/
    
    ```
    PUT /user/profile/change-password/
    ```
    
    - **Request**
    
    ```json
    // header
    {
      	"Content-type": "application/json",
    		"Authorization": "Bearer ${access}",
    }
    
    // body
    {
    	  "data": {
    			"current_password": String,
    		  "new_password": String
      	}
    }
    ```
    
    - **Response**
        - Success
        
        ```json
        {
            "message": "비밀번호 변경이 완료되었습니다."
        }
        ```
        
        - Fail
        
        ```json
        {
            "message": "현재 비밀번호가 일치하지 않습니다."
        }
        ```
        
- 회원탈퇴
    - API: /user/profile/delete/
    
    ```
    DELETE /user/profile/delete/
    ```
    
    - **Request**
    
    ```json
    // header
    {
      	"Content-type": "application/json",
    		"Authorization": "Bearer ${access}",
    }
    ```
    
    - **Response**
        - Success
        
        ```json
        {
            "message": "회원탈퇴 완료"
        }
        ```
        
        - Fail
        
        ```json
        {
            "detail": "찾을 수 없는 사용자",
            "code": "user_not_found"
        }
        ```
        

## Follow, Unfollow

- 팔로잉
    - API: /user/follow/
        
        ```markdown
        POST /user/follow/
        ```
        
    - Request
    
    ```json
    // header
        {
            "Content-type": "application/json",
            "Authorization": "Bearer ${access}",
        }
    
        // body
        {
            "data": 
    						{
                "follower_id": string,
                "target_id": string,
                }
        }
    ```
    
    - Response
        - Success
        
        ```json
        {
        		"message": "팔로우 추가 하셨습니다.",
        }
        ```
        
- 언팔로잉
    - API: /user/follow/
        
        ```markdown
        POST /user/follow/
        ```
        
    - Request
    
    ```json
    // header
        {
            "Content-type": "application/json",
            "Authorization": "Bearer ${access}",
        }
    
        // body
        {
            "data": 
    						{
                "follower_id": string,
                "target_id": string,
                }
        }
    ```
    
    - Response
        - Success
        
        ```json
        {
        		"message": "팔로우를 해제 하셨습니다.",
        }
        ```
        

## Post

- 게시글 목록
    - API: /post/
        
        ```
        GET /post/
        ```
        
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json"
        }
        
        // body
        {
        
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
                "posts": [Object]
            }
            ```
            
- 인기 게시물 목록
    - API: /post/recent/
        
        ```
        GET /post/recommended/
        ```
        
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json"
        }
        
        // body
        {
              
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
                "recommended_posts": [Object]
            }
            ```
            
- 게시글 작성
    - API: /post/write/
        
        ```
        POST /post/write/
        ```
        
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
            "Authorization": "Bearer ${access}",
        
        }
        
        // body
        {
            "writer_id": Int, 
            "title": String, 
            "content": String,
            "images": [File], 
            "is_active": Boolean 
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
                "message": "글 생성 완료"
            }
            ```
            
- 게시글 수정
    - API: /post/edit/<int:pk>
        
        ```
        PUT /post/edit/<int:pk>
        ```
        
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        		"Authorization": "Bearer ${access}",
        
        }
        
        // body
        {
            "post_id": Int, 
            "title": String, 
            "content": String,
            "images": [File] 
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
                "message": "글 수정 완료"
            }
            ```
            
        
- 게시글 삭제
    - API: /post/delete/<int:pk>
        
        ```
        DELETE /post/delete/<int:pk>
        ```
        
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        		"Authorization": "Bearer ${access}",
        
        }
        
        // body
        {
        		"post_id": Int
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
                "message": "글 삭제 완료"
            }
            ```
            
        
- 게시글 상세보기
    - API: /post/view/<int:pk>
        
        ```
        GET /post/view/<int:pk>
        ```
        
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json"
        
        }
        
        // body
        {
        		"post_id" : Int
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
            		"post": Object, 
                "comments": [Object], 
                "likes": Int, 
                "writer": Object 
            }
            ```
            
    
- 게시글 검색
    - API: /post/search/
        
        ```
        POST /post/search/
        ```
        
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json"
        
        }
        
        // body
        {
        	"data": {
        			"query" : String
        		}
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
            		"profiles": [Object], 
                "posts": [Object], 
                "studies": [Object] 
            }
            ```
            
        - Fail
            
            ```json
            {
            		"error": "Missing 'query' parameter"
            }
            ```
            

## Like, Unlike

- 좋아요
    - API: /post/like/
    
    ```
    POST /post/like/
    ```
    
    - **Request**
    
    ```json
    // header
    {
      	"Content-type": "application/json"
    		"Authorization": "Bearer ${access}",
    }
    
    // body
    {
        "post_id": Int
    }
    ```
    
    - **Response**
        - Success
        
        ```json
        {
            "detail": "Post liked successfully."
        }
        ```
        
        - Fail
        
        ```jsx
        {
            "detail": "You've already liked this post."
        }
        ```
        
- 좋아요 취소
    - API: /post/unlike/
    
    ```
    DELETE /post/unlike/
    ```
    
    - **Request**
    
    ```json
    ex)
    // header
    {
      	"Content-type": "application/json"
    		"Authorization": "Bearer ${access}",
    }
    
    // body
    {
        "post_id": Int
    }
    ```
    
    - **Response**
        - Success
        
        ```json
        ex)
        {
            "detail": "Post unliked successfully."
        }
        ```
        
        - Fail
        
        ```jsx
        ex)
        {
            "detail": "You haven't liked this post before."
        }
        ```
        

## Comment

- 댓글 작성
    - API: /post/comment/write/
    
    ```
    POST /post/comment/write/
    ```
    
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        		"Authorization": "Bearer ${access}",
        }
        
        // body
        {
        	  "data": {
        		  "comment": String,
        		  "post_id": Int,
        		}
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
                "message": "댓글 생성 완료",
            }
            ```
            
- 댓글 삭제
    - API: /post/comment/delete/
    
    ```
    DELETE /post/comment/delete/
    ```
    
    - **Request**
    
    ```json
    // header
    {
      	"Content-type": "application/json",
    		"Authorization": "Bearer ${access}",
    }
    
    // body
    {
    	  "data": {
    		  "comment_id": Int,
    		}
    }
    ```
    
    - **Response**
        - Success
            
            ```json
            {
                "message": "댓글 삭제 완료",
            }
            ```
            
- 대댓글 작성
    - API: /post/re-comment/write/
    
    ```
    POST /post/re-comment/write/
    ```
    
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        		"Authorization": "Bearer ${access}",
        }
        
        // body
        {
        	  "data": {
        		  "comment": String,
        		  "comment_id": Int,
        		}
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
                "message": "대댓글 생성 완료",
            }
            ```
            
        - Fail
        
        ```json
        {
            "message": "해당 게시물을 찾을 수 없습니다."
        }
        ```
        

## Study

- 스터디 모집 리스트
    - API: /study/
        
        ```
        GET /study/?page=<int:page>/
        ```
        
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        }
        
        // body
        {
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
            			"data": {
                            "studies": [Object],
                            "studies_all": Int
                        }
            }
            ```
            
- 스터디 모집 작성
    - API: /study/create/
        
        ```
        POST /study/create/
        ```
        
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        		"Authorization": "Bearer ${access}",
        
        }
        
        // body
        {
        	"data": {
        		  "leader_id": Int,
        	    "title": String,
        	    "description": String,
        	    "start_date": Date, 
        	    "end_date": Date,
        	    "online_offline": String,
        	    "location": String,
        	    "max_participants": Int,
        	    "status": String,
        	    "is_active": Boolean,
        			"tag": String
        		}
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
                "message" : "study create complete"
            }
            ```
            
- 스터디 모집 수정
    - API: /study/edit/
        
        ```
        PUT /study/edit/
        ```
        
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        		"Authorization": "Bearer ${access}",
        
        }
        
        // body
        {
        	"data": {
        		  "leader_id": Int,
        	    "title": String,
        	    "description": String,
        	    "start_date": Date, 
        	    "end_date": Date,
        	    "online_offline": String,
        	    "location": String,
        	    "max_participants": Int,
        	    "status": String,
        	    "is_active": Boolean
        			"tag": String
        		}
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
                "message": "스터디 정보를 수정하였습니다."
            }
            ```
            
    - **Response**
        - fail
            
            ```json
            # 수정된 참가자가 현재 참가자보다 적을 경우
            {
                "message": "수정된 참가자 수가 현재 참가자 수보다 적습니다."
            }
            ```
            
- 스터디 삭제
    - API: /study/delete/
        
        ```
        DELETE /study/delete/
        ```
        
        - **Request**
            
            ```json
            // header
            {
              	"Content-type": "application/json",
            		"Authorization": "Bearer ${access}",
            
            }
            
            // body
            {
            	"data": {
            			"study_id" : Int
            		}
            }
            ```
            
        - **Response**
            - Success
                
                ```json
                {
                    "message": "스터디를 삭제하셨습니다."
                }
                ```
                
- 스터디 디테일
    - API: /study/detail/
        - **Request**
            
            ```
            GET /study/detail/
            ```
            
            ```json
            // header
            {
              	"Content-type": "application/json"
            
            }
            
            // body
            {
            	"data": {
            			"study_id" : Int
            		}
            }
            ```
            
        - **Response**
            - Success
                
                ```json
                {
                    "data": {
                            "study": Object,
                            "tags": [Object],
                            "leader": Object,
                            "participants": [Object]
                        }
                }
                ```
                
- 스터디 참가
    - API: /study/join/
    
    ```
    POST /study/join/
    ```
    
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        		"Authorization": "Bearer ${access}",
        }
        
        // body
        {
        	  "data": {
        		  "study_id": Int,
        		}
        }
        ```
        
    
    - **Response**
        - Success
        
        ```jsx
        {
          "message": "스터디 참가가 완료되었습니다."
        }
        ```
        
        - fail
        
        ```jsx
        // 이미 참여한 경우
        {
          "message": "이미 참가한 스터디입니다."
        }
        
        // 참가 인원이 max인 경우
        {
          "message": "참가 인원이 마감되었습니다."
        }
        ```
        
- 스터디 취소
    - API: /study/cancel/
    
    ```
    DELETE /study/cancel/
    ```
    
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        		"Authorization": "Bearer ${access}",
        }
        
        // body
        {
        	  "data": {
        		  "study_id": Int,
        		}
        }
        ```
        
    - **Response**
        - Success
        
        ```jsx
        {
          "message": "스터디 참가가 취소되었습니다."
        }
        ```
        
        - fail
        
        ```jsx
        {
          "message": "참가하지 않은 스터디입니다."
        }
        ```
        

## Tag

- 태그 작성
    - API: /study/tag/write/
    
    ```
    POST /study/tag/write/
    ```
    
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        		"Authorization": "Bearer ${access}",
        }
        
        // body
        {
        	  "data": {
        		  "name": String,
        		  "study_id": Int,
        		}
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
                "message": "태그 추가 완료",
            }
            ```
            
    - **Response**
        - fail
            
            ```json
            {
                "message": "태그가 추가 된게 없습니다.",
            }
            ```
            
- 태그 삭제
    - API: /study/tag/delete/
    
    ```
    DELETE /study/tag/delete/
    ```
    
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        		"Authorization": "Bearer ${access}",
        }
        
        // body
        {
        	  "data": {
        		  "study_id": Int,
        		}
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
                "message": "태그 삭제 성공",
            }
            ```
            
    

## Notify

- 알림 불러오기기
    - API: /notify/
    
    ```
    GET /notify/
    ```
    
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        		"Authorization": "Bearer ${access}",
        }
        ```
        
    - **Response**
        - fail
        
        ```jsx
        {
        	  "notify": new_notifications
        }
        ```
        
        - fail
        
        ```jsx
        {
        	  "notify": null
        }
        ```
        
- 알림 받을 준비
    - API: /notify/user_id/
    
    ```
    WS /notify/<str:user_id>
    ```
    
    - **Request**
    
    ```json
    // onopen
    ```
    
    - **Response**
        - Success
            
            ```json
            {
                "data": Object,
            }
            ```
            

## Chat

- 채팅방 생성
    - API: /chat/join/
    
    ```
    POST /chat/join/
    ```
    
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        		"Authorization": "Bearer ${access}",
        }
        
        // body
        {
        	  "data": {
        		  "target": Int,
        		}
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
                "message": "채팅방 생성 성공",
            }
            ```
            
    - **Response**
        - fail
            
            ```json
            # 이미 채팅방이 존재하는 경
            {
                "message": "채팅방이 이미 존재합니다.",
            }
            ```
            
- 채팅방 삭제
    - API: /chat/delete/
    
    ```
    DELETE /chat/delete/
    ```
    
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        		"Authorization": "Bearer ${access}",
        }
        
        // body
        {
        	  "data": {
        		  "target": Int,
        		}
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
                "message": "채팅방이 삭제 되었습니다.",
            }
            ```
            
    - **Response**
        - fail
            
            ```json
            {
                "message": "이미 삭제된 채팅방 입니다.",
            }
            ```
- 채팅 차단
    - API: /chat/blacklist/add/
    
    ```
    POST /chat/blacklist/add/
    ```
    
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        		"Authorization": "Bearer ${access}",
        }
        
        // body
        {
        	  "data": {
        		  "target": Int,
        		}
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
                "message": "해당 유저를 차단하였습니다.",
            }
            ```
            
    - **Response**
        - fail
            
            ```json
            {
                "message": "이미 차단한 유저입니다.",
            }
            ```

- 채팅 차단 해제
    - API: /chat/blacklist/del/
    
    ```
    DELETE /chat/blacklist/del/
    ```
    
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        		"Authorization": "Bearer ${access}",
        }
        
        // body
        {
        	  "data": {
        		  "target": Int,
        		}
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
                "message": "차단이 해제되었습니다.",
            }
            ```
            
    - **Response**
        - fail
            
            ```json
            {
                "message": "이미 해제된 유저입니다.",
            }
            ```
- 스터디 채팅방 입장
    - API: /chat/studychatjoin/
    
    ```
    POST /chat/studychatjoin/
    ```
    
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        		"Authorization": "Bearer ${access}",
        }
        
        // body
        {
        	  "data": {
        		  "target": Int,
        		}
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
                "message": "단체 채팅방에 참가하였습니다.",
            }
            ```
            
    - **Response**
        - fail
            
            ```json
            {
                "message": "존재하지 않는 채팅방입니다.",
            }
            ```
            
- 스터디 채팅방 나가
    - API: /chat/studychatleave/
    
    ```
    DELETE /chat/studychatleave/
    ```
    
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        		"Authorization": "Bearer ${access}",
        }
        
        // body
        {
        	  "data": {
        		  "group_chat_id": Int,
        		}
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
                "message": "단체 채팅방을 떠났습니다.",
            }
            ```
            
    - **Response**
        - fail
            
            ```json
            {
                "message": "단체 채팅방을 찾을 수 없거나 소속되어 있지 않습니다.",
            }
            ```

- 생성된 채팅방 목록
    - API: /chat/
    
    ```
    GET /chat/
    ```
    
    - **Request**
    
    ```json
    // header
    {
      	"Content-type": "application/json",
    		"Authorization": "Bearer ${access}",
    }
    ```
    
    - **Response**
        - Success
            
            ```json
            {
                "data": [Object],
            }
            ```
            
- 채팅이 가능한 유저목록
    - API: /chat/following/
    
    ```
    GET /chat/following/
    ```
    
    - **Request**
        
        ```json
        // header
        {
          	"Content-type": "application/json",
        		"Authorization": "Bearer ${access}",
        }
        ```
        
    - **Response**
        - Success
            
            ```json
            {
                "following": [Object],
            }
            ```
            
- 채팅방 입장
    - API: /chat/<str:room_name>/
    
    ```
    WS /chat/<str:room_name>/
    ```
    
    - **Request**
    
    ```json
    // onopne
    {
      	"method": "join",
        "message": "join"
    }
    ```
    
    - **Response**
        - Success
            
            ```json
            {
                "message": Object,
                "status": String
            }
            ```
            
- 메시지 보내기
    - API: /chat/<str:room_name>/
    
    ```
    WS /chat/<str:room_name>/
    ```
    
    - **Request**
        
        ```json
        // send
        {
          	"method": "message",
            "message": String,
            "writer": Int
        }
        ```
        
    - **Response**
        - Success