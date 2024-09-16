



### 1. 포탈 등록
![image](https://github.com/user-attachments/assets/3cef76da-5871-4111-b751-d678c4430de3)

PortalID : 씬에 있는 포탈의 ID이다. 포탈의 ID는 Unique 해야 한다.
SceneID : 포탈을 탔을 때 전환되는 씬의 ID이다.
Destination : 포탈을 탔을 때 전환된 후 플레이어의 위치값이다.

### 2. 씬 등록
![image](https://github.com/user-attachments/assets/21bdc454-bed5-4ffb-9744-dac096bfa184)
![image](https://github.com/user-attachments/assets/990725f6-d48c-4dfa-8bc9-65694de60922)

SceneID : 각 씬의 ID이다.
SceneName : 빌드 세팅에서 추가된 씬의 이름이다.

### 3. 원하는 씬에 포탈(SceneTransitionZone) 프리팹 추가
![image](https://github.com/user-attachments/assets/2c195000-8e73-4ca5-b595-a8147847bdc2)

원하는 씬에 포탈을 추가하고 콜라이더 크기를 조절한다.

### 4. 포탈 프리팹에 포탈 아이디 등록
![image](https://github.com/user-attachments/assets/1934bf01-895c-462f-8a37-4e9c8412cde7)

포탈 프리팹의 컴포넌트에서 ID를 설정한다.