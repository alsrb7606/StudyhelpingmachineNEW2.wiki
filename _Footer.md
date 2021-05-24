# Study Helping Machine

## Study Helping Machine이란 무엇인가?
EEG(뇌파센서)를 이용해 뇌파를 측정하고 집중력의 고하에 따라 음악을 자동으로 On/Off 해서 공부에 도움이 될 수 있도록 하는 앱

## Study Helping Machine을 어떻게 만드는가

* UI구성
1. Main_Activity.xml
2. Musicselect.xml
3. ui1.xml
4. ui5.xml
5. ui6.xml

* 뇌파센서 사용
>  Neurosky Starterkit사용

* 뇌파센서에 따라 음악이 재생되는 기능 구현
1. TgStreamReader객체 생성
2. TgStreamHandler객체 생성
3. BluetoothAdapter객체 생성
4. NskAlgo객체 생성

* 액티비티 구성
1. MainActivity.java
2. Musicselect.java 
3. ui1.java
4. ui5.java
5. ui6.java


## 날짜별 커밋내용 - 4월 28일 첫 커밋시작 ( MainUI )
1. 5월 9일 합친코드 실행에러수정(manifest file, music select file)
2. 5월 12일 UI 수정(music select , running , fause)
3. 5월 23일 블루투스 연결, AttStart(음악배열 및 재생)구현




