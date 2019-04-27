# INYEONG-shell
소프트웨어전공 2016015878 김인영
시스템프로그래밍 중간 텀 프로젝트(나만의 쉘 만들기)

## 구상도
![flowChart](https://user-images.githubusercontent.com/42140395/56854072-ccce4c80-696b-11e9-98f1-359c1e3af922.jpg)
<br>전체적인 쉘 프로그램의 디자인은 우분투 터미널을 바탕으로 구상하였습니다. 프로그램 초기화면에 구현한 명령어 모음을 출력하고, [username@hostname:쉘 이름 /현재디렉토리] 의 형태와 함께 사용자입력을 "exit명령"을 받을 때 까지 계속 받도록 설계하였습니다. 명령의 성격은 크게 [단일명령], [복합명령]으로 구분되며 각각 다른 로직으로 명령이 수행되도록 처리했습니다. 추가로 이론수업시간에 배운 비동기 입출력 방식을 적용해보고자 "control + Z" signal이 들어올 경우 suspend 상태로 전환되지 않고 한 문장("Hummm... There is no break in here... (Press Enter)")이 출력되는 Easter Egg를 반영하였습니다.

 
### 동작화면(ubuntu)
![초기화면](https://user-images.githubusercontent.com/42140395/56854081-fb4c2780-696b-11e9-80cd-f07a4e0c023d.png)
<br>최대한 우분투와 UI가 비슷하도록 디자인을 설계하였습니다. 프로그램을 실행할 경우 콘솔 화면을 한 번 지운 후 구현한 단일명령의 목록과 기능을 간단히 정리한 Menu가 출력됩니다. "username@hostname" 부분과 "쉘 이름 /현재디렉토리"를 색과 콜론으로 구분하였습니다. 이 때 현재 디렉토리는 $HOME과 경로가 일치하면 "~", 그렇지 않은 경우 디렉토리 명이 너무 길어지는 것을 방지하고자 가장 하위 디렉토리만 출력하도록 구현했고, 이는 Mac 터미널의 영향을 받았습니다.<br><br>
![easterEgg](https://user-images.githubusercontent.com/42140395/56854090-161e9c00-696c-11e9-9b61-f5e0757d393e.png)
<br>Easter Egg 반영 모습입니다. 현재 git에 등록된 코드의 line 88의 주석을 해제할 경우(ubuntu 환경 한정) handler가 적용됨을 확인 가능합니다. 