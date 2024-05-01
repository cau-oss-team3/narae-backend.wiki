# Chat Type별 세부 이벤트 설계

## 공용

### QnA Chat

#### Request

유저 입장에서 채팅 보내기에 해당

```json
{
   "seq": "int",
   "type": "Chat Type Code <int>",
   "mentor": "mentor id",
   "chat-data": "string",
}
```

#### Response

```json
{
   "seq": "int",
   "type": "Chat Type Code <int>",
   "chat-data": "string",
   "action-list": [ "string" ],
}
```

### System Chat

#### Request
```json
{
   "type": "Chat Type Code <int>",
   "subtype": "string", // accept/reject, complete/fail/reset
   "chat-data": "string" // optional
}
```

#### Response
```json
{
   "type": "Chat Type Code <int>",
   "subtype": "string", // accept/reject, complete/fail/reset
   "chat-data": "string" // optional
}
```

### Chat Type Code
> |code|subtype|description|
> |----|-------------------------|-------------------------------|
> |0|x|QnA    - 사용자 발화|
> |1|x|QnA    - 멘토 정보 출력|
> |2|x|QnA    - 이전대화 요약|
> |3|x|QnA    - 멘토 발화|
> |4|x|Action - 새로운 Action 요청|
> |5|0(reject), 1(accept)|Action - 설정(수락/거부)|
> |6|x|Action - 현재 Action 출력|
> |7|0(fail), 1(complete), 2(reset)|Action - 결과(완수/실패/재설정)|

## Chat Type

### QnA
#### \0. 사용자 발화
#### \1. 멘토 정보
#### \2. 이전 대화 요약
#### \3. 
#### \4. 사용자 발화
#### \5. 사용자 발화
#### \6. 사용자 발화
#### \7. 사용자 발화


---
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