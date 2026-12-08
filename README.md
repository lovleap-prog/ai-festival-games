# AI 체험 게임

카메라로 손·몸·얼굴을 인식하는 초등학생용 체험 게임입니다. 크롬·엣지에서 카메라를 허용하고 실행합니다.

| 게임 | 파일 | AI 기술 |
|---|---|---|
| AI 과일 싹둑! | `과일자르기/과일자르기.html` | 손 인식 (MediaPipe Hand Landmarker) |
| 몸으로 벽 통과하기 | `벽통과하기/벽통과하기.html` | 자세 인식 (MediaPipe Pose Landmarker) |
| AI 가위바위보 대결 | `가위바위보/가위바위보.html` | 손 모양 인식 (MediaPipe Hand Landmarker) |
| 표정 미션 | `표정미션/표정미션.html` | 얼굴 인식 (MediaPipe Face Landmarker) |

- 첫 화면: `index.html`
- 카메라 영상은 저장하거나 전송하지 않습니다. 랭킹은 사용하는 기기의 브라우저에만 저장됩니다.
- 실행할 때 AI 라이브러리와 모델을 인터넷에서 불러옵니다.
- 과일·폭탄·별 그림: [Microsoft Fluent Emoji](https://github.com/microsoft/fluentui-emoji) (MIT, `과일자르기/images/LICENSE.txt`)
