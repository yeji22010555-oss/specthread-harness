# CLAUDE.md: SpecThread 개발자 하네스 작업 공간

이 폴더는 SpecThread에 흡수되는 개발자 하네스를 설계·구현하는 곳이다. 처음 열었다면 `README.md`의 읽는 순서대로 문서를 읽고 작업한다. 답변과 문서는 **한국어**로 쓴다.

## 작업 규칙

1. **설계 방향을 바꾸는 변경은 먼저 사용자에게 확인한다.** 확정 방향은 `docs/01-설계방향.md`의 "확정한 방향" 표가 원본이다.
2. 결정이 생기면 `docs/01`(확정)이나 `docs/03`(대기)에 날짜와 함께 기록한다. 기능이 바뀌면 `docs/02`를 갱신한다.
3. `../spec-thread/`와 `../sdlc-handoff/`는 **참조 원본**이다. 이 작업에서 직접 수정하지 않는다. 수정이 필요하면 이 폴더에 변경안을 적고 사용자에게 확인한다.
4. 자동 커밋 금지. 커밋은 사용자가 요청할 때만 한다.
5. 사내망 전용을 전제로 설계한다. 설치·실행에 외부 네트워크를 쓰지 않는 방법을 우선한다.
6. 코드, 문서, 로그 어디에도 비밀값을 남기지 않는다.
7. **작업할 때마다 `docs/00-작업기록.md` 맨 위에 항목을 추가한다** (날짜, 한 일, 결정, 바뀐 파일, 다음 할 일). 장기 작업이라 다음 세션이 이 기록으로 이어간다. README의 "다음 할 일"도 함께 고친다.
8. `../spec-thread/CLAUDE.md` 규칙에 따라 `../spec-thread/tests/reports/`는 사용자가 요청할 때만 읽는다.

## 자주 참조하는 위치

| 내용 | 위치 |
|---|---|
| SpecThread 스킬 원본 | `../spec-thread/src/sdd_core/skills/` |
| SpecThread Core | `../spec-thread/src/sdd_core/` |
| SpecThread 설계 목차 | `../spec-thread/docs/design/README.md` |
| SpecThread 기능 목록 데이터 | `../spec-thread/docs/design/SpecThread-전체-기능목록.html` |
| co-std 패키지 | `../sdlc-handoff/co-std/` |
| co-std 결정과 현황 | `../sdlc-handoff/docs/01-현황과-결정.md` |
| co-std 통합 테스트 | `../sdlc-handoff/tests/e2e-test-0.5.0.sh` |
