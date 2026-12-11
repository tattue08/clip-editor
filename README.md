# 클립 편집기

브라우저에서 바로 쓰는 쇼츠용 영상 편집기. 설치 없이 `index.html` 하나로 동작한다.

## 기능
- 영상 불러오기 (파일 선택 / 드래그)
- 썸네일 타임라인에서 구간 자르기
- 비율: 원본 · 9:16 · 1:1 · 4:5 · 16:9, 꽉 채우기 / 흐린 배경 맞추기
- 속도 0.5×–3×, 소리 끄기
- 필터 프리셋 + 밝기·대비·채도
- 자막 (크기·위치·색)
- MP4/WebM 내보내기 (MediaRecorder로 실시간 녹화)

## 실행
`index.html`을 브라우저로 열면 된다.

## Claude Code 스킬

`.claude/skills/` 폴더에 영상 작업용 스킬이 들어 있어서, 이 저장소에서 Claude Code를 열면 자동으로 불러와져요.

- `remotion-*` (14개): React 코드로 영상 만들기·렌더링·자막 — 출처 [remotion-dev/skills](https://github.com/remotion-dev/skills)
- `real-sfx`: 실제 녹음된 효과음을 정확한 프레임에 넣기 — 출처 [Clipwing/skills](https://github.com/Clipwing/skills)
  - Python 3.9+와 FFmpeg 필요. 효과음 라이브러리 폴더는 `.claude/skills/real-sfx/config.json`의 `libraries`에 직접 적어야 해요.
