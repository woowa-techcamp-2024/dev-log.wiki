# 결과
- ArchLinux 설치 완료
- pacman을 통해 MariaDB, git, JDK 설치
- was project git clone 후 gradle build
- LoggerFacory NoClasssDefFoundError 발생 -> 아마 dependency때문이 아닐까 추측중,,,,흑흑



# 과정

**`timedatectl set-ntp true`**

`timedatectl`을 사용하여 Network Time Protocol(NTP) 동기화를 활성화하는 명령어

→ `sudo timedatectl set-timezone Asia/Seoul` 을 통해 타임존 설정함

---

**설치 후**

df -h를 하면 기본 관련밖에 없는 것으로 보이는데, 

**`fdisk -l`을 하면**

partition을 나타내는 게 뭐지

```
root@archiso ~ # fdisk -l
Disk /dew/sda: 128 GiB, 137438953472 bytes, 268435456 sectors
Disk model: QEMU HARDDISK
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 butes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes

Disk /dev/loop0: 795.73 MiB, 834379776 bytes, 1629648 sectors
Units: sectors of 1 * 512 = 512 butes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
```

- 첫 번째 섹션: 현재 할당된 전체 저장소 용량
- 두 번째 섹션: ISO 현재 임시 저장소 용량이라고 보면 됨

1. 두 개의 디스크 존재 → `/dev/sda`와 `/dev/loop0`
2. `/dev/sda`
    - 용량: 128 GiB (137,438,953,472 바이트)
    - 섹터 수: 268,435,456
    - 디스크 모델: QEMU HARDDISK (가상 하드디스크임을 시사)
    - 섹터 크기: 논리/물리 모두 512 바이트
    - 최소/최적 I/O 크기: 512 바이트
3. `/dev/loop0`
    - 용량: 795.73 MiB (834,379,776 바이트)
    - 섹터 수: 1,629,648
    - 섹터 크기: 논리/물리 모두 512 바이트
    - 최소/최적 I/O 크기: 512 바이트
4. `/dev/sda`는 주 저장 장치, `/dev/loop0`는 라이브 시스템이나 이미지 파일과 관련된 루프 장치

**`cfdisk`**

한후 gpt를 설정 → UEFI 뭐시기

partitoin을 설정해야하는데

Boot partition

Swap partition

EFI system partion을 설정해야함

root

home 파티션을 설정해야함

<img width="1891" alt="image" src="https://github.com/woowa-techcamp-2024/dev-log/assets/111269144/4faa2569-6359-4e80-b5de-fbd047b16e29">

lsblk 명령을 통해

final partition table 확인

루트 파티션, 부트, 루트, 추가 파티션은

```bash
mkfs.ext4 /dev/sda4
```

를 통해 포맷하는데 

EFI 시스템 파티션은 FAT32로 포맷

---

df -h /를 했는데 

`pacstrap /mnt base linux linux-firmware base-devel grub nano efibootmgr networkmanager`

<img width="1693" alt="image" src="https://github.com/woowa-techcamp-2024/dev-log/assets/111269144/c889125c-8650-42b0-b9a4-ca9b07f0a851">

`pacstrap`은 Arch Linux 설치 스크립트의 일부로, 기본 시스템 패키지를 설치하는 데 사용됩니다.

- **pacstrap**: Arch Linux 기본 시스템과 패키지를 설치하는 스크립트입니다.
- **/mnt**: 설치할 대상 디렉토리입니다. 일반적으로 루트 파일 시스템이 마운트된 디렉토리입니다.
- **base**: Arch Linux의 필수 기본 패키지입니다.
- **linux**: 리눅스 커널 패키지입니다.
- **linux-firmware**: 리눅스 커널에서 사용되는 펌웨어 패키지입니다.
- **base-devel**: 컴파일 및 개발에 필요한 기본 개발 도구 패키지 모음입니다.
- **grub**: GRUB 부트로더 패키지입니다. 시스템 부팅을 관리합니다.
- **nano**: 텍스트 편집기 패키지입니다. 구성 파일을 편집할 때 사용됩니다.
- **efibootmgr**: EFI 부트 매니저입니다. UEFI 시스템에서 부팅 항목을 관리하는 데 사용됩니다.
- **networkmanager**: 네트워크 관리 도구 패키지입니다. 네트워크 연결을 관리합니다.

---

설치한 후

genfstab -U /mnt >> /mnt/etc/fstab

arch-chroot /mnt

시간대 설정

ln -sf /usr/share/zoneinfo/Asia/Seoul /etc/localtime

hwclock --systohc

mkinitcpio -P

로케일 설정 파일을 편집하고 한국어 로케일을 생성합니다.

```
nano /etc/locale.gen
```

`ko_KR.UTF-8 UTF-8` 라인을 언주석 처리 (라인 앞의 `#`를 제거):

```
# ko_KR.UTF-8 UTF-8
ko_KR.UTF-8 UTF-8
```

파일을 저장하고 나옵니다. 그런 다음 로케일을 생성합니다.

```
locale-gen
```

로케일 설정을 파일에 저장합니다.

```
echo "LANG=ko_KR.UTF-8" > /etc/locale.conf
```

### 2. 호스트네임 설정

시스템의 호스트네임을 설정합니다.

```
sh코드 복사
echo "myhostname" > /etc/hostname

```

### 3. `hosts` 파일 설정


```
sh코드 복사
nano /etc/hosts

```

다음 내용을 추가합니다:

```
127.0.0.1   localhost
::1         localhost
127.0.1.1   woowacamp_cm.localdomain woowacamp_cm

```

### 4. 초기 램 디스크 생성

```
mkinitcpio -P
```

### 5. GRUB 부트로더 설치 및 설정

```
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB
grub-mkconfig -o /boot/grub/grub.cfg
```

### 6. NetworkManager 활성화


```
sh코드 복사
systemctl enable NetworkManager
```

### 7. `fstab` 파일 생성

```
genfstab -U /mnt >> /mnt/etc/fstab
```

### 8. `chroot` 환경 종료 및 재부팅

```
exit
umount -R /mnt
reboot
```

---

# GRUB 에러 발생 트러블슈팅

### 1. 라이브 USB로 부팅

 Arch Linux 설치 iso로 부팅해서

### 2. 디렉토리 생성

나중에 마운트 할 디렉토리를 생성합니다.

```
mkdir -p /mnt/boot/efi
mkdir -p /mnt/boot
mkdir -p /mnt/home
```

### 3. 파티션 마운트

각 파티션을 순서대로 마운트하기

```
mount /dev/sda4 /mnt
mount /dev/sda2 /mnt/boot
mount /dev/sda1 /mnt/boot/efi
mount /dev/sda5 /mnt/home
swapon /dev/sda3
```

### 4. chroot 진입

chroot 환경으로 진입 → chroot는 현재 디스크에서 마운트된 디스크로 

```
arch-chroot /mnt
```

### 5. GRUB 부트로더 설치

1. **GRUB 부트로더 설치**:
    
    ```
    grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=GRUB
    ```
    
2. **GRUB 설정 파일 생성**:
    
    ```
    grub-mkconfig -o /boot/grub/grub.cfg
    ```
    

### 6. chroot 환경 종료

```
exit
```

### 7. 파일 시스템 언마운트

```
umount -R /mnt
```

### 8. 시스템 재부팅
```
reboot
```


