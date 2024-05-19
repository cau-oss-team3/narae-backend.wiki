# Chat Type별 세부 이벤트 설계

## 공용

### Chat

#### Request

유저 입장에서 채팅 보내기에 해당

```json
{
   "chat_type": "Chat Type Code <int>",
   "chat_data": "string",
}
```

#### Response

```json
{
   "seq": "int",
   "type": "Chat Type Code <int>",
   "chat_data": "string",
   "candidates": [ "string" ],
   "timestamp": "UnixTime Milliseconds <int>",
   "visibility": "Boolean"
}
```

### System Chat

#### Request
```json
{
   "type": "Chat Type Code <int>",
   "subtype": "Chat SubType Code <int>", // accept/reject, complete/fail/reset
   "chat_data": "string" // optional
}
```

#### Response
```json
{
   "type": "Chat Type Code <int>",
   "subtype": "Chat SubType Code <int>", // accept/reject, complete/fail/reset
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


### Action Result Code
> |code|description|
> |----|-------------------------------|
> |0|Action 실패|
> |1|Action 완수|
> |2|Action 재설정|

## Chat Type

### QnA
#### 0. 사용자 발화 / 멘토 발화

Request

```json
{
   "type": 0,
   "mentor": "백엔드 초고수 남 선생",
   "chat_data": "사용자 질문: WS이 뭐야",
}
```

Response

```json
{
   "seq": 1,
   "type": 1,
   "chat_data": "흠.. 그건 웹소켓의 약자란다. 계속 tcp connection을 유지하지.",
   "candidates": [ "Websocket 공부하고 글쓰기" ],
   "timestamp": "1714552630038"
}
```

#### 1. 멘토 정보 출력

Request

Response

#### 2. 이전 대화 요약

Request

Response



#### 3. Action - Action 수락 요청

Server

```json
{
   "seq": 123,
   "type": 4,
   "chat_data": "당신을 위해 오늘 할 일을 준비했어요!",
   "candidates": [ "Action 1", "Action 2", "Action 3" ],
   "timestamp": "1714552630038"
}
```

Client

- HTTP [Action 수락 API](https://github.com/cau-oss-team3/narae/wiki/API-Design#43-action-accept) 호출
> 수락/거부




// 이하 HTTP API로 

#### 4. Action - 새로운 Action 요청

- HTTP [Action 추천 API](https://github.com/cau-oss-team3/narae/wiki/API-Design#41-action-recommend)


#### 5. 현재 Action 조회

- HTTP [현재 Action 조회 API](https://github.com/cau-oss-team3/narae/wiki/API-Design#42-action-current)

#### 6. Action - 결과(완수/실패/재설정)

- HTTP [Action 결과 제출 API](https://github.com/cau-oss-team3/narae/wiki/API-Design#44-action-result)

#### 7. Acion Feedback 요청

Server

```json
{
   "seq": 123,
   "type": 6,
   "chat_data": "Acion 기능에 대해 여러분의 피드백을 요청합니다.",
   "candidates": [],
   "timestamp": "1714552630038"
}
```

Client

- HTTP [Feedback 제출 API](https://github.com/cau-oss-team3/narae/wiki/API-Design#51-feedback-create) 호출
> 제출


#### 8. QnA Feedback 요청

Server

```json
{
   "seq": 123,
   "type": 7,
   "chat_data": "QnA 기능에 대해 여러분의 피드백을 요청합니다.",
   "candidates": [],
   "timestamp": "1714552630038"
}
```

Client

- HTTP [Feedback 제출 API](https://github.com/cau-oss-team3/narae/wiki/API-Design#51-feedback-create) 호출
> 제출

#### 9. 학습 방향 Feedback 요청

Server

```json
{
   "seq": 123,
   "type": 8,
   "chat_data": "학습 방향 기능에 대해 여러분의 피드백을 요청합니다.",
   "candidates": [],
   "timestamp": "1714552630038"
}
```

Client

- HTTP [Feedback 제출 API](https://github.com/cau-oss-team3/narae/wiki/API-Design#51-feedback-create) 호출
> 제출