# Static Site 템플릿

SU-AI Innovation Ecosystem 플랫폼용 정적 웹사이트 스타터 킷입니다.

## 소개

이 템플릿은 순수 HTML/CSS/JS로 구성된 정적 웹사이트입니다. 별도의 빌드 과정 없이 Nginx를 통해 바로 서빙됩니다.

## 기능

- 반응형 HTML/CSS 레이아웃
- 카드형 UI 컴포넌트
- Docker (Nginx) 기반 자동 배포

## 시작하기

### 로컬에서 확인

`index.html`을 브라우저에서 직접 열거나, 간단한 HTTP 서버를 실행합니다:

```bash
npx serve .
# 또는
python -m http.server 8000
```

## 배포

GitHub 저장소에 push하면 SU-AI 플랫폼에서 Nginx 기반 정적 사이트로 자동 배포됩니다.

## 커스터마이징

| 파일 | 설명 |
|------|------|
| `index.html` | 메인 페이지 |
| `css/style.css` | 스타일시트 |
| `js/main.js` | JavaScript |
| `assets/` | 이미지, 폰트 등 정적 자원 |
| `su-ai.config.json` | 플랫폼 설정 파일 |

## 프로젝트 구조

```
├── index.html
├── css/
│   └── style.css
├── js/
│   └── main.js
├── assets/
│   └── .gitkeep
├── su-ai.config.json
└── README.md
```
