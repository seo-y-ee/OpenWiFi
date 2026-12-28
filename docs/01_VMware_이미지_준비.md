# 1. VMware Ubuntu에서 공유폴더 및 이미지 준비

**명령 실행 위치: VMware Ubuntu 터미널**

## 준비물
- Windows에 다운로드된 `openwifi-1.5.0-shahecheng.img.xz`
- VMware에서 공유폴더 기능 활성화 (예: Windows의 `openWiFi` 폴더)
- 공유폴더 안 `01_Firmware` 디렉터리에 이미지 저장

## 1-1. 공유폴더 연결 확인
VMware의 **VM Settings → Options → Shared Folders**에서 폴더를 추가하고 활성화합니다. Ubuntu에서 다음을 실행합니다.

```bash
ls /mnt/hgfs/
```

`openWiFi`가 나타나지 않으면 VMware Tools/open-vm-tools 상태와 공유폴더 설정을 확인한 후 다음 명령을 사용합니다.

```bash
sudo mkdir -p /mnt/hgfs
sudo vmhgfs-fuse .host:/ /mnt/hgfs -o allow_other
ls /mnt/hgfs/
```

**이미 정상 마운트되어 있다면 중복 마운트하지 않습니다.**

## 1-2. 이미지 확인

```bash
cd /mnt/hgfs/openWiFi/01_Firmware
ls -lh
```

다음 파일이 보여야 합니다.

```text
openwifi-1.5.0-shahecheng.img.xz
```

## 1-3. 압축 무결성 검사

```bash
xz -t openwifi-1.5.0-shahecheng.img.xz
echo $?
```

`echo $?`가 **0**이면 해당 검사 성공입니다. (`xz -t`는 원본 파일을 변경하지 않습니다.)

**확인 기록:** `ls /mnt/hgfs/`, `ls -lh`, `echo $?` 결과를 캡처합니다.

**다음:** [2. SD카드 인식·플래싱](02_SD카드_플래싱.md)
