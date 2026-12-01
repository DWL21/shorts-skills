---
name: bbibik-short
description: 삐빅랩 영상을 소재 하나로 끝까지 만든다 — 시뮬레이션, 종이 모션그래픽 영상(paper 스튜디오), 업로드 문구. "쇼츠 만들어", "다음 편 만들어", "/bbibik-short <소재>" 요청에 사용.
---
1. 루트 `AGENTS.md`(운영)와 `paper/AGENTS.md`(제작·디자인·대본)를 읽는다. `docs/metrics-report.md`도 읽는다.
2. 소재가 번호면 `topics.yaml`에서 찾고, 문장이면 그대로 쓴다. 훅이 될 사실을 먼저 정한다.
3. `paper/videos/NNN-slug/film.py` 작성: `simulate()` → 반복 실험(200회)으로 결론이 운이 아닌지 확인 → 평균에 가까운 대표 시드. 예시는 `paper/videos/001-birthday/film.py`.
4. 실제 세계 주장은 원문을 `paper/videos/NNN-slug/research/`에 저장하고, 화면 출처 카드와 설명에 출처를 넣는다.
5. 루트 AGENTS.md 3장 "반복·대량 생산 콘텐츠 주의"를 확인한다 (새 실험·새 그림·새 원리·새 대본).
6. `uv run paper script` → `uv run paper sheet`로 0초·장면별 그림을 직접 열어 보고 고친다.
7. `uv run paper build` → 길이(35~55초)·음량·받아쓰기 일치를 확인한다.
8. `out/upload.md`에 제목 3안·설명(출처 포함)·태그·고정 댓글(번호 투표형)·릴스 캡션을 쓴다.
9. `topics.yaml`의 status를 done으로 바꾼다.
10. 사용자에게 한국어로 보고: 영상 파일, 핵심 결과 숫자와 반복 실험 결과, 제목·캡션. 업로드는 사용자가 지시할 때만 `/bbibik-upload`로 한다.
