# Back-End API Design

## Common Objects

<details>
   <summary>공통 정보 모음</summary>

### Mentor Detail

```json
{ 
   "mentor_name": "string",
   "mentor_field": "Field Code <int>", #그냥 int 하나로 하기로 함
   "mentor_sticc": "Mentor STICC <object>"
}
```

#### Field Code
> |code|description|
> |-----------|-----------|
> |0|백엔드|
> |1|프론트|
> |2|둘다|


#### Mentor STICC

```json
{ 
   "situation": "string",
   "task": "string",
   "intent": "string",
   "concern": "string",
   "calibrate": "string"
}
```

### Chat Data
```json
{ 
   "seq": "int", 
   "chat_type": "Chat Type Code <int>", 
   "chat_data": "string",
   "mentor": "int",
   "timestamp": "UnixTime Milliseconds <int>",
   "visibility": "Boolean"
}
```

### Chat Data(Request Only)
```json
{
   "chat_type": "Chat Type Code <int>",
   "chat_data": "string" // optional
}
```

### Chat Type Code
> |code|description|
> |----|-------------------------------|
> |0|QnA    - 사용자 발화|
> |1|QnA    - 멘토 발화|
> |2|QnA    - 멘토 정보 출력|
> |3|QnA    - 이전 대화 요약|
> |4|Acion 수락요청|
> |5|Acion 결과 제출 요청|
> |6|Acion Feedback 요청|
> |7|QnA Feedback 요청|
> |8|학습 방향 Feedback 요청|

Chat Type별 세부 Spec은 다음 페이지 참조
 - [Chat Type별 Spec](https://github.com/cau-oss-team3/narae/wiki/Chat-Design)

### Action Result Code
> |code|description|
> |----|-------------------------------|
> |0|Action 실패|
> |1|Action 완수|
> |2|Action 재설정|

</details>

## Auth

### 1.1 Login

<details>
 <summary><code>POST</code> <code><b>/auth/token_json</b></code> <code>Login</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|

##### Body

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | email      |  required | string   | 이메일  |
> | password      |  required | string   | 비밀번호  |


#### Responses

###### `200`
response
```json
{ 
   "isSuccess": true, 
   "token": "string" 
}
```
description
> 로그인 성공

###### `401`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```

description
> 틀린 비밀번호, 입력 양식 안맞을 때

###### `500`
response
```json
{
   "isSuccess": false,
   "err": "string" 
}
```
description
> 서버 오류

#### Etc

> 이미 있는 ID => 로그인 

> 없는 ID => 회원가입

</details>

### 1.2 ~~Logout~~ 스펙변경으로 미사용

<details>
 <summary><code>POST</code> <code><b>/auth/logout</b></code> <code>Logout</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization      |  required | string   | Auth 토큰  |

##### Body

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|


#### Responses

###### `200`
response
```json
{ 
   "isSuccess": true, 
}
```
description
> 로그아웃 성공

###### `412`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 존재하지 않는 Auth 토큰인 경우

###### `500`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

#### Etc

</details>

## Mentors

### 2.1 Mentors
<details>
 <summary><code>POST</code> <code><b>/mentors</b></code> <code>createMentor</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization      |  required | string   | Auth 토큰  |

##### Body

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> |       |  required | Mentor Detail (object)   | 멘토 정보  |


#### Responses

###### `200`

response
```json
{ 
   "isSuccess": true, 
   "id": "string" 
}
```

description

> 멘토 생성 성공

###### `413`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 토큰 `Length`가 너무 큼

###### `423`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 멘토 최대 생성 제한 도달

###### `500`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

#### Etc

> 멘토 최대 3명 생성 제한
> 백엔드 단에서 `Length` 제한하기

</details>


<details>
 <summary><code>GET</code> <code><b>/mentors</b></code> <code>getMentorList</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization      |  required | string   | Auth 토큰  |

##### Parameter

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|


#### Responses

###### `200`
response
```json
{ 
   "isSuccess": true, 
   "mentors": 
      [ 
         {
            "id": "string",
            "name": "string",
            "daily_action": "string"
         }
      ]
}
```
description
> 멘토 목록 가져오기 성공

> 멘토 목록이 없는 경우 빈 배열 리턴

> 예) 
```json
{ 
   "isSuccess": true, 
   "mentors": []
}
```

###### `500`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

#### Etc

> 

</details>

### 2.2 Mentor
<details>
 <summary><code>GET</code> <code><b>/mentors/{id}</b></code> <code>getMentor</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization      |  required | string   | Auth 토큰  |

##### Parameter

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | id      |  required | string   | 멘토 id  |

#### Responses

###### `200`
response
```json
{ 
   "isSuccess": true, 
   "id": "string", 
   "mentor_detail": "Mentor Detail <object>",
   "chat_history": "Chat Data <array>"
}
```
description
> 기존 멘토 정보 불러오기 성공

###### `404`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 해당 멘토 `id`가 없거나, 찾을 수 없음.

###### `500`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

#### Etc
> 

</details>


<details>
 <summary><code>PUT</code> <code><b>/mentors/{id}</b></code> <code>updateMentor</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization      |  required | string   | Auth 토큰  |

##### Parameter

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | id      |  required | string   | 멘토 id  |

##### Body

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> |       |  required | Mentor Detail (object)   | 멘토 정보  |


#### Responses

###### `200`
response
```json
{ 
   "isSuccess": true, 
   "id": "string" 
}
```
description
> 멘토 수정 성공

###### `404`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 해당 멘토 `id`가 없거나, 찾을 수 없음.

###### `413`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 토큰 `Length`가 너무 큼

###### `500`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

#### Etc

> 백엔드 단에서 `Length` 제한하기

</details>


<details>
 <summary><code>DELETE</code> <code><b>/mentors/{id}</b></code> <code>deleteMentor</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization      |  required | string   | Auth 토큰  |

##### Parameter

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | id      |  required | string   | 멘토 id  |


#### Responses

###### `200`
response
```json
{ 
   "isSuccess": true 
}
```
description
> 멘토 삭제 성공

###### `404`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 해당 멘토 `id`가 없거나, 찾을 수 없음.

###### `500`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

</details>

## Chat
### 3.1 Chat(WebSocket)

<details>
 <summary><code>WS</code> <code><b>/chat/{id}?token={token}</b></code> <code>endpointChat</code></summary>

#### Request
##### Parameter

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization      |  required | string   | Auth 토큰  |
> | id      |  required | string   | 멘토 id  |

##### Body

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | chat_type      |  optional | Chat Type - int | 채팅 종류  |
> | chat_data      |  optional | Chat Data(Request Only) | 사용자 발화 및 명령  |
 

#### Responses

###### `Success`
response
```json
{ 
   "isSuccess": true, 
   "chat_data": "Chat Data <object>"
}
```
description
> 서버 발화 수신

###### `Error`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

#### Etc

> 백엔드 단에서 `Length` 제한하기

> 제한 토큰 `Length` 초과 시 서버에서 Chat Type Code : `1`(멘토발화)로 경고 문구 발송

</details>

### 3.2 ChatHistory

<details>
 <summary><code>POST</code> <code><b>chat/chathistory/{mentor_id}?token={token}</b></code> <code>createChatHistory</code></summary>

#### Request
##### Parameter

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization      |  required | string   | Auth 토큰  |
> | id      |  required | string   | 멘토 id  |

##### Body

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> |chatting      |  required | Chatting | 채팅 저장할 채팅 내역|

##### Chatting type
seq : int <br>
chat_type : int <br>
chat_data : str <br>
timestamp : int <br>
visibility bool = True <br>

#### Responses

###### `Success`
response
```json
{ 
   "isSuccess": true, 
}
```
description
> 저장 성공

###### `413`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> token length가 너무 적음

</details>

### 3.2 ChatHistory

<details>
 <summary><code>GET</code> <code><b>chat/chathistory/{mentor_id}?token={token}</b></code> <code>getChatHistory</code></summary>

#### Request
##### Parameter

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization      |  required | string   | Auth 토큰  |
> | id      |  required | string   | 멘토 id  |

##### Body

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|

ChatHistory db <br>
user_id : int <br>
mentor_id : int <br>
seq : int <br>
type : int <br>
chat_data : string <br>
visibility : bool <br>
timestamp : int  <br>

#### Responses

###### `Success`
response
```json
{ 
   "isSuccess": true, 
   "chathistory" : "ChatHistory Object <array>"

}
```
description
> 불러오기 성공

###### `413`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> token length가 너무 적음

</details>


## Action
### 4.1 Action Recommend

<details>
 <summary><code>GET</code> <code><b>/action/recommend/{id}</b></code> <code>recommendAction</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization      |  required | string   | Auth 토큰  |

##### Parameter

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | id      |  required | string   | 멘토 id  |


#### Responses

###### `200`
response
```json
{ 
   "isSuccess": true, 
   "chat_data": "Chat Data <object>"
}
```
description
> 추천 Action 조회 성공

###### `500`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

#### Etc

> Response의 `chat_data`는 [Action 수락 요청](https://github.com/cau-oss-team3/narae/wiki/Chat-Design#3-action---action-%EC%88%98%EB%9D%BD-%EC%9A%94%EC%B2%AD) 참고

</details>



### 4.2 Action Current

<details>
 <summary><code>GET</code> <code><b>/action/current/{id}</b></code> <code>currentAction</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization      |  required | string   | Auth 토큰  |

##### Parameter

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | id      |  required | string   | 멘토 id  |


#### Responses

###### `200`
response
```json
{ 
   "isSuccess": true, 
   "action_list": [ "string" ]
}
```
description
> 현재 수락(진행중)한 Action list 조회 성공

###### `500`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

#### Etc

> 

</details>



### 4.3 Action Accept

<details>
 <summary><code>POST</code> <code><b>/action/accept</b></code> <code>acceptAction</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization      |  required | string   | Auth 토큰  |

##### Body

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | id      |  required | string   | 멘토 id  |
> | is_accept      |  required | boolean   | 수락 여부  |
> | action      |  optional | string   | 수락한 Action Candidate String  |


#### Responses

###### `200`
response
```json
{ 
   "isSuccess": true, 
   "chat_data": "Chat Data <object>"
}
```
description
> 해당 `action` 수락 또는 거절 성공
> `action` 수락 또는 거절에 성공했다는 안내를 Chat Data 형태로 반환

###### `404`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 해당 `action` Candidate가 없거나, 찾을 수 없음.

###### `500`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

#### Etc

> `is_accept`가 `false`인 경우 `action`값은 Request에 포함되지않거나, `null`임.

</details>



### 4.4 Action Result

<details>
 <summary><code>POST</code> <code><b>/action/result</b></code> <code>postActionResult</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization      |  required | string   | Auth 토큰  |

##### Body

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | id      |  required | string   | 멘토 id  |
> | result_code      |  required | Action Result Code(int)   | 결과코드  |
> | action      |  required | string   | 결과를 제출할 Action Candidate String  |
> | chat_data      |  optional | string   | 유저가 입력한 결과 내용  |


#### Responses

###### `200`
response
```json
{ 
   "isSuccess": true, 
   "chat_data": "Chat Data <object>"
}
```
description
> 해당 `action` 결과 제출 성공
> `action` 결과 제출에 성공했다는 안내 또는 기타 필요한 내용을 Chat Data 형태로 반환

###### `404`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 해당 `action`이 없거나, 찾을 수 없음.

###### `500`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

#### Etc

> //TODO @IamGroooooot 결과 코드 2 로 지정되어있는 결과 재설정(reset)은 어떤 기능임? 

</details>



//TODO 추가로 필요한 부분이 있으면 각자 추가바람


## Feedback
### 5.1 Feedback create
<details>
 <summary><code>POST</code> <code><b>/feedback/{mentor_id}</b></code> <code>createFeedback</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | Authorization      |  required | string   | Auth 토큰  |

##### Parameter

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | mentor_id      |  required | int | 멘토 id  |

##### Body

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | type       |  required | int | 0 = action, 1 = QnA, 2 = 학습 방향  |
> | content       |  required | string | user가 입력한 feedback  |
> | context       |  optional | string | feedback에 대한 메모  |


#### Responses

###### `200`
response
```json
{ 
   "isSuccess": true, 
   "chat_data": "Chat Data <object>" 
}
```
description
> Feedback 저장 성공
> `Feedback` 제출에 성공했다는 안내 또는 기타 필요한 내용을 Chat Data 형태로 반환

###### `413`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 토큰 legth가 너무 적음

###### `500`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

#### Etc

> 

</details>


## Debug

### 9.1 Daily Action List(Debug)

<details>
 <summary><code>GET</code> <code><b>/daily_actions</b></code> <code>getDailyActionList</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|

##### Parameter

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|


#### Responses

###### `200`
response
```json
{ 
   "isSuccess": true, 
   "daily_actions": 
      [
         "id": "string",
         "daily_action": "string"
      ]
}
```
description
> 오늘의 Action List 가져오기 성공

###### `500`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

#### Etc

> 

</details>

### 9.2 DailyAction(Debug)

<details>
 <summary><code>GET</code> <code><b>/daily_actions/{id}</b></code> <code>getDailyAction</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|

##### Parameter

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | id      |  required | string   | 멘토 id  |


#### Responses

###### `200`
response
```json
{ 
   "isSuccess": true, 
   "daily_action": "string"
}
```
description
> 해당 `id`의 오늘의 Action가져오기 성공

###### `404`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 해당 멘토 `id`가 없거나, 찾을 수 없음.

###### `500`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

#### Etc

> 

</details>


### 9.3 Chat history Summary(Debug)

<details>
 <summary><code>GET</code> <code><b>/chat-history/{id}</b></code> <code>getChatHistory</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|

##### Parameter

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | id      |  required | string   | 멘토 id  |


#### Responses

###### `200`
response
```json
{ 
   "isSuccess": true, 
   "id": "string",
   "summary": "string"
}
```
description
> 해당 `id`의 기존 대화 요약 가져오기 성공

###### `404`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 해당 멘토 `id`가 없거나, 찾을 수 없음.

###### `500`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

#### Etc

> 

</details>









---
### Template

<details>
 <summary><code>(POST, GET, PUT, DELECT)</code> <code><b>/URL</b></code> <code>기능명</code></summary>

#### Request
##### Header

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | headername1      |  required | string   | 설명  |

##### Body

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | parameter1      |  required | string   | 설명  |
> | parameter2      |  required | string   | 설명  |


#### Responses

###### `200`
response
```json
{ 
   "parameter1": "string", 
   "parameter2": "string"
}
```
description
> ~ 성공

###### `500`
response
```json
{ 
   "isSuccess": false, 
   "err": "string" 
}
```
description
> 서버 오류

#### Etc

> Template 출처
> - https://gist.github.com/azagniotov/a4b16faf0febd12efbc6c3d7370383a6#file-beautiful-rest-api-docs-in-markdown-md

</details>
