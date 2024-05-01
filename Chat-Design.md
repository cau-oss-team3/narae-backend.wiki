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
   "subtype": "Chat SubType Code <int>", // accept/reject, complete/fail/reset
   "chat-data": "string" // optional
}
```

#### Response
```json
{
   "type": "Chat Type Code <int>",
   "subtype": "Chat SubType Code <int>", // accept/reject, complete/fail/reset
   "chat-data": "string" // optional
}
```

### Chat Type Code
> |code|subtype|description|
> |----|-------------------------|-------------------------------|
> |0|x|QnA    - 멘토/사용자 발화|
> |1|x|QnA    - 멘토 정보 출력|
> |2|x|QnA    - 이전 대화 요약|
> |3|x|Action - 새로운 Action 요청|
> |4|0(reject), 1(accept)|Action - 설정(수락/거부)|
> |5|x|Action - 현재 Action 출력|
> |6|0(fail), 1(complete), 2(reset)|Action - 결과(완수/실패/재설정)|

## Chat Type

### QnA
#### 0. 사용자 발화 / 멘토 발화

Request

```json
{
   "seq": 0,
   "type": 0,
   "mentor": "백엔드 초고수 남 선생",
   "chat-data": "사용자 질문: WS이 뭐야",
}
```

Response

```json
{
   "seq": 1,
   "type": 0,
   "chat-data": "흠.. 그건 웹소켓의 약자란다. 계속 tcp connection을 유지하지.",
   "action-list": [ "Websocket 공부하고 글쓰기" ],
}
```

#### 1. 멘토 정보 출력

Request

Response

#### 2. 이전 대화 요약

Request

Response

#### 3. Action - 새로운 Action 요청


#### 4. Action - 설정(수락/거부)

Request
0(reject), 1(accept)

#### 5. 현재 Action 출력



#### 6. Action - 결과(완수/실패/재설정)

Request
0(fail), 1(complete), 2(reset)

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