### 1. 가상환경 설정하기

- Virtual Box를 활용해 Arch Linux를 가상 환경에서 사용하고자 합니다!
    - 메모리 8GB, 프로세서 4개, 디스크 공간 50GB 할당!
    

    <img width="1194" alt="Untitled" src="https://github.com/woowa-techcamp-2024/dev-log/assets/85854384/255b93e0-4bfc-42be-9d1c-0f228fd9da41">

    
- Arch Linux의 이미지를 다운받습니다.
    - https://archlinux.org/download/
- 다운받은 Arch Linux iso를 가상환경에 추가하고 실행합니다!

### 2. 리눅스 세팅하기

- 너무 어려워서,, 아래 블로그를 참고했습니다.
    
    https://dev-overload.tistory.com/13
    
- 크게 정리해보면
    - 파티션 분리를 통해 `EFI` 부팅 설정하기
    - 부트 파티션에 리눅스 + 부트로더 설치하기
    - 아크 세팅하기!

### 3. mysql 8.x 설치하기

- 방법을 잘 알지 못해 mariaDB로 대체
    - `sudo pacman -S mysql`
        - MySQL 설치하기!
    - `sudo mysql_install_db —user=mysql —basedir=/usr —datadir=/var/lib/mysql`
        - DB 정보를 설정합니다.
    - `sudo systemctl start mysqld`
        - mysqld을 실행합니다.
    - `sudo systemctl enable mysqld`
        - 시스템이 시작될때 항상 mysqld를 실행합니다.

### 4. Java 설치하기

- sdkman으로 설치
    - https://sdkman.io/install
    - `sdk list java`
        - 자바 목록 보기
    - `sdk install java [위 리스트에서 선택한 자바]`
        - 자바 목록 중 원하는 벤더 설치 명령
        - 이후 디폴트 설정 혹은 사용설정을 하면 됩니다.

### 5. WAS(Tomcat) 띄우기

- sudo pacman -S tomcat10
    - 이후 systemctl
- `java-was`  프로젝트 빌드해서 띄우기!
    - `slf4j` 클래스에 대해서 `NoSuchClassException`이 발생해요!
        - [fat-jar 빌드 방식](https://www.baeldung.com/gradle-fat-jar)을 적용하기!

### 6. WAS 외부에서 접속하기

- 포트포워딩 적용해서 내부 8080 포트를 외부 8080 포트로 포워딩!

<img width="512" alt="1" src="https://github.com/woowa-techcamp-2024/dev-log/assets/85854384/4393254e-85e6-4d5c-8039-4a997fe23d2a"> <img width="512" alt="2" src="https://github.com/woowa-techcamp-2024/dev-log/assets/85854384/9540bde0-9c90-4f24-9147-fc792d5236c9">
