
> 원본 이슈: [Nuri-Capstone/backend#49](https://github.com/Nuri-Capstone/backend/issues/49) (2024-12-18, 미완료로 방치) <br>
> 재작성 이슈: [vvzvvv/Nuri_backend#3](https://github.com/vvzvvv/Nuri_backend/issues/3)



## ~~한 줄~~ 세 줄 요약

- WebSocket 핸들러 하나(`SocketVoiceHandler`)가 "음성 처리"와 "GPT 피드백 처리"라는 서로 다른 책임을 함께 갖고 있었고
- 그 여파로 프론트엔드가 이미 REST 방식으로 전환했음에도 백엔드는 대응하는 엔드포인트가 없어 실제로 동작하지 않는 상태였음
- 피드백 처리를 별도 REST 컨트롤러로 분리함

---

## 1. 상황

이 프로젝트는 사용자가 음성으로 한국어 대화를 하면, 서버가 음성을 텍스트로 바꾸고(STT) GPT로 대화 응답을 만든 뒤 다시 음성으로 읽어주는(TTS) 실시간 음성 파이프라인이 핵심 기능입니다. 이 전체 흐름을 `SocketVoiceHandler`라는 WebSocket 핸들러 클래스 하나가 담당하고 있었습니다.

그런데 이 클래스 안에는 음성 파이프라인과 무관한 기능이 하나 더 들어 있었습니다 — 사용자가 자신이 보낸 문장에 대해 "문법 피드백 / 어휘 피드백 / 격식체 피드백"을 요청하는 기능(`handleTextMessage`)입니다. 원본 레포의 이슈 #49(2024-12-18)는 바로 이 문제, 즉 "피드백 처리 로직을 분리해야 한다"를 제안했지만 실제로 완료되지는 않고 오래 방치되어 있었습니다.

### Before: 하나의 클래스가 4가지 이유로 바뀔 수 있는 상태


<img alt="스크린샷 2026-09-23 오후 4 04 04" src="https://github.com/user-attachments/assets/940317f1-3bd6-48c7-88d1-4892b7aecf13" />


프론트는 이미 `GET /chatFeedback/{option}/{msgId}`라는 REST 방식으로 넘어가 있었고, WebSocket으로 피드백을 요청하던 옛날 코드는 전부 주석 처리되어 있었습니다. 즉 "코드가 길고 지저분하다"는 스타일 문제가 아니라, **사용자가 앱에서 피드백 버튼을 눌러도 아무 응답도 오지 않는 실제 기능 결함**이었습니다.

---

## 2. 원인

코드를 직접 추적하며 확인한 원인은 세 가지입니다.

### 2-1. SRP(단일 책임 원칙) 위반

`SocketVoiceHandler`는 "음성 파이프라인이 바뀔 이유"와 "GPT 피드백 로직이 바뀔 이유"라는, 서로 무관한 두 가지 변경 이유를 한 클래스에 담고 있었습니다. 피드백 응답 형식 하나만 바꾸고 싶어도 음성 STT/TTS 코드까지 같이 열어봐야 하는 구조였습니다.

### 2-2. 프론트-백엔드 계약 불일치 (가장 핵심 원인)

`FeedbackContainer.jsx`를 직접 읽어보니, 프론트는 이미 `fetch('http://.../chatFeedback/${option}/${msgId}')`로 REST GET 요청을 보내고 있었습니다. 하지만 백엔드에는 `/chatFeedback` 경로에 대응하는 컨트롤러가 아예 존재하지 않았습니다. 프론트가 먼저 REST로 전환했는데, 백엔드 쪽 리팩토링(#49)이 끝나지 않은 채 방치되면서 계약이 어긋난 상태로 남아있었던 것입니다.

---

## 3. 해결 (Solution)

Controller → Service → Repository 계층 구조를 지키면서, 피드백 처리를 `SocketVoiceHandler`에서 완전히 들어내 별도의 REST 컨트롤러로 옮겼습니다.

### After: 책임별로 분리된 구조


<img alt="스크린샷 2026-09-23 오후 4 15 28" src="https://github.com/user-attachments/assets/15098d99-95e2-4d2c-bbd1-3e1ca4dca2fa" />


### 요청 흐름 (After)

ㅁㅁㅁ

### 세부 변경 사항

1. **`ChatMessageService.getMsgTextByMsgId(msgId)` 추가** — 클라이언트가 `msgText`를 직접 실어 보내던 기존 방식을 없애고, 서버가 이미 저장해둔 원본(`chatMessageRepository`)에서 직접 조회하도록 변경. 클라이언트가 임의의 텍스트를 `msgId`에 붙여 조작할 수 있는 여지를 제거.
2. **`ChatFeedbackController` 컨트롤러 새로 추가** — `GET /chatFeedback/{feedbackType}/{msgId}`를 처리하는 얇은 REST 컨트롤러. 조회는 Service에, DB 저장은 Repository에 위임.
3. **`SocketVoiceHandler`에서 `handleTextMessage`, `FeedbackRepository` 필드, 관련 import 제거** — 이제 세션 관리 + 음성 파이프라인만 담당.
4. **`dto/GPT/FeedbackMessage` 삭제** — 더 이상 쓰는 곳이 없어 정리.


---

## 4. 결과 

| 항목 | Before | After |
|---|---|---|
| `SocketVoiceHandler`의 책임 | 4개 (세션/음성/피드백/랭킹) | 3개 (세션/음성/랭킹) |
| `GET /chatFeedback/{type}/{id}` 응답 | 404 (엔드포인트 없음) | 200 OK, `{ "content": "..." }` |
| 피드백 저장 방식 | WebSocket 핸들러가 Repository 직접 호출 | Controller → Service → Repository 계층 유지 |
