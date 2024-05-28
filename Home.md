# 프로젝트
## 프로젝트 개요
> ‘RPS-Machine (Rock-Paper-Scissors-Machine)’ 프로젝트는  
> MediaPipe와 KNN을 사용하여 손가락의 마디들을 인식하고 수학적인 계산을 통해 손 동작을 인식함으로써  
> 가위바위보 게임을 구현하는 것입니다.


** 가위바위보 게임 ( RPS Game ) **

![image](https://github.com/SEEU2U/RPS-Machine/assets/162940944/829df8d9-ce4f-45ef-92a2-a6ae4ecf5da8)

>〈 RPS-Machine의 메인화면 〉


## 게임 설명

> 이 게임은 손 동작을 인식하는 가위바위보 게임입니다.  
> 웹 캠을 통해 손 동작을 인식하여 가위바위보를 합니다.  
> 최대 2개의 손을 인식합니다.  
> 2개의 손이 웹 캠 화면을 통해 승부를 하며 먼저 5번을 이기는 사람이 게임에서 승리합니다.  
> ※ 웹 캠이 있어야지 게임을 실행 할 수 있습니다.  


## 동작 원리

![image](https://github.com/SEEU2U/RPS-Machine/assets/162940944/7afb92e7-2b38-4c10-b548-841c4563a6b3)


- 손가락 인식 [[MediaPipe]] 단계

> 이 단계에서 MediaPipe로 웹캠에서 나오는 화면에서 손가락을 포함한 손 전체를 인식합니다.  


- 손가락 마디 각도 계산 단계

> 앞에 단계에서 MediaPipe를 이용하여 손가락 뼈 마디를 인식하여 포인트를 남깁니다. 그 포인트들이 각각의 각도를 계산을 합니다.
> 이 과정을 통해서 손가락을 몇 번째 마디를 얼마나 구부려 있는지 알 수 있습니다.  


- 제스처 인식 [[KNN]] 단계

![image](https://github.com/SEEU2U/RPS-Machine/assets/162940944/e652cdba-c0ad-42d0-a008-22bca34e043d)

> 이 단계에서는 앞에 있었던 두 단계를 활용하여서 손을 인식한 장면이 위의 사진에 있는 파일처럼 학습된 파일을 사용하여 그 행동이 무엇인지 인식을 합니다.  


- 승자 결정 단계

> 승자 결정 단계에서는 앞에서 했던 내용들을 바탕으로 학습된 내용으로 비교하여 승자를 결정합니다.  

![스크린샷 2024-05-28 160301](https://github.com/SEEU2U/RPS-Machine/assets/162940944/4f4ad714-9af2-4994-99d3-bc6dd54616ff)
![스크린샷 2024-05-28 160233](https://github.com/SEEU2U/RPS-Machine/assets/162940944/0a1d5a77-d26b-46f9-9846-3eb20743148b)

>〈 RPS-Machine의 실행 후 승부 결과 화면 〉