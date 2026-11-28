# 다섯그루 EV 충전

이웃이 함께 쓰는 전기차 충전 예약 웹앱입니다. GitHub Pages로 제공되는 정적 화면이고, 예약 데이터는 Apps Script 웹 앱(Google 스프레드시트)이 처리합니다.

## 화면

- 4자리 비밀번호 잠금 (비밀번호는 이 저장소에 없습니다. 화면에서 입력하면 기기 localStorage에만 보관됩니다.)
- 빠른 예약: 사용자(3호집/4호집) · 차량(EV5/EV6) · 시간(오늘/내일/모레 22:00~08:00) · 배터리 %
- 예약 · 충전완료 목록, 원터치 충전완료, 예약 삭제
- 휴대폰에서 '홈 화면에 추가'하면 앱처럼 열립니다(PWA 매니페스트 포함)

## 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 화면 전체 (HTML/CSS/JS 한 파일) |
| `manifest.json` | PWA 매니페스트 |
| `icon.svg`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | 앱 아이콘 |

## 통신

`index.html`은 Apps Script 웹 앱의 `/exec` 주소로 `fetch` POST 요청을 보냅니다.
본문은 `Content-Type: text/plain`인 JSON이며, `action`은 `dashboard` · `save` · `done` · `delete` 중 하나이고 모든 요청에 `pin`을 함께 보냅니다.

"action": "dashboard", "pin": "****"

응답은 JSON입니다 (`ok`, `rows` 등).

## 배포

`main` 브랜치의 루트를 GitHub Pages로 배포합니다. 파일을 바꿔 커밋·푸시하면 1분 안에 반영됩니다.
