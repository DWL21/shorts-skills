# paper 스튜디오 지침 (bbibik과 별개, 처음부터 새로 씀)

종이 질감 위 모션그래픽으로 "궁금한 사실을 실제로 돌려 보여주는" 1분 이내 세로 영상.
그림 skia, 소리 숫자 합성, 인코딩 ffmpeg — 모두 로컬. 목소리만 고를 수 있다:
- `engine: supertonic` (무료·오프라인, M1~M5/F1~F5)
- `engine: google` + `model: gemini-3.1-flash-tts-preview` (Gemini TTS, `prompt`로 말투 지시, `tempo`로 빠르기. Google Cloud 요금·ADC 로그인 필요, 루트 `.env`의 `GOOGLE_TTS_PROJECT`)
- `engine: google` + `voice: ko-KR-Chirp3-HD-…` (Chirp 3 HD, `rate`)
목소리는 엔진이 자동으로 다듬는다 (저음 정리·압축·또렷함·치찰음 줄이기, `sound._voice_chain`).

## 명령
```bash
cd paper && uv sync
uv run paper script videos/<편>     # 대본·시간표 (TTS 생성, out/script.md)
uv run paper sheet  videos/<편>     # 장면마다 2장 검수 시트 (out/sheet.png), 시점 지정: ... 1.0 3.5
uv run paper build  videos/<편>     # 영상 (out/video.mp4, 1080×1920 30fps, -14 LUFS)
```
수정 → `sheet`로 직접 열어 보고 → `build`. 빌드는 20초 안팎.

## 디자인 규칙
- **종이 한 장**: 크림색 종이 배경만. 그라데이션·네온·글로우·어두운 배경 금지.
- **색은 셋**: 잉크(검정 계열) + 주홍 `red` 하나 + 형광펜 `marker`. 파랑 `blue`는 비교할 때만. 팔레트 이름만 쓴다 (`ink.py`).
- **글자는 크게, 적게**: 화면당 큰 숫자 1개 + 작은 설명 1~2개. 숫자는 `count_text`(큰 숫자+작은 단위).
- **비유는 납작한 도형**: 사람 아이콘·칸·점·선·자물쇠처럼 단순하게. 그림자는 카드에만 살짝.
- **모든 숫자는 움직이며 등장**: 세어 올라가기, 선이 그려지기, 칸이 채워지기. 정지 화면 0초.
- **출처 카드**: 실제 세계 주장은 원문 문장 카드 + 형광펜 + 아래 출처 표기 (영문 인용은 15단어 안).
- **0초부터 화면이 차 있다**: 첫 프레임에 이미 요소가 반쯤 등장해 있게 (t_in을 음수로).
- **마지막 장면 = 첫 장면** (루프).
- 쇼츠 UI 영역 피하기: 오른쪽 x>930·y 860~1640, 아래 y>1610. 자막 상자는 y=1450 고정(엔진).

## 대본 규칙
- 장면 하나 = 문장 2~4개, 4~9초. 전체 35~55초.
- `lines`는 자막 그대로(숫자 표기, `**강조**`). 목소리는 `ko.speak`가 자동으로 한글로 읽는다 (23명→스물세 명).
- 장면 전체를 한 번에 읽혀 억양을 살리고, 자막·그림은 쉼 자리에 맞춰 자동으로 나뉜다. 그림은 `ctx.at(i)`(i번째 문장 시작)에 맞춰 움직인다.
- 숫자는 `simulate()` 결과에서만. 반복 실험(보통 200회)의 평균에 가장 가까운 시드를 대표로.
- 훅: 첫 문장에 결과 숫자. 끝: 첫 장면으로 돌아오는 여운.

## 편 만들기 (`videos/NNN-slug/film.py`)
```python
VOICE = {"engine": "google", "voice": "Charon", "model": "gemini-3.1-flash-tts-preview", "tempo": 1.15,
         "prompt": "과학 설명 유튜브 내레이터처럼, 차분하지만 흥미롭게, ... 약간 빠른 템포로."}  # 기본 목소리 (2026-11-27 사용자 선택)
# 무료로 할 때: {"engine": "supertonic", "voice": "M1", "speed": 1.12, "steps": 32}
MUSIC = {"bpm": 84, "gain": 0.42, "seed": 3}
def simulate() -> dict: ...                # 실제 실행, 대본 숫자 전부
def scenes(d) -> list[Scene]:              # Scene(id, lines, draw, sfx=..., tail=..., zoom=...)
def draw(ink, ctx): ...                    # ctx.t, ctx.at(i), ctx.ramp(start, dur, "out|back|inout")
# sfx(ctx) -> [(초, 이름, 볼륨)]  이름: pop tick tap swish scribble chime thud rise
```
도구: `ink.text/rich/rect/circle/line/polyline/area/arc/marker/person/shadow_card`, `ease`, `fmt`.
예시: `videos/001-birthday/film.py` (교실 → 달력 → 쌍 → 곡선 → 1만 반 → 출처 → 루프).

## 구조
- `src/paper/ink.py` 그림 도구·팔레트·종이 · `film.py` 장면/시간표/병렬 렌더 · `voice.py` TTS(캐시 `.cache/tts`)
- `sound.py` 효과음·배경음 합성과 믹싱 · `ko.py` 숫자 읽기 · `cli.py`
