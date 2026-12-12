# Android Studio on Android (Termux + proot Fedora + Termux:X11)
 
안드로이드 태블릿(aarch64)의 Termux 안에서 **Fedora(proot-distro)** 를 띄우고, 그 위에 **Android Studio(Linux 버전)** 를 GUI로 실행하는 방법을 정리한 문서입니다.
 
> 핵심 아이디어: Android Studio 자체는 Java 프로그램이라 대부분 그대로 돌아가지만, **x86_64용으로 배포된 네이티브 부분**(JBR, adb, pty4j, JNA)을 **aarch64용으로 교체**해야 합니다.


## 1. 환경
 
| 항목 | 값 |
|---|---|
| 기기 | Android 태블릿 (arm64-v8a) |
| 터미널 | Termux (GitHub release 버전) |
| 디스플레이 | Termux:X11 (APK + Termux용 deb) |
| 리눅스 | Fedora (proot-distro), `aarch64` |
| IDE | Android Studio `2026.2.2.8` (rabbit2) Linux tar.gz |
| JBR | `jbr-25.0.4.1-linux-aarch64-b635.79` |
| Gradle | 9.6.0 (프로젝트 wrapper) |



## 2. Termux, Termux-x11 다운받기

- **Termux**: https://github.com/termux/termux-app/releases
  - 기기에 맞는 APK 선택 (예: `termux-app_..._android-7-github-debug_arm64-v8a.apk`)
- **Termux:X11**: https://github.com/termux/termux-x11/releases
  - `termux-x11-universal-debug.apk` → 안드로이드 앱 (**화면**을 그려 주는 쪽)
  - `termux-x11-nightly-1.03.01-0-all.deb` → Termux 안에 설치할 **X 서버** 패키지
 
> **X 서버란?** 리눅스의 GUI 프로그램은 "X 서버"에게 창을 그려 달라고 요청하는 구조입니다. Termux:X11이 이 X 서버 역할을 하고, APK는 그 결과를 안드로이드 화면에 보여 줍니다. 그래서 **APK와 deb 두 개의 버전을 맞춰서** 설치해야 합니다.


## 3. Termux 설정
 
Termux에서 실행합니다.
 
```bash
# 3-1. 패키지 최신화
pkg update -y && pkg upgrade -y
 
# 3-2. 저장소 접근 권한 허용 (팝업에서 허용)
termux-setup-storage
 
# 3-3. x11 전용 저장소 추가
pkg install x11-repo
pkg update
 
# 3-4. 다운로드 받은 deb로 X 서버 설치 (APK와 버전 맞추기)
cd ~/storage/downloads
pkg install ./termux-x11-nightly-1.03.01-0-all.deb
 
# 3-5. proot-distro 설치
pkg install proot-distro
```
 
---
 
## 4. Fedora 설치 및 사용자 생성
 
```bash
# Fedora 설치 및 root로 로그인
proot-distro install fedora
proot-distro login fedora
 
# 아키텍처 확인 (aarch64 가 나오면 정상)
uname -m
 
# 업그레이드
dnf upgrade
```
 
일반 사용자 계정을 만듭니다 (Android Studio를 root로 돌리지 않기 위해).
 
```bash
useradd -m -G wheel <username>            # 계정 + 홈 폴더 생성 (출력 없이 끝나면 정상)
passwd <username>                         # 비밀번호 입력 (두 번)
echo "%wheel ALL=(ALL) NOPASSWD: ALL" > /etc/sudoers.d/wheel   # wheel 그룹 sudo 허용
```
 
이후 작업은 일반 사용자로 로그인해서 진행합니다.
 
```bash
exit
proot-distro login fedora --user <username>
```


 

 
## 5. Android Studio 설치
 
> ## 🐧 여기서부터는 전부 **Fedora 안**에서 작업합니다!
> **5~11단계는 Termux 셸이 아니라 proot-distro로 로그인한 Fedora 셸**에서 실행하세요.
> Termux 화면에서 그대로 치면 `dnf` 를 찾을 수 없다는 에러가 나거나, 파일이 Fedora가 아닌 Termux 홈에 깔립니다.
> 프롬프트가 `[<username>@localhost ~]$` 형태면 Fedora 안입니다.
>
> ```bash
> # Termux에서 먼저 Fedora에 (일반 사용자로) 로그인
> proot-distro login fedora --user <username>
> ```
 
> 이 단계에서 받는 것은 **Linux x86_64** 버전입니다. 이후 6~9단계에서 아키텍처 의존 부분을 교체합니다.
 
다운로드 목록: https://developer.android.com/studio/archive
 
```bash
# [Fedora] 필요한 도구
sudo dnf install wget tar gzip
 
# 다운로드
mkdir -p ~/opt && cd ~/opt
wget https://edgedl.me.gvt1.com/android/studio/ide-zips/2026.2.2.8/android-studio-rabbit2-linux.tar.gz
 
# 체크섬 확인 (공식 페이지의 값과 같은지 비교)
sha256sum android-studio-rabbit2-linux.tar.gz
# b47fdcc0703019618a7afd5ad1822cafc5de66bed984640be2977a0fdb538304
 
# 압축 해제 → android-studio/ 폴더 생성
tar xf android-studio-rabbit2-linux.tar.gz
 
# 확인
ls android-studio
# Install-Linux-tar.txt  LICENSE.txt  NOTICE.txt  bin  build.txt  jbr  lib  license  modules  plugins  product-info.json
```
 
---
 
## 6. JBR를 aarch64로 교체
 
> 🐧 **이 단계도 Fedora 안에서** 진행합니다. (`~/opt` 는 Fedora 사용자 홈 아래의 `/home/<username>/opt` 입니다.)
 
Android Studio에 포함된 JBR(JetBrains Runtime)은 x86_64용이라 그대로는 실행되지 않습니다.
 
```bash
# [Fedora] 현재 JBR 아키텍처 확인 (OS_ARCH="x86_64" 가 나옴)
cat android-studio/jbr/release
 
# aarch64용 JBR 다운로드
cd ~/opt
wget https://cache-redirector.jetbrains.com/intellij-jbr/jbr-25.0.4.1-linux-aarch64-b635.79.tar.gz
 
# 임시 폴더에 풀어서 구조 확인
mkdir jbr-aarch64
tar xf jbr-25.0.4.1-linux-aarch64-b635.79.tar.gz -C jbr-aarch64
ls jbr-aarch64
cat jbr-aarch64/*/release
 
# 교체
mv android-studio/jbr android-studio/jbr-x86_64-backup
mv jbr-aarch64/jbr-25.0.4.1-linux-aarch64-b635.79 android-studio/jbr
 
# 확인 (OS_ARCH="aarch64")
~/opt/android-studio/jbr/bin/java -version
grep OS_ARCH ~/opt/android-studio/jbr/release
 
# 정상 동작 확인 후 백업 삭제
rm -rf android-studio/jbr-x86_64-backup
```
 
> JBR 버전은 설치한 Android Studio 안의 `jbr/release` 의 버전과 맞추세요. 위 값은 예시입니다.
 
---
