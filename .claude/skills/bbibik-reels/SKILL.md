---
name: bbibik-reels
description: 삐빅랩 영상을 Claude in Chrome 확장으로 인스타그램(@bbibiklab)에 릴스로 올린다. "릴스 올려", "인스타 업로드해", "/bbibik-reels <에피소드>" 요청에 사용. 사용자가 업로드를 지시했을 때만 실행.
---
# 원칙
- 인스타그램 웹(instagram.com)에는 **예약 기능이 없다** → 지시받은 시점에 바로 게시한다. 보통 유튜브 공개 시각(오후 7:15·8:15)에 맞춰 올린다.
- 크롬 조작은 **Sonnet 하위 에이전트**로 진행한다(사용자 지정). 메인은 패키지 생성, 대장 정리, 결과 확인.
- 크롬은 **bbibik 프로필**: deviceId `<크롬 프로필 deviceId>` (`list_connected_browsers` → `select_browser`). 인스타 로그인 상태 유지(계정을 바꾸거나 로그아웃하지 않는다).
- 같은 영상이 `schedule.yaml`에 platform instagram 으로 이미 있으면 다시 올리지 않는다.

# 준비 (메인)
1. `uv run bbibik package episodes/<ep>` → `out/upload.C.json` (video, cover, instagram_caption).
2. 영상 9.3MB 이하 확인 (크롬 확장 업로드 한도 10MB).

# 인스타그램 웹 절차 (Sonnet 에이전트)
도구 한 번에 로드: `list_connected_browsers, select_browser, tabs_context_mcp, navigate, computer, find, file_upload, read_page, get_page_text, browser_batch, tabs_close_mcp`.
1. 새 탭 → `https://www.instagram.com/bbibiklab/`. 프로필이 bbibiklab(삐빅랩 | 일상 코드 실험)인지 확인.
2. 왼쪽 메뉴 **만들기(+)** → **게시물**(또는 릴스) → `find`로 `file-input`을 찾아 `file_upload`에 json의 video 경로. (컴퓨터에서 선택 버튼은 누르지 않는다.)
3. "동영상 게시물은 이제 릴스로 공유됩니다" 안내가 나오면 **확인**.
4. 자르기 화면: 비율 아이콘 → **원본**(9:16 유지) → **다음**.
5. 편집 화면: **커버 사진** → **컴퓨터에서 선택**이 있으면 `file-input`에 json의 cover 경로를 올린다(없으면 영상 첫 장면 그대로) → **다음**.
6. 캡션 칸에 instagram_caption을 그대로 입력(해시태그 포함). 위치·태그는 비운다.
   - **고급 설정**: "AI 라벨" 항목이 있으면 끈 상태 유지(실사 합성이 아님). 좋아요 수 숨기기 등은 건드리지 않는다.
7. **공유하기** → "릴스가 공유되었습니다" 확인 → 프로필 릴스 탭에서 새 릴스를 열어 주소(`https://www.instagram.com/reel/...`)를 읽는다 → 탭 닫기.

8. (지시받았을 때) 고정 댓글: 릴스 아래에 pinned_comment를 댓글로 단다. **인스타 웹에는 댓글 고정 메뉴가 없다**(⋯ = 삭제/취소뿐, 2026-11-15 확인) → 고정은 사용자가 휴대폰 앱에서 한다.
9. 게시 후 프로필 릴스 탭에서 같은 영상이 두 개 올라가지 않았는지 확인한다.

# 기록·보고 (메인)
- `uv run bbibik record <id> --platform instagram --publish-at <게시 시각 ISO> --url <릴스 주소> --status 게시됨`
- 사용자에게 한국어로: 게시 시각, 주소, 다음 할 일(스토리 공유, 처음 1시간 댓글 답글 = 초반 반응 속도가 다음 노출 단계를 정함).
- 조회수가 낮아도 48시간 안에 삭제·재업로드하지 않는다 (법칙 13). 3일 뒤 3초 시청률·저장·공유를 읽어 `bbibik metrics`에 기록.

# 멈출 때
- 로그인·본인 확인·"의심스러운 로그인" 화면 → 멈추고 사용자에게 직접 해 달라고 한다.
- 업로드 실패·형식 오류·정책 경고 → 게시하지 말고 보고.
