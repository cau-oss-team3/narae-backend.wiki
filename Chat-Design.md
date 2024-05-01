# Chat Type별 세부 이벤트 설계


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