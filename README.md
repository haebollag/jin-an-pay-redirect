# jin-an-pay-redirect

`https://pay.jin-an.kr` 으로 들어오면 **진안 빠망카드 지도** (`https://jinan-bamang-map.baze.cloud/`)로 자동 이동시키는 초경량 리다이렉트 페이지입니다.

- 운영: GitHub `haebollag/jin-an-pay-redirect` → Azure Static Web App **Free** 플랜 (추가 비용 0원, 자동 무료 SSL)
- DNS: 가비아 `jin-an.kr` 의 `pay` CNAME → Static Web App 기본 호스트명
- `http://pay.jin-an.kr` 은 Static Web App이 자동으로 HTTPS로 보낸 뒤, 페이지가 목적지로 이동합니다.
- 엔드포인트는 `index.html` 의 `<meta http-equiv="refresh">` + `location.replace()` 두 가지로 처리합니다. (Azure Static Web Apps `staticwebapp.config.json` 의 라우트 리다이렉트는 외부 도메인 URL을 지원하지 않아 내부 rewrite만 둡니다.)
- 어떤 경로(`/aaa` 등)로 들어와도 `navigationFallback` 으로 `index.html` 을 내려줍니다.

## 파일

- `index.html` — 즉시 리다이렉트 + 수동 링크 안내 (한지색 배경의 안내 카드)
- `staticwebapp.config.json` — `navigationFallback` rewrite, 기본 보안 헤더
- `README.md` — 이 문서

## 목적지 바꾸기

`index.html` 의 세 곳(`meta refresh` URL, `link rel="canonical"`, `window.location.replace`, 본문 링크)을 바꿔 `main` 브랜치에 푸시하면 GitHub Actions가 자동으로 배포합니다.

## 연결 정보

| 항목 | 값 |
| --- | --- |
| 주소 | `https://pay.jin-an.kr/` (http 접속은 자동 HTTPS 전환) |
| 목적지 | `https://jinan-bamang-map.baze.cloud/` |
| 소유 | 지역청년문화 사회적협동조합 해볼락 |
