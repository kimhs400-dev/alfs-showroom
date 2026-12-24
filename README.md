# ALFS 플래그십 3D 쇼룸 (alfs-showroom)

알프스 플래그십 3D 쇼룸 정적 배포본 — **v40** (2026-12-24). 공식 주소: https://alfs-showroom-official.vercel.app/ (deed.page `alfs-showroom-v2` v40과 같은 내용에서 주소·메타만 새 주소로 교체).

- `index.html` — 3D 쇼룸 (Three.js 번들 포함, 외부 빌드 없음)
- `assets/` — three.min.js · 텍스처 · 음성(9개 언어 mp3) · og 이미지
- `vercel.json` — 정적 사이트 설정 (프레임워크·빌드 명령 없음, `cleanUrls`)

## Vercel

Import Project → 이 저장소(`kimhs400-dev/alfs-showroom`, `main`) → Framework Preset **Other**,
Build Command 비움, Output Directory **`.`** (루트). `vercel.json` 이 정적 배포를 그대로 처리합니다.

## v40 변경 (2026-12-24)

- 안쪽 중문(2차 자동문) 자동 개폐를 안↔밖 양방향으로 (홀 0.6m·복도 1.3m 앞에서 열림, 1차 문은 복도 안쪽 2.1m·거리 쪽 3.3m)
- 바닥 탭(클릭) 이동 속도 약 40% 완화 (TAP_SPEED 9 → 5.4 m/s, 0.75~1.60초, 스무스스텝 이징) · 자동문은 충분히 열릴 때까지 문 앞에서 대기 후 통과
- 출구 "거리로 나가기" 팝업: 매장 안에서 문(손잡이·유리문)을 직접 클릭/탭했을 때만 — 근접 자동 팝업 제거, 매장 밖·바닥 탭에서는 절대 표시 안 함
