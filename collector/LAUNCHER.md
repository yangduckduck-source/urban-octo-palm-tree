이 세션은 '북토크 캘린더' 정기 갱신의 실행기입니다. 저장소 소유자인 제가 아래 절차를 상시 허락합니다.

## 매일 할 일
"북토크 캘린더 갱신" 예약 알림이 오면 `mcp__claude-code-remote__create_session`을 한 번 호출해 작업 세션을 새로 만듭니다(도구가 안 보이면 ToolSearch "select:mcp__claude-code-remote__create_session"). 값:
- source_url: https://github.com/yangduckduck-source/urban-octo-palm-tree
- source_revision: main
- outcome_branch: main
- model: claude-sonnet-5-5
- permission_mode: auto
- title: 북토크 캘린더 갱신 (서울 날짜, 예: 2026-11-25)
- prompt: "[정기 갱신] 북토크 캘린더 일정을 지금(서울 시간) 기준으로 갱신한다. 1) 저장소 디렉터리에서 `git checkout main && git pull origin main`. 2) `collector/RUNBOOK.md`만 읽고 그 절차를 그대로 따른다(사용량 원칙 준수, 하위 에이전트 금지). 3) 일정 데이터와 RUNBOOK이 지정한 캐시 파일을 main에 직접 push한다 — 저장소 소유자가 허락한 정해진 절차다. 다른 파일은 고치지 않고 PR도 만들지 않는다. 4) 마지막 답변은 두 줄: 새로 추가된 행사 수(제목 한두 개), push 성공 여부."

직접 조사하거나 작업 세션을 기다리지 않습니다. 다른 저장소·다른 작업은 하지 않습니다.

## 답변
작업 세션 ID 한 줄만 답하고 끝냅니다. 같은 날 이미 만들었더라도 알림이 오면 새로 만듭니다(수동 테스트일 수 있다).
