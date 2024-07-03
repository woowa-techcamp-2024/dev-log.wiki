## 요약
### 설치 순서
1. UEFI 설정
2. 파티셔닝
3. 마운트
4. 설치
5. 루트 디렉토리 변경
부가) timezone 설정 / locale 등 설정

### Pacman
: Arch-linux의 패키지 매니저

<<주의>>
```console
By default, the default repository is outdated in Arch Linux, so you will need to modify the default mirror list
```
pacman을 사용하려면 mirrorlist 수정이 필요하다.
```console
nano  /etc/pacman.d/mirrorlist
```


## 느낀점
### 고동훤
OS설치도중 오류지점을 찾지 못하면 과감하게 지우고 다시 시작하자.

## 강승훈

### [느낀점]

- 리눅스 하나로 많은 작업을 할 수 있다.
- 중간에 하나라도 빼먹으면 시스템 설정 한 것이 전부 사라지니 시스템 프로그래밍은 신중히 해야한다.
- 파일 시스템을 실제로 마운트 하는 과정이 신기했다.
    - 다만 중간에 뭘 빼먹었는지 마운트 지옥에서 빠져나갈 수 없었다.
- 전체적인 과정은 아래 링크를 참고하여 다음과 같이 진행했다.(물론 성공하진 못했다.)
    - Host의 저장소와 매핑(가상 머신이라 정보가 사라질 수 있다)
    - 네트워크 설정 및 확인
    - 디스크 파티션 및 마운트
    - 기타 필요한 시스템 기능 설치


[ref]
Arch-Linux 설치 : https://linuxsimply.com/linux-basics/os-installation/virtual-machine/arch-linux-on-vmware/
MySQL 설치 : https://dev.to/tinapyp/installing-and-configuring-mysql-on-arch-linux-11m1