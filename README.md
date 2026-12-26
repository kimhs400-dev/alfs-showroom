# ALFS 플래그십 3D 쇼룸 (alfs-showroom)

알프스 플래그십 3D 쇼룸 정적 배포본 — **v42** (2026-12-26). 공식 주소: https://alfs-showroom-official.vercel.app/ (deed.page `alfs-showroom-v2` v42와 같은 내용 — 주소·메타는 Vercel 본체 주소).

- `index.html` — 3D 쇼룸 (Three.js 번들 포함, 외부 빌드 없음)
- `assets/` — three.min.js · 텍스처 · 음성(9개 언어 mp3) · og 이미지
- `vercel.json` — 정적 사이트 설정 (프레임워크·빌드 명령 없음, `cleanUrls`)

## Vercel

Import Project → 이 저장소(`kimhs400-dev/alfs-showroom`, `main`) → Framework Preset **Other**,
Build Command 비움, Output Directory **`.`** (루트). `vercel.json` 이 정적 배포를 그대로 처리합니다.

## v42 변경 (2026-12-26)

- 문 클릭 입장 직후 마우스 버튼을 누르지 않아도 hover 만으로 시점이 돌던 버그 수정 — 입장 탭 pointerup 이 `endPointer` 를 막아 `pointers` 맵에 마우스 pointerId 가 남던 문제. `pointermove` 는 마우스 `buttons===0` 이면 눌림 상태를 해제하고 무시, `blur`/`visibilitychange` 에서도 해제
- 쇼룸 내부 소파 9석(VIP 3인 소파 1 · VIP 1인 암체어 2 · 메인 홀 버건디 암체어 4 · 상담 베이지 암체어 2) 클릭 → 앉기(기존 앉기 UX·좌석 시점 그대로). VIP 3인 소파의 `clickify("vip")` 제거(오륜미네랄 패널이 뜨던 문제) · 테이블 위 미네랄 병 클릭은 기존대로 미네랄 안내
- VIP 테이스팅 테이블 바스툴 4개 등받이 수정 — 두께 있는 곡면 쉘 + 시트와 연결하는 브라스 지지대 2개, 황동 파이핑 토러스 각도를 쉘 호(th0~th0+bLen)와 일치시킴
- VIP 좌측 벽면 ORIGIN / BRAND STORY 명판 도슨트 음성 바인딩(`vipOrigin`·`vipPlan`) — 음성 파일(문정 성우 9개 언어) 도착 전에는 요청 없이 조용히 스킵, `ALFS_I18N.audio_new` 에 언어가 등록되면 자동 재생

## v40 변경 (2026-12-24)

- 안쪽 중문(2차 자동문) 자동 개폐를 안↔밖 양방향으로 (홀 0.6m·복도 1.3m 앞에서 열림, 1차 문은 복도 안쪽 2.1m·거리 쪽 3.3m)
- 바닥 탭(클릭) 이동 속도 약 40% 완화 (TAP_SPEED 9 → 5.4 m/s, 0.75~1.60초, 스무스스텝 이징) · 자동문은 충분히 열릴 때까지 문 앞에서 대기 후 통과
- 출구 "거리로 나가기" 팝업: 매장 안에서 문(손잡이·유리문)을 직접 클릭/탭했을 때만 — 근접 자동 팝업 제거, 매장 밖·바닥 탭에서는 절대 표시 안 함
