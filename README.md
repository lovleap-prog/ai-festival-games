# AI융합페스티벌 — 인공지능 오락실

> 컨트롤러는 두고 오세요. 단, 몸은 꼭 챙겨 오세요.

손·몸·얼굴을 카메라로 인식하는 초등학생용 AI 체험 오락실입니다. 크롬·엣지·사파리에서 카메라를 허용하고 실행합니다.

**플레이:** https://lovleap-prog.github.io/ai-festival-games/

| # | 게임 | 파일 | AI 기술 |
|---|---|---|---|
| 01 | 손날 셰프 | `과일자르기/과일자르기.html` | 손 인식 (MediaPipe Hand Landmarker) |
| 02 | 벽이 온다! | `벽통과하기/벽통과하기.html` | 자세 인식 (MediaPipe Pose Landmarker) |
| 03 | 가위바위보 맞짱 | `가위바위보/가위바위보.html` | 손 모양 인식 (MediaPipe Hand Landmarker) |
| 04 | 표정 오디션 | `표정미션/표정미션.html` | 얼굴 인식 (MediaPipe Face Landmarker) |

- 공통 디자인: `assets/theme.css`
- 카메라 영상은 저장하거나 전송하지 않습니다. 랭킹은 사용하는 기기의 브라우저에만 저장됩니다.
- 실행할 때 AI 라이브러리와 모델을 인터넷에서 불러옵니다.

## 사용한 공개 자료
- 그림: [Microsoft Fluent Emoji](https://github.com/microsoft/fluentui-emoji) (MIT)
- 글꼴: [Black Han Sans](https://github.com/google/fonts/tree/main/ofl/blackhansans), [Pretendard](https://github.com/orioncactus/pretendard) (SIL OFL 1.1)
- AI: [MediaPipe](https://github.com/google-ai-edge/mediapipe) (Apache 2.0)
