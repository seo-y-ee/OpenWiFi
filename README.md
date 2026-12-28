# ANTSDR E310 OpenWiFi 설치 및 단말기 연결 가이드

> **대상:** ANTSDR **E310 (기존 모델, E310v2 아님)** / VMware Ubuntu / SD카드 32GB  
> **목표:** 처음 사용하는 연구원도 SD카드 이미지 설치 → E310 부팅 → OpenWiFi AP 실행 → STA 접속 및 통신 확인까지 재현할 수 있도록 정리합니다.

## 시작하기 전

- 이 문서는 **실험 절차 매뉴얼**입니다. 실제 결과 캡처가 없는 부분은 성공을 보장하거나 완료한 것으로 표기하지 않습니다.
- OpenWiFi 이미지: `openwifi-1.5.0-shahecheng.img.xz` (우리 실험에서 사용한 버전). 이미지를 GitHub에 재업로드하지 않고 [OpenWiFi 공식 프로젝트](https://github.com/open-sdr/openwifi#download-img-and-quick-start)의 다운로드 링크를 사용하세요.
- 호스트: Windows + VMware Ubuntu, 공유폴더 `/mnt/hgfs/openWiFi` (하위 `01_Firmware`, `00_SD_Backup`).
- **주의: SD카드 플래싱 명령 `dd`는 선택한 디스크의 기존 내용을 삭제합니다. 반드시 `lsblk`로 실제 장치를 확인하세요. 예시 `/dev/sdb`를 무조건 복사하지 마세요.**
- E310의 무선 송신은 관련 주파수 규정을 준수하거나 적절한 차폐/유선 RF 환경에서 수행하세요.

## 설치 순서 (처음 읽는 사람은 여기부터)

| 순서 | 문서 | 완료 확인 |
|---|---|---|
| 1 | [VMware 및 이미지 준비](docs/01_VMware_이미지_준비.md) | 공유폴더에서 이미지 확인, `xz -t` 성공 |
| 2 | [SD카드 인식·백업·플래싱](docs/02_SD카드_플래싱.md) | 정확한 디스크에 이미지 기록, 파티션 확인 |
| 3 | [E310 BOOT 파일 설정](docs/03_E310_BOOT_설정.md) | `antsdr` 부팅 파일 복사, 안전하게 마운트 해제 |
| 4 | [E310 부팅 및 AP 실행](docs/04_E310_AP_실행.md) | `sdr0: AP-ENABLED` 및 `sdr0` 확인 |
| 5 | [STA 연결 및 통신 확인](docs/05_STA_연결_검증.md) | SSID 접속, IP 확인, 웹페이지/Ping 확인 |

설치 중 문제가 생기면 **[오류 및 해결 기록](docs/오류_해결_기록.md)** 을 참고하세요. 오류 문서는 정상 설치 흐름과 분리했습니다.

## 구성 개요

```text
Windows PC
  └─ VMware Ubuntu (이미지 검사·SD카드 플래싱)
        └─ USB 카드리더기 + SD카드
               ↓ SD카드를 E310으로 이동
ANTSDR E310 (SD 부팅, OpenWiFi AP)
               )))  Wi-Fi
휴대폰 또는 노트북 (STA)
```

- **PC 터미널 명령**과 **E310 Linux 터미널 명령**을 문서에서 명시적으로 구분합니다.
- 기본 OpenWiFi 예시는 SSID `openwifi`, STA 주소 `192.168.13.x`, AP 웹페이지 `http://192.168.13.1`입니다. 실제 설정이 다르면 그 값을 따르세요.
- AP에 접속되었다고 해서 인터넷 연결까지 자동 제공되는 것은 아닙니다.

## 실행 기록/캡처

실제로 실행한 화면을 검증한 다음 `images/` 등에 추가하고 각 단계 문서에서 링크하세요. **터미널 사용자 정보, MAC 주소, 비밀번호, 인증키, 내부 IP 중 공개를 원치 않는 정보는 가린 뒤 업로드**하세요.

## 참고 문서

- [OpenWiFi 원본 저장소 및 Quick start](https://github.com/open-sdr/openwifi#download-img-and-quick-start)
- [ANTSDR E310 OpenWiFi 공식 사용 안내](https://antsdr-docs.microphase.cn/en/latest/device_and_usage_manual/ANTSDR_E_Series_Module/ANTSDR_E310_Reference_Manual/AntsdrE310_openwifi.html)

이 저장소는 공식 OpenWiFi 소스 저장소가 아닌, **E310 실험환경 구축을 위한 한국어 절차 기록**입니다.
