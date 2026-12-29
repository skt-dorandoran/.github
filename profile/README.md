# SKT FLY AI Challenger 8기 · Team 도란도란

안녕하세요.  
저희는 **SKT FLY AI Challenger 8기**에 참여 중인  
**AI 기반 프로젝트 팀 _도란도란_** 입니다.

---

## 🧠 Project Overview

**T.mate**는 청각장애인을 위한 AI 음성 통화 Android 앱입니다. 상대방의 말을 실시간 자막으로 보여 주고, 입력한 텍스트를 음성으로 바꿔 상대방에게 들려줍니다.

- 실시간 음성 인식(STT) 자막과 침묵, 이해 실패 감지
- 텍스트 입력과 AI 추천 답변을 음성(TTS)으로 전달
- 내 목소리를 학습한 음성 클론으로 말하기
- 발음이 부정확한 발화를 자연스러운 문장으로 바꾸는 AI 보정

본 프로젝트는  
AI 기술을 활용하여 **실제 문제를 해결하는 서비스 구현**을 목표로 합니다.

- 사용자 중심 문제 정의
- 데이터 기반 접근
- 실서비스를 고려한 아키텍처 설계

를 핵심 가치로 삼고 있습니다.

---

## 🏗 Architecture

```mermaid
flowchart LR
    App["T.mate Android<br/>앱 (frontend)"]
    Peer["통화 상대방의 앱"]
    Backend["API 서버<br/>(backend)"]
    AI["WhisperX STT<br/>서버 (ai)"]
    Deepgram["Deepgram<br/>실시간 STT"]
    ElevenLabs["ElevenLabs<br/>음성 클론, TTS"]
    OpenAI["OpenAI<br/>추천 답변<br/>발화 보정"]

    App <-->|WebRTC 통화| Peer
    App <-->|HTTPS, WebSocket| Backend
    App -->|AI 보정용 WAV 파일| AI
    Backend --> Deepgram
    Backend --> ElevenLabs
    Backend --> OpenAI
```

- 앱은 백엔드와 AI 서버를 각각 직접 호출합니다. 백엔드와 AI 서버 사이의 호출은 없습니다.
- AI 보정 시 앱이 녹음한 음성을 AI 서버에서 텍스트로 바꾼 뒤, 그 텍스트를 백엔드에 보내 문장을 보정합니다.

---

## 📦 Repositories

| Repository | Description |
|-----------|-------------|
| [`frontend`](https://github.com/skt-dorandoran/frontend) | T.mate Android 앱 (통화, 자막, 음성 클론, AI 보정 화면) |
| [`backend`](https://github.com/skt-dorandoran/backend)  | 실시간 STT, 음성 클론/TTS, 추천 답변, 발화 보정 API 서버 |
| [`ai`](https://github.com/skt-dorandoran/ai)       | WhisperX 기반 음성 파일 STT 서버 |

---

## 🛠 Tech Stack

**Frontend**
- Kotlin, Jetpack Compose
- WebRTC (커스텀 빌드), JNI / C++
- sherpa-onnx

**Backend**
- Python, FastAPI
- Deepgram, ElevenLabs, OpenAI

**AI**
- Python, FastAPI
- WhisperX, PyTorch

**Infra**
- Docker, Nginx Proxy Manager
- GitHub Actions
- AWS Lightsail

---

## 👥 Team

- 한재용([rigizer](https://github.com/rigizer)): Android 앱 총괄(WebRTC 통화, STT/TTS 연동, 음성 클론, AI 보정), 통화 시그널링 서버 담당, 팀장
- 서채영([szzairong](https://github.com/szzairong)): 앱 UI/UX 디자인(온보딩, 설정, 음성 클론, 수신 및 통화 화면) 담당
- 윤수용([Richardyun01](https://github.com/Richardyun01)): 백엔드 구축 및 배포 자동화, STT, 음성 클론/TTS API, WhisperX 서버, 텍스트 통화 및 AI 보정 UI 담당
- 윤혜린([YOOhyerin](https://github.com/YOOhyerin)): 백엔드 AI API(추천 답변, 발화 교정, 침묵 및 이해 실패 감지) 담당
- 윤아영([azeroo0](https://github.com/azeroo0)): 앱 UI(다이얼 키패드, 원클릭 답변 화면, 전화번호 표시 형식) 담당

---

## 📌 Rules

- `main` 브랜치는 항상 배포 가능 상태 유지
- 모든 변경은 PR 기반으로 진행
- 커밋 메시지는 명확하게 작성

---

## 🔗 Links

- Notion: (추가 예정)
- Figma: (추가 예정)
- Demo: (추가 예정)

---

> **SKT FLY AI Challenger 8기 · Team 도란도란**  
> Learn · Build · Deploy
