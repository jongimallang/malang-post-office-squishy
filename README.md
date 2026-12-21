# 📮 반짝반짝 말랑 우체국

초등 저학년용 **스퀴시북 만들기 놀이**를 폰에서 그대로 해 보게 만든 웹 게임입니다.
`work/malang-post-office/` 의 「반짝반짝 말랑 우체국 놀이」 파노라마 펼침 배경 4쌍(8면)과
오리기 조각 54종을 그대로 옮겼습니다.

- 친구 6명(하린·나윤·예림·소이·시우·도윤) + 펫 2마리(몽이·구구)
- 의상 11벌 · 머리장식 6종 · 구두 3켤레 · 로비·접수·포장 소품 12종 · 분류·배달 소품 12종 · 말랑 스퀴시 2종
- 4단계: 🎨 도안 고르기 → 1 ✂️ 오리기 → 2 ☁️ 솜·테이프 → 3 🏰 꾸미기
- 코너 4곳(파노라마 4쌍 = 8면):
  1. 로비 & 접수 창구 — 번호표 뽑기, 편지·소포 저울 재기, 우표 붙이기, 접수 도장 쾅
  2. 포장대 & 편지 분류실 — 뽁뽁이로 상자 꾸미기, 테이프 붙이기, 주소 라벨·리본, 편지 3장 분류, 소인·바코드 스캔
  3. 택배차 & 마을 거리 — 택배차에 짐 싣기, 핸드트럭으로 나르기, 집집마다 배달 벨, 수령 사인, 몽이 간식
  4. 마을 우체통 & 우체국 보관함 — 우체통에 엽서 3장 넣기, 우체통 모형 기념 엽서, 우체통 열쇠·영수증, 보관함 반짝 정리, 말랑 스퀴시 꾹 누르기
- 코너마다 미션 4~5가지(모두 20개) → 다 채우면 우체국 하루 완성
- `📸 놀이판 사진 저장`(1280×1280) · BGM 128 BPM 60.000초 원형 루프
- 방문자 통계: Google Analytics(익명) · 하단 안내 문구

- 웹 주소(예정): **https://jongimallang.github.io/malang-post-office-squishy/**
- 저장소: `jongimallang/malang-post-office-squishy` (`main`·`gh-pages` 같은 커밋)

만든 곳: 종이말랑 (https://blog.naver.com/ultralove486)

## 다시 만들기

```bash
python3 work/malang-post-office-game/prep_assets.py         # 조각·배경 webp + data.js + 66조합 실측·보정
python3 work/malang-post-office-game/make_page.py           # 게임 페이지 생성
python3 work/malang-post-office-game/make_bgm_post_office.py # 60.000초 루프 BGM (128 BPM)
python3 work/malang-post-office-game/make_site.py           # 배포 패키지 + zip
```

## 검수

```bash
LD_LIBRARY_PATH=/workspace/.chromium-libs/usr/lib/x86_64-linux-gnu \
  python3 work/malang-post-office-game/test_flow.py         # 360·1180 전 과정
LD_LIBRARY_PATH=/workspace/.chromium-libs/usr/lib/x86_64-linux-gnu \
  python3 work/malang-post-office-game/check_dress_game.py  # 66+36+18조합 실착 검수
LD_LIBRARY_PATH=/workspace/.chromium-libs/usr/lib/x86_64-linux-gnu \
  python3 work/malang-post-office-game/verify_site.py       # 배포 패키지 검수 (--url 로 라이브)
```
