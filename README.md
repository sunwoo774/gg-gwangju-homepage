# 경기도 광주 한일윌로모터펌프 - 파워펌프 서비스센터

경기도 광주시(광주광역시 아님) 지역 지하수 모터펌프, 배수펌프, 심정펌프, 압력탱크, 동파, 인버터 낙뢰 피해 출장수리 전문 웹사이트입니다.

## 구성 (2026-12 펌프히어로 개편)

- **첫 화면(index.html)**: 홍천·여주와 같은 펌프히어로 구성. 색은 코발트블루 + 테라코타(`assets/css/regional.css`).
- **순서**: 증상 → 출장비(출장비·점검비·작업비 구분 카드 3개) → 멤버십 → 광주 작업 기록 → 작업 방식 → 출장 지역(2읍 4면 10동) → 현장사진 → 자주 묻는 질문.
- **작업 기록**: CRM 기록에서 읍·면과 작업 내용만 씀. 손님 이름·번지·전화번호는 넣지 않음.
- **안내 페이지(guides/)·멤버십(membership.html)**: 기존 `style.css`, `script.js` 그대로 쓰고 이름만 펌프히어로로 맞춤.
- 공통 연락처: 010-4757-3396, 카카오채널(`pf.kakao.com/_FxaExan`), 매장 경기도 양평군 양평읍 남북로 108

## 로컬 미리보기

```bash
python3 -m http.server 8000
# 또는
npx serve .
```

브라우저에서 `http://localhost:8000` 으로 접속하세요.

## Netlify 배포 방법

1. [Netlify](https://app.netlify.com) 로그인 후 이 폴더를 드래그 & 드롭
2. 또는 Git 연결 → Build command 비워두기 → Publish directory `.`

## 배포 후 변경 필요 사항

- [ ] `/images/media/` 폴더에 실제 작업 사진 추가 (배수펌프, 심정펌프 등) — 현재는 "현장 사진 준비 중" 플레이스홀더
- [x] `/images/og-image.svg` Open Graph 이미지 추가 (1200x630px)
- [ ] 도메인 연결 후 canonical, og:url, og:image URL 변경
- [ ] `sitemap.xml`, `robots.txt`의 Sitemap URL 변경
- [ ] 네이버 서치어드바이저 / 구글 서치 콘솔 등록
- [ ] 영업시간·전화번호·주소 등 실제 정보 최종 확인
