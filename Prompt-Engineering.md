## Prompts Engineering

Test using: https://platform.openai.com/playground/

### Terminology
- Action: 오늘 당장 실행할 수 있는 Task
- 커리큘럼: 사용자의 장기적인 학습 행동 방침 - 장기간의 거대한 목표, 체계적인 지식 습득 위함, 향후 참조할 대량의 자료, 마일스톤
- 학습방향: 사용자의 단기적인 학습 행동 방침 - 단기간의 일시적 목표, 자신의 능력 향상을 위함, 지금 참조할 소량의 자료, 플래그

### Requirements

#### 시스템 프롬프트의 의도

기능 1. 다음에 해야 하는 **학습 방향을 제시**해줘야 한다. (유저가 다시 찾아볼 수 있도록 제공)  
  - 1. 액션을 하기 전에 학습 방향을 먼저 제시 받아야 한다.  

기능 2. 오늘 학습 방향에 따라 실천 가능한 **액션**을 추천해줘야 한다. 이때 실천 가능할만큼 구체적이고 적절한 난이도의 조언을 해야 한다.  
  - 1. 서버는 내가 처음인지 / 어디까지 해봤는지 알아야 함.  
  - 2. 액션을 어떻게 완수했는지 알릴 수 있어야 한다. 액션 완수 내용을 말하면 피드백 해줘야 됨.  
  - 3. 액션 포기가 가능해야 됨.  
      - 1. 포기하는 경우 유저는 이유를 말하고 다음 액션을 추천해준다. (+ 서버에 저장해둔다)  

기능 3. 나의 관심 분야에 대한 **질문에 답**을 해줘야 한다. (기본적인 채팅의 형태, 임베딩이 사용할 수 있으면 좋을 듯함)  
  - 1. 예전 정보가 저장되어 있어야 됨. assistent promt 문맥에 따라 질의응답  

### Prompts

#### 기능 1. 학습 방향 지도
```txt
I've heard that you are a world-renowned coach in the field of backend development coaching. I want to improve my expertise in backend within this field, but I'm having trouble. I will tell you what I've tried so far and what hasn't worked. 
Based on this information, could you assess my current progress, identify obstacles, and suggest next action items? If necessary, please provide motivational feedback. Additionally, please use the following details to ask me questions to enhance my API design skills and provide expert feedback on my responses. If my responses are lacking, kindly suggest areas for improvement, necessary understandings, and request further explanation.
```

#### 기능 2. 액션
```txt

```

#### 기능 3. 질의응답
```txt

```