# 삐빅랩 영상 제작 지침 (Claude Code · Codex 공통) — 2026-11-27 개편

"일상·인기 궁금증을 **진짜로 돌린 시뮬레이션**으로 보여주는" 1분 이내 세로 영상 채널 (유튜브 쇼츠·인스타 릴스).
**2026-11-27부터 모든 새 편은 `paper/` 스튜디오로 만든다** — 종이 질감 모션그래픽, 클로드 + 로컬 도구만.
제작·디자인·대본 규칙의 원본은 **`paper/AGENTS.md`**. 이 문서는 채널 운영 규칙이다.

- 이전 엔진(`src/bbibik`, `episodes/`)은 옛 편 다시 빌드·업로드 기록용으로만 남긴다. 옛 지침: `docs/legacy-bbibik-engine.md`.
- 사용자에게 하는 설명은 모두 한국어.
- 타깃: 메인 10~20대 일반(확률·게임·생존·대결), 20~30대 직장인 생활 소재를 섞는다.

## 1. 한 편 만들기
```bash
cd paper && uv sync
# videos/NNN-slug/film.py 작성 (simulate + scenes) — paper/AGENTS.md 규칙
uv run paper script videos/NNN-slug   # 대본·시간표 확인
uv run paper sheet  videos/NNN-slug   # 검수 시트를 직접 열어 겹침·빈 화면·쇼츠 UI 영역 확인
uv run paper build  videos/NNN-slug   # → out/video.mp4 (1080×1920, -14 LUFS)
```
- 이미지를 볼 수 있는 에이전트는 `sheet.png`를 **직접 열어** 고친다. 첫 프레임(0.0초)도 꼭 본다.
- 내레이션 확인: 받아쓰기(`mlx-whisper`, 루트 `uv run --extra qa`)로 대본과 일치하는지 본다.

## 2. 소재 고르기와 검증
1. **훅이 되는 사실**이 있어야 한다: 듣자마자 "진짜?"가 나오는 것 (예: "23명이면 생일 겹칠 확률 50% 넘어요").
2. 시뮬레이션은 **실제로 돌린다.** 대본 속 숫자는 `simulate()` 결과에서만 (지어내기 금지).
3. **반복 실험으로 운이 아닌지 확인** (보통 200회). 결론이 70% 미만에서만 성립하면 빼거나 약하게 말한다.
4. 대표 시드는 반복 실험 **평균에 가장 가까운 것**.
5. 실제 세계 주장은 웹으로 확인하고, 원문을 `videos/<편>/research/`에 저장한다 (`uv run bbibik research add paper/videos/<편> <url>` 사용 가능). 근거가 한 곳뿐이면 다른 출처를 더 찾는다. 화면의 출처 카드에도 출처를 적는다 (영문 인용 15단어 안).
6. 피할 것: 투자 조언처럼 들리는 결론, 근거 없는 소재(MBTI 등), 레퍼런스 채널과 겹치는 표현·에피소드.

## 3. 반복·대량 생산 콘텐츠 주의 (수익화 심사)
템플릿에 소재만 바꿔 찍은 영상은 수익화가 막힐 수 있다. 매 편:
- [ ] **새 실험:** 시뮬레이션 모델이 이전 편과 다르다 (파라미터만 바꾼 편 금지).
- [ ] **새 그림:** 비유 도형·장면 배치가 이전 편과 다르다 (교실 → 달력 → 지하철 단면 …). 종이·색·자막 틀은 같아도 된다 (일관성).
- [ ] **새 원리·고유한 결과:** 그 편에서만 나온 실제 숫자가 대본의 중심.
- [ ] **대본은 새로 쓴다:** 훅·마무리 문장도 매번 다르게.

## 4. 통계 기반 자가 개선 (매 편)
- 공개 3일 뒤 Studio 숫자를 읽기 전용으로 읽어 `uv run bbibik metrics add <id> --stayed .. --avg-view .. --views ..`로 기록, `uv run bbibik metrics report` → `docs/metrics-report.md`. 새 편 기획 전에 읽는다.
- 멈춘 구간으로 진단 (`docs/channel-laws.md` 법칙 13): ~500회 = 훅, 1천~5천회 = 저장·공유 이유와 댓글 질문, 5천~1만회 = 길이.
- 다음 편은 **변수 하나만** 바꾼다 (film.py 맨 위 `# 실험: <변수> <이전>→<이번>`).
- 48시간 안에 지우거나 다시 올리지 않는다.

## 5. 업로드 (예약: 매일 오후 7:15 · 8:15)
- **사용자가 완성본을 검토·승인한 뒤에만**, "업로드해/예약해"라고 지시한 경우에만 올린다.
- 유튜브: `.claude/skills/bbibik-upload/SKILL.md`, 인스타 릴스: `.claude/skills/bbibik-reels/SKILL.md` (Claude in Chrome, 크롬 bbibik 프로필).
- 업로드 문구(제목 3안·설명·태그·고정 댓글·릴스 캡션)는 지금 `paper`가 자동으로 만들지 않는다 → 편마다 `videos/<편>/out/upload.md`에 직접 쓴다 (설명에 출처 URL 포함). 썸네일은 영상 속 꽉 찬 장면을 `paper sheet <편> <초>`로 뽑아 쓴다.
- 업로드 후 `uv run bbibik record <id> --publish-at <시각> --url <주소>` (기록은 루트 `schedule.yaml`).
- 크롬 조작은 Sonnet 하위 에이전트에게 맡긴다.

## 6. 구조
- `paper/` — 새 스튜디오 (제작 규칙 `paper/AGENTS.md`, 편 `paper/videos/NNN-slug/`)
- `docs/` — 운영 법칙·지표·리서치, `topics.yaml` — 소재 목록, `schedule.yaml` — 예약 대장
- `src/bbibik/`, `episodes/` — 이전 엔진 (새 편에 쓰지 않음)
