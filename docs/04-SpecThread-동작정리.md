# SpecThread 동작 정리

> 2026-12-10, SpecThread Core 0.9.0 · 설계 3.0의 스킬, 코드, 설계 문서를 읽고 정리했다. 실제 Claude Code 세션으로 확인한 내용은 아니다.
> 경로는 `../spec-thread/` 기준이다.

## 1. 구성

| 구성 | 정체 | 위치 |
|---|---|---|
| Core | Python 명령줄 프로그램 `sdd-core`. AI도 서버도 아니다. 부를 때만 실행되고, Baseline 파일을 읽고 쓰고, JSON을 돌려주고 끝난다. 모듈 24개, 약 6천 줄, PyYAML·psutil 의존 | `src/sdd_core/` |
| 스킬 | `sdd-init`, `sdd-develop`, `sdd-sync`, `sdd-mode`. 설치 때 본문 뒤에 `_conversation.md`를 붙여 `.claude/skills/<이름>/SKILL.md`로 복사한다 (`version_sync.py` `bundle()`). 참조 문서 8개는 `sdd-develop/references/`로 복사 | `src/sdd_core/skills/` |
| Monitor | 로컬 대시보드. Claude Code 훅 이벤트와 Baseline, Git, 테스트 보고서를 읽기만 한다 | `monitor/` |
| Team, Sync | 중앙 서버(PM 화면)와 발행 CLI | `team/`, `sync/` |

**Core 실행 방식**: Claude가 스킬 지시를 읽고 Bash로 `python3 .specify/sdd-core <명령>`을 직접 실행한다. 훅처럼 강제되는 것이 아니라 **AI가 지시를 따를 때만** 실행된다. 스킬 없이 개발하면 Core는 동작하지 않는다.

**모듈 크기** (줄): 병렬 개발 `workspaces.py`+`concurrency.py` 1,086 / 설치·버전 1,137 / 검증 1,102 / 데이터 749 / 개발 흐름 721 / cli 543 / 생명주기·sync 351 / 분석 194 / Team 연동 150

## 2. 설치 (`python3 specthread install`)

질문 3개(앱 폴더, 에이전트, 개발 모드·Monitor) → 전용 Python 환경 → Spec Kit 1.4.0 연동 → sdd 스킬 설치 → `.specify/sdd-core` 런처 → 빈 Baseline(`verification.yaml`은 `unconfigured`) → 버전·구조 검사. 첫 설치에는 인터넷이 필요하다. 설치 완료는 분석 완료가 아니다.

constitution은 Spec Kit 기본 양식(빈 틀)으로만 존재한다. SpecThread는 constitution을 **읽기만 하고 작성하지 않는다** (`sdd-init.md` 11행, 55행).

## 3. `/sdd-init`: 기능 지도 만들기

| 단계 | 내용 |
|---|---|
| 0 | `preflight init`. 폴더를 보고 신규/기존을 스스로 판단, 애매할 때만 질문 |
| 1 | 신규: 질문을 하나씩(사용자, 흐름, 제약). 최소 목적이 잡히면 바로 초기 명세 작성. 기존: 코드·테스트·문서를 먼저 읽고 요약, 모호한 것만 질문 |
| 2 | `/speckit-specify` → 기능 후보로 나누기(나눌 때마다 양방향 대조) → `/speckit-clarify`. 기존 앱은 유효한 spec이 있으면 재사용, 없으면 **관찰한 사실로** specify. 관찰/승인 의도/추론 의도/빈틈 구분. 새 기능 추가, 코드 수정 금지 |
| 3 | 기능마다 `discovery-gate`: scope, boundaries, requirements, spec_quality, workflow(신규) 또는 current_behavior(기존). READY → `/speckit-plan` + `feature-register`(UUID). CONDITIONAL → 기록하고 다른 분석 계속. BLOCKED → 그 범위만 멈추고 사용자 결정 대기 |
| 4 | 테스트·빌드 명령을 찾아 `verification-policy`로 `verification.yaml`에 등록. 못 찾으면 지어내지 않고 unconfigured |
| 5 | project.md, decisions.md 기록 → features.yaml, source-map.yaml → `validate` → `analysis-record`(complete/partial) → `preflight develop` → "이 기능 개발할까요?" |

- READY가 될 때까지 반드시 반복하지 않는다. partial로 끝나도, 대상 기능이 READY이고 미분석 범위에 핵심 의존 위험이 없으면 개발할 수 있다.
- **tasks는 만들지 않는다.** init은 "무엇인가"(specify, clarify, plan)까지, tasks는 develop에서 요청마다 만든다.
- init은 개발 백로그가 아니라 **제품 기능의 지도**다. develop과는 호출이 독립적이지만, develop은 init이 만든 UUID, spec, plan, verification.yaml 없이는 시작할 수 없다.

## 4. `/sdd-develop`: 요청 하나 처리

작업(Work Item)은 **기능 단위가 아니라 요청 단위**다. 기능 1개에 작업 여러 개가 쌓이고, 작업 1개가 기능 여러 개에 걸칠 수 있다(`declared_features`, `actual_features`). 요청은 `/sdd-develop` 뒤의 프롬프트나 개발 제안에 대한 동의이며, Claude가 정리한 `objective`로 저장된다.

| 단계 | 누가 | 내용 | 바뀌는 파일 |
|---|---|---|---|
| 0 | Claude | features.yaml, source-map으로 대상 기능 찾기. 새 기능이면 Discovery부터 | - |
| 1 | Core | `develop-enter`: 기능 READY·의존 위험 확인, 담당자, Work Item 생성 | work-items.yaml |
| 2 | Claude | 위험도 분류(Lightweight/Standard/Strict), 영향 분석, 필요 시 spec 개정·plan, **tasks 생성이나 갱신** | tasks.md (spec, plan) |
| 3 | Claude | `/speckit-implement`, 테스트 작성(L1~L4 중 충분한 조합), tasks 체크 | 코드, 테스트, tasks.md |
| 4 | Core | `develop-run`: 검사 목록 합성(공통+기능+추가, 등급별) → 승인 필요 판단 → 테스트 직접 실행 → 해시·증거 기록 → completed / repair / user_approval | work-items.yaml, source-map.yaml |
| 5 | Claude | 결과 보고, 다음 작업 제안. 커밋은 사용자 | - |

- 실제로는 Core가 boundary(다음 할 일)를 알려주고 Claude가 그 일만 한 뒤 다시 제출하는 왕복 구조다. 알고 있는 결과는 한 번에 묶어 제출한다.
- 승인 필요: Strict 지정·상향, 범위 확대, 필수 검사 변경. 승인해도 통과 불가: 핵심 UNKNOWN·CONFLICT, 필수 검사 누락, 가짜 증거.
- 완료 후 코드를 또 고치면 새 요청. failed는 새 작업으로 재시도, completed는 다시 열지 않는다.
- 커밋 시 코드와 함께 `specs/`, `.specify/baseline/` 변경도 커밋한다.

## 5. `/sdd-sync`: 외부 변경 정합화

SpecThread를 거치지 않고 바뀐 코드(직접 수정, 스킬 없이 수정, 다른 브랜치 병합)에 맞춰 **문서와 Baseline을 정리**한다. **코드는 고치지 않는다.**

조사(읽기 전용, 비교 기준 커밋 확인, source-map으로 기능 찾기) → 제안(코드가 맞으면 문서 개정, 코드가 틀리면 sync가 아니라 develop으로) → `reconcile` 미리보기·승인 해시 → 적용(쓸 수 있는 파일: `specs/` 아래 Markdown, project·architecture·decisions·source-map) → 검사·완료(`kind: reconciliation` Work Item). 외부 변경을 상시 감시하지 않아 사용자가 기억해서 실행해야 한다. 실제 에이전트로 확인되지 않았다(ST-O9).

## 6. 모니터링과 발행

- **Monitor** (`./monitor` + 다른 터미널에서 `claude`): 설치된 Claude Code 훅이 이벤트를 보내고, 대시보드가 태스크·Work Item·Gate·테스트 지표와 세션 상태를 보여준다. 로컬 전용. SpecThread에서 **진짜 자동인 유일한 부분**이다.
- **Team**: PM이 서버를 설치·실행. 개발자는 `./specthread connect`(앱당 1번), `./specthread publish`(수동). 완료 작업, 기능, 결정(D-xxx), FR 항목, 검증 상태를 보낸다. 코드, 출력 원문, 대화는 보내지 않는다. 프로젝트당 Publisher 1명.
- **publish 스킬**(`sync/skills/specthread-publish/`)은 선택. 사용자가 직접 복사해야 하고, `./specthread publish`를 한 번 실행할 뿐이다. 자동·예약 발행 금지.
- PM은 **발행된 완료 작업만** 본다. 진행 중이거나 막힌 작업은 보이지 않는다.

## 7. 하네스 관점의 빈자리

| 빈자리 | 관련 기능 |
|---|---|
| constitution을 작성하지 않음, 공통 규격 없음 | A-1, B-1, C-1 |
| 개발 산출물 양식 없음 (에러·로그·API 설계, API 명세, 인수인계) | A-2, A-11, C-4 |
| Core는 AI가 불러야만 동작 | B-4~B-9 (훅) |
| 작은 작업도 Spec Kit 단계를 거침 | B-3, C-5 |
| 외부 변경을 사용자가 기억해야 함 | B-8, C-12 |
| 다인 협업 정보 없음 (충돌 예측, 담당 영역) | A-7~A-9, C-6, C-9 |
| PM이 진행 중 상황을 못 봄, 발행이 수동 | C-14, C-17 |
| 설치에 인터넷 필요 | D-5 |
| Claude Code 실제 종단 검증 없음 (ST-O1) | D-6 |
