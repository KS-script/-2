# SYNC — 웹 버전

YouTube 음악 플레이어. GitHub Pages로 배포 가능한 순수 HTML/CSS/JS 버전입니다.

## GitHub Pages 배포

1. 이 저장소를 GitHub에 push
2. Settings → Pages → Branch: `main` / Folder: `/ (root)` 선택 후 Save
3. `https://<username>.github.io/<repo>/` 에서 접속

## 변경 사항 (Windows Forms → 웹)

| 기능 | Windows Forms | 웹 버전 |
|------|-------------|--------|
| YouTube 검색 | C# InnerTube API | JS fetch (allorigins CORS 프록시) |
| 자동완성 | C# Google Suggest | JS fetch (allorigins CORS 프록시) |
| 가사 | C# lrclib.net HttpClient | JS fetch (lrclib.net 직접) |
| 창 닫기/최소화 | C# WinForms | **제거** |
| 전체화면 | C# 최대화 + DWM | 브라우저 Fullscreen API |
| 오버레이 모드 | C# LyricsForm 별도 창 | **제거** |
| 드래그 이동 | C# WM_NCLBUTTONDOWN | **제거** |

## 주의

- YouTube InnerTube API는 비공식 API입니다.
- CORS 우회를 위해 [allorigins.win](https://allorigins.win) 프록시를 사용합니다.
- 가사는 [lrclib.net](https://lrclib.net) 에서 직접 가져옵니다 (CORS 허용).
