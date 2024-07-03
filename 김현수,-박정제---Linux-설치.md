## **TODO**

### **기본미션**

**PC에 가상머신 등을 활용해서 Arch 리눅스를 설치한다. (도커 안 됨)설치된 리눅스를 세팅한다.MySQL 8.x를 설치한다.Java를 설치한다.WAS를 띄워본다.내 PC에서 가상머신의 WAS에 접속이 되는지 확인해 본다.**

### **추가 미션**

**기본 디스크 외에 가상 디스크를 추가한다.추가한 디스크를 마운트한다.추가한 파일 시스템에 파일을 작성해 본다.파일 시스템 없이 파일을 내용을 읽고 변경할 수 있는지 시도해 본다.**

## **기타**

**페어로 미션을 수행한다.결과를 데브로그 위키에 작성하고 댓글로 링크를 제출한다.**

[[Arch Linux - Downloads](https://archlinux.org/download/)](https://archlinux.org/download/)

[](https://support.broadcom.com/group/ecx/productdownloads?subfamily=VMware+Fusion)

![image](https://github.com/woowa-techcamp-2024/dev-log/assets/104267255/1c56d18c-aba4-44eb-9abe-ab82b0fea8cb)


[[MySQL - ArchWiki](https://wiki.archlinux.org/title/MySQL)](https://wiki.archlinux.org/title/MySQL)

```bash
sudo pacman -Syu
```

```bash
pacstrap -K /mnt base linux linux-firmware
```

# 후기

## 김현수

처음부터 설치하면서 해보니까 어려웠다. OS를 구동하기 위해 필요한 것들을 다시 생각해 볼 수 있어서 좋은 것 같다.

## 박정제

리눅스 설치 많이 해봤다고 생각해봤는데, 편한길만 걸었던 것 같다. 직접 부트 볼륨을 나누며 설치해본건 처음이라 배운게 많았습니다. 또, 공식 문서의 가이드를 잘 따르는것에 대한 중요성을 또 한번 배울 수 있었습니다.