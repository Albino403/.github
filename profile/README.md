<div align="center">

# Albino

**영어로 된 게임·영상 화면을, 보던 그대로 한국어로**

화면 속 영어를 실시간으로 인식해 원래 글자가 있던 자리에 한국어 번역을 겹쳐 보여주는 Windows 화면 번역 서비스

<br>

<img alt="Flutter" src="https://img.shields.io/badge/Flutter-Windows-02569B?logo=flutter&logoColor=white">
<img alt="Python" src="https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white">
<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
<img alt="PaddleOCR" src="https://img.shields.io/badge/OCR-PaddleOCR-0062B0">

</div>

<br>

## 무엇을 만드나요

해외 게임을 하거나 자막 없는 영상을 볼 때, 메뉴·간판·NPC 대화·자막 속 영어를 하나하나 번역기에 옮겨 적는 건 번거롭습니다.

**Albino**를 켜 두면 화면의 영어를 읽어 한국어로 번역하고, **원래 글자 위에 투명 오버레이로 덮어** 보여줍니다.
게임이나 영상을 멈추지 않고 그대로 읽을 수 있습니다.

- 🎮 **게임·영상 그대로:** 게임 프로세스를 건드리지 않고 화면 캡처만 사용합니다
- 📍 **원래 위치에 표시:** 문장마다 좌표를 찾아 그 자리에 번역문을 겹쳐 보여줍니다
- ⚡ **실시간:** 캡처부터 번역 표시까지 3초 이내를 목표로 합니다
- 🔒 **화면은 저장하지 않음:** 캡처 이미지는 처리 후 바로 버립니다

## 어떻게 동작하나요

```mermaid
flowchart LR
    A["🖥️ 화면 캡처<br/>(Windows 앱)"] --> B["🔍 문자·위치 인식<br/>(OCR)"]
    B --> C["🌐 한국어 번역"]
    C --> D["🪟 원래 위치에<br/>오버레이 표시"]
```

## 저장소

| 저장소 | 역할 | 기술 |
| --- | --- | --- |
| [**Albino-client**](https://github.com/Albino403/Albino-client) | Windows 데스크톱 앱: 화면 캡처, 투명 오버레이, 설정 | Flutter, Dart, C++ (Windows 네이티브) |
| [**Albino-server**](https://github.com/Albino403/Albino-server) | 백엔드: 문자·좌표 인식(OCR), 번역, 번역 캐시 | Python, FastAPI, PaddleOCR |

## 진행 상황

- [x] 서버 기본 API와 Mock 모드 (앱 팀 선행 연동용)
- [x] OCR 기술 검증: CPU에서 1280×720 화면 한 장 약 0.6초
- [x] Flutter Windows 프로젝트와 네이티브 채널 기반
- [ ] 번역 서비스 선정 (DeepL vs OpenAI)
- [ ] 화면 캡처·오버레이 구현
- [ ] 앱 ↔ 서버 연동과 지연 시간 측정
- [ ] 실시간 음성 자막 (다음 단계)

## 팀

아이디어 페스티벌 출품 프로젝트

<a href="https://github.com/kimseongchan0914"><img src="https://github.com/kimseongchan0914.png" width="64" height="64" alt="kimseongchan0914"></a>
<a href="https://github.com/leesengjun"><img src="https://github.com/leesengjun.png" width="64" height="64" alt="leesengjun"></a>
<a href="https://github.com/minwoo-3"><img src="https://github.com/minwoo-3.png" width="64" height="64" alt="minwoo-3"></a>
<a href="https://github.com/minwoo0708"><img src="https://github.com/minwoo0708.png" width="64" height="64" alt="minwoo0708"></a>
