

# JAVA 개발 환경 셋팅


+ JDK 설치

  + 개인 컴퓨터 사양 :  Windows 10 64bit
  + JDK LTS 버전으로 설치 : JAVA 17
  + 설치 URL : https://www.oracle.com/java/technologies/downloads/#java17


+ JAVA 환경변수 설정

  + 실행창 (Window키 + R) 에서 sysdm.cpl 입력
  + 시스템 속성 -> 고급 -> 환경변수 설정
  + 사용자 변수에서 새로만들기 버튼 클릭
    ```
    - 변수 이름 : JAVA_HOME
    - 변수 값 : C:\Program Files\Java\jdk-17.0.5 ( JDK 설치 경로 적어주면 됨)
    ```
  + 시스템 변수 Path 편집 버튼  -> 새로 만들기 버튼 클릭
    ```
    %JAVA_HOME%\bin\
    ```
  + 설치 확인
    + 실행창 (Window키 + R) 에서 cmd 입력
    + prompt 창에 설치 버전 확인
      ```
      java -version
      ```

+ JAVA API 문서 설치

  + 설치 URL : https://www.oracle.com/java/technologies/javase-jdk17-doc-downloads.html

  + 설치 파일 압축 풀기
  + JDK 설치 폴더에 docs 폴더 복사 (C:\Program Files\Java\jdk-17.0.5)
  + API 설치 확인
    + 경로 : C:\Program Files\Java\jdk-17.0.5\docs\api 폴더 내 index.html 클릭


# Eclipse 설치 및 설정

+ Eclipse 설치 하기

  + 설치 URL : https://www.eclipse.org/downloads/packages/release/2022-12/r/eclipse-ide-enterprise-java-and-web-developers
  + 압축 파일 압축 풀기
  + 이클립스 폴더 JDK 설치 폴더로 이동  (개인 취향..)

