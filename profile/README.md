# SKT FLY AI Challenger 8기 · Team 도란도란

안녕하세요.  
저희는 **SKT FLY AI Challenger 8기**에 참여 중인  
**AI 기반 프로젝트 팀 _도란도란_** 입니다.

---

## 🧠 Project Overview

**T.mate**는 청각장애인을 위한 AI 음성 통화 Android 앱입니다. 상대방의 말을 실시간 자막으로 보여 주고, 입력한 텍스트를 음성으로 바꿔 상대방에게 들려줍니다.

- 실시간 음성 인식(STT) 자막과 침묵, 이해 실패 감지
- 텍스트 입력과 AI 추천 답변을 음성(TTS)으로 전달
- 녹음해 등록한 내 목소리로 말하는 음성 클론
- 발음이 부정확한 발화를 자연스러운 문장으로 바꾸는 AI 보정

### 청각장애인에게 전화 앱이 필요한 이유

문자나 메신저가 있어도 전화로만 처리되는 일이 많습니다. 그때마다 가족이나 지인에게 대신 부탁해야 하고, 통화 내용도 함께 알려지게 됩니다.

- **본인이 직접 해야 하는 통화**: 카드 분실 신고, 금융 거래, 병원, 관공서 등
- **소리만으로는 부족한 통화**: 보청기나 인공와우를 써도 전화로는 알아듣기 어려울 수 있고, 입 모양이나 표정도 볼 수 없음
- **기다려 주지 않는 통화**: 글로 답하면 입력하는 동안 침묵이 길어져 상대방이 끊기도 함

T.mate는 듣는 부분은 자막으로, 말하는 부분은 음성으로 도와 **다른 사람을 거치지 않고 직접 통화**할 수 있게 합니다. T.mate를 설치한 사람끼리만 통화할 수 있고, 일반 전화와 긴급 전화(112, 119)는 걸 수 없습니다.

본 프로젝트는  
AI 기술을 활용하여 **실제 문제를 해결하는 서비스 구현**을 목표로 합니다.

- 사용자 중심 문제 정의
- 데이터 기반 접근
- 실서비스를 고려한 아키텍처 설계

를 핵심 가치로 삼고 있습니다.

---

## 🎬 Demo

기능 시연 영상 (2분 55초, 카드 분실 신고 전화 상황)

[<img src="./assets/demo-thumbnail.png" width="480" alt="T.mate 기능 시연 영상 보기">](https://www.youtube.com/watch?v=IDYq5XzOaw8)

| 자막과 AI 추천 답변 | 텍스트 통화와 침묵 안내 | AI 보정 |
|:---:|:---:|:---:|
| <img src="./assets/recommended-reply.gif" width="240" alt="상대방의 말이 자막으로 표시되고, 새로 받은 추천 답변 두 개 중 하나를 누르는 화면"> | <img src="./assets/text-call.gif" width="240" alt="잠시만요가 먼저 전달된 뒤, 입력한 문장을 보내는 화면"> | <img src="./assets/ai-correction.gif" width="240" alt="상대방이 되묻자 AI 보정 모드로 바뀌고, 스차벅스로 인식된 말을 스타벅스로 보정해 보내는 화면"> |
| 자막 확인 후 추천 답변을 눌러 음성으로 전달 | 입력한 글을 음성으로 전달. 침묵이 3초 이상이면 "잠시만요" 먼저 전달 | 보정된 문장을 확인 후 음성으로 전달. 상대방이 두 번 되물으면 자동 전환(설정에서 켠 경우) |

| 다이얼 | 전화 수신 | 텍스트 통화 | 음성 클론 녹음 |
| :---: | :---: | :---: | :---: |
| <img src="./assets/screen-dialer.png" width="180" alt="숫자 키패드와 통화 버튼이 있는 다이얼 화면"> | <img src="./assets/screen-incoming.png" width="180" alt="전화가 와서 거절과 응답 버튼이 표시된 화면"> | <img src="./assets/screen-text-call.png" width="180" alt="상대방의 말과 내가 보낸 말이 말풍선으로 표시된 텍스트 통화 화면"> | <img src="./assets/screen-voice-recording.png" width="180" alt="안내 문장을 읽고 녹음하는 음성 클론 화면"> |
| 번호 입력 후 발신 | **응답**을 눌러 연결 | 대화 내용을 말풍선으로 표시 | 안내 문장 3개 녹음 |

나머지 화면은 [frontend README](https://github.com/skt-dorandoran/frontend#화면) 참고.

---

## 🏗 Architecture

```mermaid
flowchart LR
    App["T.mate Android<br/>앱 (frontend)"]
    Peer["통화 상대방의 앱"]
    Backend["서버 (backend)<br/>API, 인증<br/>시그널링, TURN"]
    Caption["휴대폰 안의 자막<br/>(TinyASR)"]
    Whisper["휴대폰 안의<br/>AI 보정 받아쓰기<br/>(Whisper)"]
    Voice["휴대폰 안의<br/>음성 클론<br/>(OpenVoice V2,<br/>MeloTTS)"]
    LLM["OpenAI 호환 API<br/>(운영: NVIDIA)<br/>추천 답변<br/>발화 보정"]

    App <-->|WebRTC 통화| Peer
    App <-->|HTTPS, WebSocket| Backend
    App <-->|통화 음성, 자막| Caption
    App <-->|AI 보정용 음성, 글| Whisper
    App <-->|입력한 글, 내 목소리| Voice
    Backend --> LLM
```

- 자막: 내 말과 상대방의 말을 휴대폰 안의 TinyASR이 글로 변환
- 음성 클론: 휴대폰 안에서 목소리를 등록하고, 입력한 글을 그 목소리로 합성
- AI 보정: 녹음한 말을 휴대폰 안의 Whisper가 글로 변환 → 앱이 그 글을 백엔드로 보내 문장 보정
- 추천 답변과 발화 보정: 백엔드가 대화 글을 OpenAI 호환 API로 보내 처리 (운영은 NVIDIA API)
- `ai` 저장소: AI 보정에 쓸 음성 인식 모델을 학습하고 평가

---

## 📦 Repositories

| Repository | Description |
|-----------|-------------|
| [`frontend`](https://github.com/skt-dorandoran/frontend) | T.mate Android 앱 (통화, 기기 안 자막과 음성 클론, AI 보정) |
| [`backend`](https://github.com/skt-dorandoran/backend)  | 추천 답변, 발화 보정, 인증 API와 시그널링, TURN 서버 |
| [`ai`](https://github.com/skt-dorandoran/ai)       | 청각장애로 불분명해진 발음을 알아듣기 위한 음성 인식 모델(whisper-small) 학습 코드와 결과 |
| [`paper`](https://github.com/skt-dorandoran/paper) | T.mate 논문 초안 (웹, PDF, MD) |

---

## 📄 논문 (초안)

**청각장애인의 전화 통화를 돕는 AI 통화 앱 T.mate: 불분명한 발화의 기기 내 음성 인식과 통화 지원**

T.mate의 설계와 구현, 난청 화자가 대부분인 공개 음성으로 Whisper-small을 파인튜닝한 과정과 결과를 정리한 글입니다.

[웹](https://skt-dorandoran.github.io/paper/) · [PDF](https://skt-dorandoran.github.io/paper/tmate-paper-draft.pdf) · [MD](https://github.com/skt-dorandoran/paper/blob/main/README.md)

---

## 🛠 Tech Stack

**Frontend**
- Kotlin, Jetpack Compose
- WebRTC, JNI / C++
- TinyASR (자막), Whisper (AI 보정 받아쓰기), OpenVoice V2 + MeloTTS (음성 클론)
- sherpa-onnx, ONNX Runtime

**Backend**
- Python, FastAPI
- OpenAI 호환 API (운영은 NVIDIA)
- Node.js (시그널링), coturn (TURN)

**AI**
- Python, PyTorch, Transformers
- Whisper (whisper-small)

**Infra**
- Docker, Nginx Proxy Manager
- GitHub Actions

---

## 👥 Team

- 한재용([rigizer](https://github.com/rigizer)): Android 앱 총괄(WebRTC 통화, STT/TTS 연동, 음성 클론, AI 보정), 통화 시그널링 서버, 음성 인식 모델 학습 담당, 팀장
- 서채영([szzairong](https://github.com/szzairong)): 앱 UI/UX 디자인(온보딩, 설정, 음성 클론, 수신 및 통화 화면) 담당
- 윤수용([Richardyun01](https://github.com/Richardyun01)): 백엔드 구축 및 배포 자동화, STT, 음성 클론/TTS API, 초기 음성 인식 서버, 텍스트 통화 및 AI 보정 UI 담당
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
