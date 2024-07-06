## 전반적 흐름

1. Virtual Box 설치

2. Arch Linux iso* 설치

3. Virtual Box에 Arch Linux iso 임포트

4. 가상 머신에 Arch Linux 설치
  - https://dev-overload.tistory.com/13
  - 파티션 설정, 파티션 마운팅, 시스템 설정 (타임존, 로케일 등), 사용자 계정 생성


<br> <br>

## 용어 정리

**iso**

- 광 디스크 파일 시스템을 포함하여 디스크 섹터별로 광 디스크에 기록되는 모든 내용을 포함하는 디스크 이미지
  - https://en.wikipedia.org/wiki/Optical_disc_image

**GPT(GUID Partition Table)**

- GUID (Globally Unique Identifier)
  - 응용 소프트웨어에서 사용되는 유사 난수
- Partition Table 
  - https://recoverit.wondershare.com/partition-tips/what-is-partition-table.html
  - HDD 또는 SSD의 부트 섹터에 저장되어 드라이브로 분할되는 방식을 설명하는 데이터
  - 파티션 데이터 또는 파티션 맵이 저장되고 사용자가 이해할 수 있도록 구성

**EFI(Extensible Firmware Interface)**

- 컴퓨터 하드웨어 부팅에 사용되는 플랫폼 펌웨어 아키텍처와 운영 체제와의 상호 작용을 위한 인터페이스를 정의하는 사양

**chroot**

- 특정 디렉토리 경로를 root로 지정하여 환경을 분리할 수 있으며, 상위 디렉토리에 프로세스가 접근할 수 없도록 설정

**GRUB**

- GNU 프로젝트의 부트로더이다. 대부분 운영 체제의 커널을 불러올 수 있으며, 인자를 넘겨 줄 수도 있다.
- 부트로더: 컴퓨터에서 사용자가 운영 체제를 시동할 때 운영 체제를 시작하는 부트스트래핑 시작이다.

<br> <br>

## 배운 점
Ubuntu에서 사용하던 기능들이 기본으로 사용할 수 있는 기능들이 아님을 인지하게 되었습니다.  
디스크 파티셔닝, 부트 로더, 네트워크 매니저 등 OS 커널에서 설치하는 과정을 거쳐야,  
비로소 Ubuntu에서 편하게 사용하던 기능들을 사용자가 사용할 수 있게 됨을 얕게나마 배울 수 있는 경험이었습니다.

파티션 설정, 마운팅, 로케일 설정 등 운영체제를 제대로 사용하기 위해 세팅해야 하는 것들을 arch linux에서는 직접, Ubuntu에서는 초기 안내로 대체해준다는 점을 배웠습니다.
부트로더가 초기에 Os를 불러와서 실행시킨다~ 라고만 알고 있었는데, 한번 공부해보고 싶습니다.
