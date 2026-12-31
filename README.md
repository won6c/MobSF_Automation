# MobSF Automation

기존 모바일 앱 분석 도구인 [MobSF](https://github.com/MobSF/Mobile-Security-Framework-MobSF)에 전처리와 실행 자동화 기능을 더한 스크립트입니다.
암호화된 DEX가 들어 있는 APK를 복호화해 다시 묶고, MobSF의 정적·동적 분석과 보고서 저장까지 이어서 실행합니다.

Goorm 교육 과정에서 진행한 팀 프로젝트 중 하나입니다. (2024.10 – 2024.11)

## 추가한 기능

- APK에서 DEX를 꺼내 시그니처를 확인하고, 암호화된 파일은 AES로 복호화
- 복호화한 DEX로 APK를 다시 묶고 서명
- MobSF와 Android 에뮬레이터 실행
- MobSF REST API로 정적·동적 분석을 실행하고 JSON·PDF 보고서 저장
- Frida 스크립트로 루팅·에뮬레이터·ADB·VPN·프록시 탐지 우회

## 구성

| 파일 | 역할 |
|---|---|
| `working/mobsf.py` | 전체 흐름 실행 |
| `working/repackagingApk.py` | DEX 복호화, 리패키징, 서명 |
| `working/startMobSF.py` | MobSF 실행과 종료 |
| `working/emulator.py` | 에뮬레이터 실행과 종료 |
| `working/mobSFRestAPI.py` | MobSF REST API 호출 |
| `working/frida.js` | 탐지 우회 스크립트 |

## 실행

macOS에서 MobSF, Android SDK, `apktool`, `keytool`이 필요합니다. 에뮬레이터 이름과 복호화 키는 `mobsf.py`에 있습니다.

```sh
cd working
pip install -r requirements.txt
python mobsf.py
```

## 알려진 한계

- **실패 확인이 없습니다.** MobSF 서버의 응답을 검사하지 않아, 업로드나 스캔이 실패해도 다음 단계로 진행하고 완료 메시지를 출력합니다. 상태 코드와 해시를 확인하고 실패하면 멈춰야 합니다.
- **PDF 보고서의 대상이 다를 수 있습니다.** 동적 분석을 위해 원본 APK를 다시 올리면서 스캔 해시가 바뀌고, PDF는 그 뒤에 받습니다. 복호화한 APK와 원본의 해시를 따로 보관해야 합니다.
- **준비 상태를 기다리지 않습니다.** MobSF 서버와 에뮬레이터가 다 켜졌는지 확인하지 않습니다. 준비 여부를 확인한 뒤 분석을 시작해야 합니다.
