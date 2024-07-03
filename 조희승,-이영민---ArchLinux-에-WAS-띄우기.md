# 수업 목표
- PC에 가상머신 등을 활용해서 Arch 리눅스를 설치한다. (도커 안 됨)
- 설치된 리눅스를 세팅한다.
- MySQL 8.x를 설치한다.
- Java를 설치한다.
- WAS를 띄워본다.
- 내 PC에서 가상머신의 WAS에 접속이 되는지 확인해 본다.

# 사용 VM
- oracle virtual Box

# 경험
- 처음 ios 파일로 운영체제를 설치했을 때 booting 모드인걸 모르고 바로 사용가능하게 실행된 상태라 착각했습니다.
  - mysql 설치 명령어 수행시 block nodes 부족 오류를 보고 어딘가 잘못되었다 생각했습니다.
  - 설치(설정) 방법에 관해 정리한 블로그를 따라 진행했습니다.
  - 터미널에서 mysql, java 설치 git 사용은 어렵지 않았습니다.
- 블로그에서와 다르게 설치 중 문제가 발생해서 gpt의 도움을 받았습니다
  - archinstall 시 waiting 출력후 아무 동작 없음
  - 해결 명령어 "sudo systemctl mask reflector.service "  
- spring 만 gradle로 빌드해 봤지 순수 java 프로그램을 해 본적이 없었습니다. 라이브러리와 함께 java 파일을 빌드할 수 있도록 build.gradle 작성법을 익혔습니다.
- virtual box를 사용해 보는게 오랜만이라 host os 와 통신을 맺는 과정에서 살짝 해맸습니다.

# 결과
- 이영민 성공 결과
![image](https://github.com/woowa-techcamp-2024/dev-log/assets/41008731/1e848f34-9bae-4e0f-ac4c-3f234980da45)

- 조희승 성공 결과
![image](https://github.com/woowa-techcamp-2024/dev-log/assets/41008731/0bb6b361-9413-4e04-830c-5ceab8460268)


# reference
- archlinux 설치 방법 블로그
  - https://medium.com/@seominsang/vmware%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-arch-linux-%EC%84%A4%EC%B9%98-584dc4d547da
- archlinux mysql 가이드
  - https://www.atlantic.net/dedicated-server-hosting/how-to-install-mysql-on-arch-linux/