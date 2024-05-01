# Back-End API Design

## Common Objects

<details>
   <summary>공통 정보 모음</summary>

### Mentor Detail

```json
{ 
   "mentor-name": "string",
   "mentor-field": 
      [
         "Field Code <int>"
      ]
   ,
   "mentor-sticc": "Mentor STICC <object>"
}
```

#### Field Code
> |code|description|
> |-----------|-----------|
> |0|백엔드|
> |1|프론트|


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
   "type": "Chat Type Code <int>", 
   "chat-data": "string",
   "action-list": [ "string" ],
   "timestamp": "UnixTime Milliseconds <int>"
}
```
### Chat Data(Request Only)
```json
{
   "type": "Chat Type Code <int>",
   "subtype": "string", // accept/reject, complete/fail/reset
   "chat-data": "string" // optional
}
```

#### Chat Type Code
> |code|subtype|description|
> |----|-------------------------|-------------------------------|
> |0|x|QnA    - 사용자 발화|
> |1|x|QnA    - 멘토정보|
> |2|x|QnA    - 이전대화 요약|
> |3|x|QnA    - 멘토 발화|
> |4|x|Action - 새로운 Action 요청|
> |5|0(reject), 1(accept)|Action - 설정(수락/거부)|
> |6|x|Action - 가져오기|
> |7|0(fail), 1(complete), 2(reset)|Action - 결과(완수/실패/재설정)|

ex) Action 수락 요청

```json
{
   "seq": 123, 
   "type": 4, 
   "chat-data": "대충 수락 해달라는 내용",
   "action-list": [ "액션 1", "액션 2", "액션 3" ],
   "timestamp": "1714524205000"
}
```

ex) Action 받기

```json
{ 
   "type": 5,
   "chat-data": "액션 1"
}
```

ex) Action 거부

```json
{ 
   "type": 6
}
```

ex) Action 완수 여부 질문

```json
{ 
   "seq": 123, 
   "type": 7, 
   "chat-data": "대충 Action 1 완수했냐는 내용",
   "timestamp": "1714524205000"
}
```

ex) Action 완수

```json
{ 
   "type": 8, 
   "chat-data": "대충 사용자가 입력한 완수 내용"
}
```

ex) Action 실패

```json
{ 
   "type": 9, 
   "chat-data": "대충 사용자가 입력한 실패 이유"
}
```

</details>

## Auth

### 1.1 Login

<details>
 <summary><code>POST</code> <code><b>/auth/login</b></code> <code>Login</code></summary>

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
> 틀린 비밀번호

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

### 1.2 Logout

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
> | mentor-detail      |  required | Mentor Detail (object)   | 멘토 정보  |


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
            "daily-action": "string"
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
   "mentor-detail": "Mentor Detail <object>",
   "chat-history": "Chat Data <array>"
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
> | mentor-detail      |  required | Mentor Detail (object)   | 멘토 정보  |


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


## Chat
### 3.1 QnA Chat(WebSocket)

<details>
 <summary><code>WS</code> <code><b>/chat/qna/{id}</b></code> <code>endpointQnAChat</code></summary>

#### Request
##### Parameter

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | id      |  required | string   | 멘토 id  |

##### Body

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | token      |  required | string   | Auth 토큰  |
> | chat-data      |  optional | Chat Data(Request Only) | 사용자 발화 및 명령  |


#### Responses

###### `Success`
response
```json
{ 
   "isSuccess": true, 
   "chat-data": "Chat Data <object>"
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

> 제한 토큰 `Length` 초과 시 서버에서 Chat Type Code : `3`(멘토발화)로 경고 문구 발송

</details>

### 3.2 Action Chat(WebSocket)

<details>
 <summary><code>WS</code> <code><b>/chat/action/{id}</b></code> <code>endpointActionChat</code></summary>

#### Request
##### Parameter

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | id      |  required | string   | 멘토 id  |

##### Body

> | name      |  type     | data type               | description                                                           |
> |-----------|-----------|-------------------------|-----------------------------------------------------------------------|
> | token      |  required | string   | Auth 토큰  |
> | chat-data      |  optional | Chat Data(Request Only) | 사용자 발화 및 명령  |


#### Responses

###### `Success`
response
```json
{ 
   "isSuccess": true, 
   "chat-data": "Chat Data <object>"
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

> 제한 토큰 `Length` 초과 시 서버에서 Chat Type Code : `3`(멘토발화)로 경고 문구 발송

</details>








## Debug

### 9.1 Daily Action List(Debug)

<details>
 <summary><code>GET</code> <code><b>/daily-actions</b></code> <code>getDailyActionList</code></summary>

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
   "daily-actions": 
      [
         "id": "string",
         "daily-action": "string"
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
 <summary><code>GET</code> <code><b>/daily-actions/{id}</b></code> <code>getDailyAction</code></summary>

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
   "daily-action": "string"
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
