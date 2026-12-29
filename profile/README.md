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

2026년 2월 발표에서는 해결하려는 문제를 다음과 같이 정의했습니다.

- 금융 거래, 병원, 관공서처럼 본인이 직접 통화해야 하는 일이 있습니다.
- 보청기나 인공와우를 사용해도 전화로는 상대방의 말을 알아듣기 어려울 수 있습니다.
- 글로 통화하면 입력하는 동안 침묵이 길어져 상대방이 전화를 끊기도 합니다.

본 프로젝트는  
AI 기술을 활용하여 **실제 문제를 해결하는 서비스 구현**을 목표로 합니다.

- 사용자 중심 문제 정의
- 데이터 기반 접근
- 실서비스를 고려한 아키텍처 설계

를 핵심 가치로 삼고 있습니다.

---

## 🎬 Demo

카드 분실 신고 전화를 예로 든 기능 시연 영상입니다. (2분 55초)

[<img src="./assets/demo-thumbnail.png" width="480" alt="T.mate 기능 시연 영상 보기">](https://www.youtube.com/watch?v=IDYq5XzOaw8)

| 자막과 AI 추천 답변 | 텍스트 통화와 침묵 안내 | AI 보정 |
|:---:|:---:|:---:|
| <img src="./assets/recommended-reply.gif" width="240" alt="상대방의 말이 자막으로 표시되고, 새로 받은 추천 답변 두 개 중 하나를 누르는 화면"> | <img src="./assets/text-call.gif" width="240" alt="잠시만요가 먼저 전달된 뒤, 입력한 문장을 보내는 화면"> | <img src="./assets/ai-correction.gif" width="240" alt="상대방이 되묻자 AI 보정 모드로 바뀌고, 스차벅스로 인식된 말을 스타벅스로 보정해 보내는 화면"> |
| 상대방의 말을 자막으로 확인하고, 대화에 맞는 답변을 받아 한 번 눌러 음성으로 전달 | 입력한 글을 음성으로 전달하고, 침묵이 3초 이상 이어지면 "잠시만요"를 먼저 전달 | 보정한 문장을 확인한 뒤 음성으로 전달. 설정을 켜면 상대방이 두 번 되물을 때 자동 전환 |

| 다이얼 | 전화 수신 | 텍스트 통화 | 음성 클론 녹음 |
| :---: | :---: | :---: | :---: |
| <img src="./assets/screen-dialer.png" width="180" alt="숫자 키패드와 통화 버튼이 있는 다이얼 화면"> | <img src="./assets/screen-incoming.png" width="180" alt="전화가 와서 거절과 응답 버튼이 표시된 화면"> | <img src="./assets/screen-text-call.png" width="180" alt="상대방의 말과 내가 보낸 말이 말풍선으로 표시된 텍스트 통화 화면"> | <img src="./assets/screen-voice-recording.png" width="180" alt="안내 문장을 읽고 녹음하는 음성 클론 화면"> |
| 번호를 눌러 전화를 겁니다. | **응답**을 누르면 연결됩니다. | 주고받은 말이 말풍선으로 쌓입니다. | 안내 문장 세 개를 읽습니다. |

화면별 설명은 [frontend README](https://github.com/skt-dorandoran/frontend#화면)에 있습니다.

영상과 화면은 2026년 2월 버전이며, 움직이는 화면은 시연에 쓴 화면 녹화를 자르고 이어 붙인 것입니다. 이후 바뀐 점은 다음과 같습니다.

- 자막과 AI 기능을 사용하려면 접속 코드를 등록해야 합니다.
- 전화가 오면 **응답**을 눌러야 연결됩니다.
- 추천 답변과 발화 보정에 쓰는 모델을 GPT-4o에서 GPT-6 Luna로 바꿨습니다.
- 당시 운영하던 서버는 종료했습니다. 앱을 사용하려면 서버를 직접 실행해야 합니다.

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
- Demo: [T.mate 기능 시연 영상](https://www.youtube.com/watch?v=IDYq5XzOaw8)

---

> **SKT FLY AI Challenger 8기 · Team 도란도란**  
> Learn · Build · Deploy
