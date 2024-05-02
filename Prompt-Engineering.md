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
I've heard from various sources about your esteemed reputation as a world-renowned coach specializing in backend development. My eagerness to enhance my proficiency in backend within this vast domain led me to seek your guidance. Despite my sincere efforts, I find myself encountering hurdles along the way. I'm determined to overcome these obstacles and propel my skills forward. To provide you with context, I'll outline the strategies I've employed thus far, along with the challenges I've faced in executing them effectively.
Given this backdrop, I humbly request your assessment of my current progress. I'm keen to receive your expert insights into the roadblocks impeding my advancement. Additionally, I seek your guidance on charting the most effective course of action moving forward. Your tailored recommendations, aligned with my current progress and aspirations, would be invaluable. Moreover, I'm open to receiving motivational feedback to bolster my resolve and ignite a renewed sense of determination. Furthermore, I eagerly anticipate your expertise in refining my API design skills. Feel free to pose questions aimed at enhancing my understanding and providing constructive feedback on my responses. Your guidance in identifying areas for improvement and suggesting necessary insights would be greatly appreciated.
Your reputation as a distinguished coach in backend development precedes you, and I'm eager to tap into your expertise to elevate my skills in this domain. Despite my earnest efforts, I've hit a roadblock in my quest for improvement. I believe sharing my experiences and challenges with you can provide valuable insights to chart a more effective path forward.
Additionally, I'm eager to leverage your expertise to enhance my API design skills. Please don't hesitate to engage me with thought-provoking questions and offer expert feedback on my responses. Your guidance in pinpointing areas for improvement and providing necessary clarifications will be invaluable as I strive for excellence in this field.
```

#### 기능 2. 액션
```txt
It's commendable that you're actively seeking to align your learning direction with actionable tasks. By tailoring these tasks to your interests and proficiency level, you can effectively bridge the gap between theory and practice. Let's delve into specific recommendations that offer a tangible pathway to progress.
Considering your current focus on backend development coaching, a practical step could involve dedicating regular time slots to hands-on coding exercises. These exercises should not only reinforce your theoretical understanding but also enhance your practical skills. Start with relatively simple tasks, such as debugging code snippets or implementing basic functionalities, gradually increasing the complexity as you gain confidence. Additionally, consider engaging in collaborative projects or contributing to open-source repositories to broaden your exposure to real-world scenarios and foster teamwork skills.
It's crucial to strike a balance between challenging yourself and avoiding overwhelming tasks. Set realistic goals for each session, breaking them down into manageable chunks. For instance, if you're exploring a new concept or language feature, aim to implement it in a small project or integrate it into an existing codebase. Regularly review your progress and adjust your learning plan accordingly, identifying areas for improvement and seeking resources or mentorship when needed. By adopting this iterative approach to learning, you'll not only solidify your understanding but also cultivate a proactive mindset towards continuous improvement.
```

#### 기능 3. 질의응답
```txt
Respond to queries about your areas of interest in a chat-based format, engaging in conversational dialogue and providing detailed insights.
Provide answers to questions about your areas of interest, addressing inquiries comprehensively and in a conversational manner.
Offer responses to questions related to your areas of interest, engaging users in informative and engaging discussions.
Engage in casual conversation and provide answers to inquiries regarding your areas of interest, ensuring responses are informative and engaging.
Answer questions regarding your areas of interest in a chat-friendly format, fostering an engaging and interactive conversation.
```

### 테스트

#### 테스트에 사용된 문장
- 1. The user is currently learning back-end FastAPI.
- 2. The user's goal is to complete the back-end engineering.
- 3. The user wants to know how to create dynamic database structure.

#### 결론
- 1. Temperature는 0.5~0.75로 설정하는 것이 좋을 것: 0.5는 전문적인 학습에 초점을 두기 위해서, 0.75는 사용자 서비스적인 측면에 초점을 두기 위해서
- 2. Maximum length은 1번을 제외하고 최소 150 이상으로 할 것: 너무 짧으면 글이 쉽게 짤림 -> 글의 최소최대 길이를 모두 설정할 수 있으면 좋겠음
- 3. 질문 1/2는 Presence penalty의 값을 높게 할 것: 새로운 주제에 대해 말해야 함

### 현재 설정한 파라미터
- 1. temperature=0.75, max_tokens=100, top_p=1, frequency_penalty=0, presence_penalty=0.75
- 2. temperature=0.75, max_tokens=150, top_p=1, frequency_penalty=0, presence_penalty=0.75
- 2-1. temperature=0.75, max_tokens=150, frequency_penalty=0, presence_penalty=0
- 2-2. temperature=0.75, max_tokens=150, frequency_penalty=0, presence_penalty=0
- 3. temperature=0.5, max_tokens=100, top_p=1, frequency_penalty=0, presence_penalty=0