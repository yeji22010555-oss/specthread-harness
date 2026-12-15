# C-1 sdd-init 규격 확인과 보고 설계

> 상태: **설계 중** (2026-12-11 시작, 2026-12-15 방향 변경: 규격은 PM이 PM용 스킬로 미리 세팅, sdd-init은 확인과 보고만). 사용자가 답한 결정만 적는다. 미정은 미정으로 둔다.
> 관련: `05-공통규격-3계층-설계.md`, `02-기능목록.md` C-1

## 0. 현재 C-1 (2026-12-15 기준, 8절이 변경안. 설계 완료)

규격은 PM이 `/sdd-standards`(B-14)로 미리 세팅하고, 개발자의 `specthread install`이 받아 Core가 constitution.md로 합친다. **sdd-init은 규격을 쓰지 않는다.** C-1이 하는 일은 셋이다.

| 시점 | 하는 일 | 근거 결정 |
|---|---|---|
| 시작 (preflight) | Core가 규격이 세팅됐는지 확인한다 (회사·프로젝트 규격 파일 + constitution.md + `spec-thread.json` 지문). 없으면 멈추고 "PM에게 규격 세팅을 요청하라"고 안내 | 4절 |
| 시작 (preflight) | `source.yaml` 태그와 설치된 태그가 다르면 `specthread update`를 하라고 알린다 (멈추지 않음) | `07` 25번 |
| 분석 중 (기존 앱) | 코드 규약과 기존 constitution 내용이 회사·프로젝트 규칙과 다른 점을 규칙 ID와 함께 Baseline `project.md`의 미확인 사항에 기록한다. 규격은 고치지 않는다 | 4절 |
| 항상 | `/speckit-constitution`은 부르지 않는다. 모든 Core 명령에서 규격과 constitution.md를 검사하고, 바뀌었으면 멈추고 `specthread update`로 복구하라고 안내한다 | 3절 5·9번, `03` 21번 |

> **읽을 때 주의 (2026-12-15 점검 추가)**: 1절부터는 3계층·sdd-init 작성 시절의 기록이다. `client.md`, 임시 고객사 규격, `provisional_client`, sdd-init의 `standards-policy` 호출은 현재 설계가 아니다. 현재 C-1은 0절, 규격 작성은 `07`(B-14)을 따른다.

## 1. 현재 SpecThread 동작

- sdd-init 지시서는 "constitution을 읽는다"뿐이고 쓰는 단계가 없다 (`../spec-thread/src/sdd_core/skills/sdd-init.md`).
- SpecThread는 `/speckit-constitution`을 부르지 않는다. `specify init`이 만든 빈 기본 양식이 그대로 남는다.
- Core는 constitution 파일이 바뀌었는지 감시만 한다 (`development.py` 77행, `reconciliation.py` 106행).

## 2. C-1이 하는 일

constitution.md는 3계층을 합친 결과물이다. 회사 규격은 설치 때 들어오므로, sdd-init은 **프로젝트 규격**과 (고객사 규격이 없을 때) **임시 고객사 규격**만 쓰고, Core에게 합치게 한다.

## 3. 결정

| # | 안건 | 결정 | 날짜 |
|---|---|---|---|
| 1 | C-1의 범위 | **규격만** 다룬다: 기술 스택, 고유 원칙, 예외, (고객사 규격이 없으면) 고객사 항목. 역할·담당 영역·환경·Git 훅 등 co-std kickoff의 나머지는 다른 기능에서 | 2026-12-11 |
| 2 | 고객사 규격이 없을 때 | sdd-init이 묻거나 코드에서 찾은 고객사 항목으로 **임시 client.md를 만든다**. "임시"로 표시하고, 진짜 고객사 규격이 오면 교체한다 | 2026-12-11 |
| 3 | 승인 | 프로젝트 규격 작성·개정은 개발자가 승인 해시로 승인한다 (3계층 결정에서 따라옴) | 2026-12-11 |
| 4 | 작성 시점 | **정보수집 후, 첫 plan 전.** 정보수집(신규는 질문, 기존은 코드 관찰) 중에 기술 스택·규약도 파악하고, Discovery Gate READY 후 첫 plan을 만들기 직전에 project.md(와 임시 client.md)를 쓰고 Core가 합친다 | 2026-12-11 |
| 6 | 기존 규약이 회사·고객사 규칙과 다를 때 | 다른 점을 규칙 ID와 함께 **예외 후보로 보여주고**, 개발자가 고른 것만 예외 표에 넣어 승인 해시로 확정한다 | 2026-12-11 |
| 7 | 이미 내용이 있는 constitution.md | 회사·고객사 규칙과 겹치지 않는 내용은 **프로젝트 규칙으로 옮기고**, 다른 것은 예외 후보로 제안해 승인 후 합친다. 원본은 백업한다 | 2026-12-11 |
| 8 | Core 명령 형태 | **미리보기 → 승인 해시 → 적용** (SpecThread verification-policy와 같은 방식). Claude가 내용을 --stdin으로 넘기면 Core가 미리보기와 해시를 돌려주고, 승인 후 --confirm HASH로 파일을 쓰고 합친다 | 2026-12-11 |
| 9 | 바뀐 규격·constitution 발견 시점 | **모든 Core 명령에서 검사한다** (SpecThread 방식). Core의 `require_project()` 검사에 회사·고객사 규격 원본과 constitution.md를 추가한다. 바뀌어 있으면 멈추고, constitution.md는 원본에서 다시 합치라고 안내한다 | 2026-12-11 |
| 10 | Core 명령 이름 | **`standards-policy`** (verification-policy와 같은 모양) | 2026-12-11 |
| 11 | 다시 합치기 | **같은 명령의 옵션**으로 한다. 원본이 그대로라 승인 없이 다시 합치고, 덮어쓰인 파일은 백업한다 | 2026-12-11 |
| 12 | 지문 기록 위치 | **`.specify/spec-thread.json`** (SpecThread가 Core 실행 파일 지문을 기록하는 곳) | 2026-12-11 |
| 13 | 임시 client.md 수정 | 진짜 고객사 규격이 오기 전까지는 **프로젝트 규격처럼 승인 해시로 수정 가능**. 진짜가 오면 보호 대상 | 2026-12-11 |
| 14 | 입력 형식 | **JSON 항목** (SpecThread 방식). Core가 규칙 형식의 Markdown으로 쓴다 | 2026-12-11 |
| 15 | 백업 위치 | **`.specify/standards/backup/`** | 2026-12-11 |
| 5 | `/speckit-constitution` | **부르지 않는다** (SpecThread 방식). 개발자가 직접 불러 덮어쓴 것을 발견하면 Core가 원본에서 다시 합치라고 안내한다 | 2026-12-11 |

## 4. 2026-12-15 방향 변경

**결정** (사용자)
- 규칙(3계층 규격)은 전부 **PM 담당**이고 개발 시작 전에 **미리 세팅**된다. 개발자와 sdd-init은 규격을 쓰지 않는다
- PM은 **PM용 스킬**로 규격을 세팅한다 (Claude와 대화하며 초안을 만들고 PM이 확인)
- 개발자가 sdd-init을 시작했는데 규격이 없으면 **멈추고 PM에게 요청하라고 안내**한다
- 기존 앱의 코드 규약이 규격과 다르거나 이미 내용이 있는 constitution.md가 있으면 sdd-init은 **목록으로 보고**한다. 규격은 고치지 않고, PM이 보고 예외를 정한다
- 3계층 규격에는 승인 해시를 쓰지 않는다

**3절 결정의 상태**

| 3절 # | 내용 | 상태 |
|---|---|---|
| 1 | 범위는 규격만 | 유지 |
| 2 | 고객사 규격이 없으면 sdd-init이 임시 client.md 생성 | **폐기** (PM이 미리 세팅) |
| 3 | 승인 해시로 승인 | **폐기** |
| 4 | 정보수집 후·첫 plan 전에 sdd-init이 작성 | **폐기** (sdd-init은 쓰지 않음) |
| 5 | `/speckit-constitution`은 부르지 않음 | 유지 |
| 6 | 다른 규약은 예외 후보로 보여주고 승인 | **대체**: 목록으로 보고, PM이 결정 |
| 7 | 기존 constitution은 project.md로 옮김 | **대체**: 목록으로 보고 |
| 8 | 미리보기 → 승인 해시 → 적용 | **폐기** |
| 9 | 모든 Core 명령에서 규격·constitution 검사 | 유지 |
| 10, 11, 13, 14 | standards-policy 이름, 다시 합치기 옵션, 임시 client.md 수정, JSON 입력 | **폐기** (PM용 스킬 설계 때 다시) |
| 12 | 지문은 `spec-thread.json` | 유지 |
| 15 | 백업은 `.specify/standards/backup/` | 유지 (PM용 스킬이 기존 constitution을 덮어쓸 때) |

6절 변경안은 폐기된 결정을 바탕으로 한 것이라 **다시 쓴다**.

**PM용 스킬 결정** (2026-12-15)
- **별도 기능 B-14**로 둔다. C-1은 sdd-init이 규격을 확인하고 보고하는 것만 다룬다
- 이름은 **`/sdd-standards`**
- 회사 규격은 **배포본을 그대로 넣기만** 한다. PM이 쓰는 것은 고객사·프로젝트 규격
- PM은 **별도 작업 폴더**에서 실행해 규격 묶음을 만들고, 개발자는 `specthread install` 때 받는다

**2026-12-15 2계층 변경 반영**: "세팅됨" 판단은 **회사·프로젝트 규격 파일 2개 + constitution.md + `spec-thread.json` 지문**으로 읽는다. 차이 보고의 "회사·고객사 규칙"은 "회사·프로젝트 규칙"으로 읽는다. 위 표의 고객사 관련 항목(2, 13 등)은 이미 폐기됐다.

**C-1 추가 결정** (2026-12-15)
- sdd-init의 차이 보고는 **Baseline `project.md`의 미확인 사항**에 기록한다 (SpecThread가 분석에서 확인 못 한 것을 적는 곳)
- "세팅됨" 판단: 회사·고객사·프로젝트 규격 파일과 constitution.md가 있고 `spec-thread.json`에 지문이 기록돼 있으면 세팅된 것. **Core가 preflight에서 판단**한다

**새로 정할 것**
- `/sdd-standards`의 흐름 (B-14 설계 문서에서)
- C-1 변경안 다시 작성

## 5. 설명 정정 (2026-12-11)

앞선 질문에서 "SpecThread는 스킬 지문을 update 때만 대조하고 평소에는 검사하지 않는다"고 설명했다. **틀렸다.**
실제로 Core의 `require_project()` → `require_skills()`(`version_sync.py` 249~260, 317~324행)는 설치된 스킬, 스킬 참조 파일, Core 실행 파일의 내용을 원본과 비교하고, 다르면 멈춘다. 이 검사는 preflight를 포함해 **거의 모든 Core 명령**에서 실행된다(`cli.py`에서 27곳 호출).
그래서 이 설명을 근거로 한 3계층 결정 16번(보호 시점 "update 때만")도 다시 정해야 한다.

## 6. 변경안 (폐기, 2026-12-15 방향 변경 전 기록)

> 결정(3절)에서 바로 따라 나오지 않는 세부 사항은 **[제안]**으로 표시했다. 사용자 확인 전에는 확정이 아니다. 목록은 7절.

### 6.1 앱 프로젝트의 파일

```text
.specify/
├── standards/
│   ├── company.md        회사 규격 (설치 때 들어옴, 보호)          [제안] 파일 이름
│   ├── client.md         고객사 규격 (보호) 또는 임시 고객사 규격(승인으로 수정 가능)
│   ├── project.md        프로젝트 규격 (승인으로 수정 가능)
│   └── backup/           덮어쓰기 전 constitution.md 백업
├── memory/constitution.md   Core가 합친 결과 (직접 수정 금지)
└── spec-thread.json         기존 프로젝트 기록 + 규격 지문 추가
```

### 6.2 Core: `standards-policy` 명령

| 사용 | 동작 |
|---|---|
| `standards-policy --stdin` | 입력 JSON을 검사하고, 쓰게 될 project.md(와 임시 client.md), 합친 constitution.md, 백업할 파일을 **미리보기**로 보여주고 `approval_hash`를 돌려준다. 파일은 바꾸지 않는다 |
| `standards-policy --stdin --confirm HASH` | 미리보기와 같은 입력이면 적용: ① 기존 constitution.md가 합친 결과와 다르면 `backup/`에 백업 ② project.md(와 임시 client.md) 작성 ③ constitution.md 합치기 ④ 지문을 `spec-thread.json`에 기록 |
| `standards-policy --rebuild` [제안] 옵션 이름 | 원본에서 constitution.md만 다시 합친다. 원본이 그대로이므로 승인 없음. 덮어쓰인 constitution.md는 `backup/`에 백업 |

입력 JSON [제안] 필드 이름:

```json
{
  "schema_version": 1,
  "tech_stack": ["Python 3.12", "FastAPI", "PostgreSQL 16"],
  "principles": ["사내망 전용, 외부 API 호출 금지"],
  "exceptions": [
    {"rule": "CO-STR-01", "detail": "기존 모듈은 service 레이어 없이 router→repository", "reason": "기존 구조"}
  ],
  "provisional_client": {
    "error_format": "...", "log_format": "...", "api_path_rules": "...",
    "auth_method": "...", "security_audit": "..."
  },
  "legacy_constitution": "옮겨 온 기존 constitution 내용이 있으면 그 출처 경로"
}
```

- `provisional_client`는 진짜 client.md가 없을 때만 받는다. 진짜가 있으면 거부한다.
- `exceptions[].rule`은 company.md·client.md에 실제로 있는 규칙 ID여야 한다 (Core가 검사).
- Core는 규칙 ID(`PJ-TEC-01` 등)를 번호 순서대로 붙여 Markdown으로 쓴다.

### 6.3 Core: 검사 추가 (`require_project`)

SpecThread가 스킬을 검사하는 `require_project()`(`version_sync.py` 317행)에 아래를 추가한다. 거의 모든 Core 명령에서 실행된다.

| 파일 | 검사 | 다를 때 |
|---|---|---|
| company.md | `spec-thread.json`의 지문과 비교 | 멈춤. "회사 규격이 바뀌었습니다. update로 복구" |
| client.md (진짜) | 같음 | 멈춤. "고객사 규격이 바뀌었습니다" |
| constitution.md | 원본을 합친 결과와 비교 | 멈춤. "`standards-policy --rebuild`로 다시 합치세요" |
| project.md, 임시 client.md | **미정** (7절 6번) | |

규격이 아직 없는 프로젝트(설치 직후, sdd-init 전)에서는 constitution.md 검사를 하지 않는다 [제안]. sdd-init이 규격을 쓰기 전에도 정보수집 명령은 돌아야 하기 때문이다.

### 6.4 sdd-init 지시서 추가 문단

SpecThread 스킬 원문이 영어이므로 같은 언어로 쓴다. "Completion and resumption" 앞, Discovery Gate READY 뒤에 넣는다 [제안] 위치.

```markdown
## Project standards

During intake, also learn the project's tech stack and conventions: ask for Greenfield; for Brownfield observe code, configuration and existing documents. Never invent conventions.

Before the first official `plan`, write the project standards with `python3 .specify/sdd-core standards-policy --stdin`:
- Read `.specify/standards/company.md` and, if present, `client.md`.
- If no client standard exists, collect its items (error response format, log format, API path rules, auth method, security/audit requirements) the same way and send them as `provisional_client`.
- For Brownfield, compare observed conventions with company/client rules. Show each difference with its rule ID as an exception candidate; include only those the user chooses in `exceptions`.
- If `.specify/memory/constitution.md` already has content that Core did not assemble, move its project-specific content into `principles` and propose conflicting parts as exception candidates. Core backs up the original.
- Present the preview and wait for explicit approval before passing its hash to `--confirm`.

Never invoke the official `constitution` skill. If Core reports that constitution.md differs from its sources, run `standards-policy --rebuild`.
```

### 6.5 테스트 (Core 테스트에 추가)

- 미리보기는 파일을 바꾸지 않는다 / 다른 입력으로 `--confirm`하면 거부
- 적용하면 project.md, constitution.md, 지문이 생긴다 / 기존 constitution.md가 있으면 백업된다
- 진짜 client.md가 있을 때 `provisional_client`를 거부
- 없는 규칙 ID로 예외를 넣으면 거부
- company.md를 고치면 Core 명령이 멈춘다 / constitution.md를 고치면 멈추고 `--rebuild`로 복구된다
- 사내망: 외부 네트워크 없이 동작

## 7. 확인이 필요한 [제안] 목록 (폐기, 6절과 함께)

| # | 내용 | 제안 |
|---|---|---|
| 1 | 원본 파일 이름 | `company.md`, `client.md`, `project.md` |
| 2 | 다시 합치기 옵션 이름 | `--rebuild` |
| 3 | 입력 JSON 필드 이름 | 6.2의 예시 |
| 4 | 규격이 아직 없을 때 검사 | sdd-init 전에는 constitution.md 검사를 건너뜀 |
| 5 | sdd-init 지시서에 넣을 위치 | Discovery Gate 뒤, "Completion and resumption" 앞 |
| 6 | **project.md·임시 client.md를 Core 없이 직접 고친 경우** | 승인 해시로만 고치기로 했으므로 잡아야 하는지. 잡는다면 다른 파일처럼 지문 비교로 멈출지, 경고만 할지 |
| 7 | 합친 constitution.md 모양 | 회사 → 고객사 → 프로젝트 순서로 이어 붙이고 맨 위에 "자동 생성, 직접 수정 금지"와 각 원본의 지문을 적는다 |

## 8. 변경안 (2026-12-15)

> 0절의 결정만으로 썼다. 결정에서 바로 나오지 않는 세부 사항은 **[제안]**으로 표시하고 9절에 모았다.
> 구현은 `../spec-thread/`에 한다. 이 폴더에서는 변경안만 적는다 (CLAUDE.md 작업 규칙 3).

### 8.1 Core: preflight에 "규격 세팅" 확인 추가

위치: `cli.py`의 `preflight` 처리(511행 부근). `init`과 `develop` 둘 다 적용한다 [제안] (develop에서도 규격 없이 개발하지 않게).

| 확인 | 결과 |
|---|---|
| `.specify/standards/`에 회사 규격·프로젝트 규격 파일이 있다 | 없으면 **BLOCKED** |
| `.specify/memory/constitution.md`가 있다 | 없으면 **BLOCKED** |
| `spec-thread.json`에 세 파일의 지문이 기록돼 있다 | 없으면 **BLOCKED** |
| `source.yaml`의 태그 = `spec-thread.json`에 기록된 설치 태그 | 다르면 **PASS + 알림** (`notice` 필드) |

BLOCKED 안내문 [제안]: "규격이 세팅되지 않았습니다. PM에게 규격 세팅(/sdd-standards)과 source.yaml 배포를 요청한 뒤 specthread install을 실행하세요."
알림문 [제안]: "PM이 새 규격(태그 X)을 배포했습니다. 지금 설치된 규격은 태그 Y입니다. specthread update를 실행하세요."

### 8.2 Core: 모든 명령에서 규격 검사 (`require_project`)

위치: `version_sync.py`의 `require_project()`(317행), 기존 `require_skills()` 호출 옆.
- 회사 규격, 프로젝트 규격, constitution.md의 내용을 `spec-thread.json`의 지문과 비교한다. 다르면 멈춘다.
- 안내문: "규격은 PM이 규격 저장소에서 고칩니다. specthread update로 복구하세요." (`03` 21번 문구)
- 규격이 아직 세팅되지 않은 프로젝트(지문 기록 없음)는 이 검사를 건너뛰고, 8.1의 preflight가 막는다 [제안]. 그래야 `install` 직후의 명령이나 진단 명령이 멈추지 않는다.

> 이 부분은 C-2(보호)와 겹친다. C-2 설계 때 지문 기록 형식과 함께 확정한다.

### 8.3 sdd-init 지시서

SpecThread 스킬 원문이 영어이므로 같은 언어로 쓴다.

**바꿀 문장** (현재 "Run only on explicit user request…" 문단):
`Verify the official Spec Kit integration, read the constitution and inspect existing official artifacts.`
→ `Verify the official Spec Kit integration, read the constitution assembled from the project standards and inspect existing official artifacts.`

**추가할 절** ("Guided intake" 앞 [제안] 위치):

```markdown
## Project standards

The PM sets the project standards before development; this skill never writes them. If preflight reports that standards are not set, stop and tell the user to ask the PM to run /sdd-standards and publish source.yaml, then run specthread install. If preflight reports a newer standards tag in source.yaml, tell the user to run specthread update before continuing.

Never invoke the official constitution skill and never edit `.specify/standards/` or `.specify/memory/constitution.md`. If Core reports that they changed, tell the user to restore them with specthread update.

For Brownfield, compare the observed code conventions and any earlier constitution content (backed up under `.specify/standards/backup/`) with the company and project rules. Record each difference with its rule ID under the unresolved items of `.specify/baseline/project.md`, so the PM can decide exceptions. Do not treat a difference as approved or change the standards.
```

### 8.4 Baseline `project.md`의 기록 모양 [제안]

```markdown
## 미확인 사항

### 규격 차이 (PM 확인 필요)
- **CO-STR-01**: `services/order/`는 router가 repository를 직접 호출한다. 근거: `services/order/router.py`
- **PJ-ERR-01**: 기존 에러 응답에 `request_id`가 없다. 근거: `services/auth/errors.py`
- **(기존 constitution)**: "응답 시간 200ms 이하" — 프로젝트 규격에 없음. 근거: `.specify/standards/backup/constitution-20261215-1030.md`
```

### 8.5 다른 기능에 넘기는 것

| 내용 | 넘기는 곳 |
|---|---|
| install 때 기존 constitution.md를 `backup/`에 백업하고 합치기 | D-2 (설치기 통합) |
| `spec-thread.json`의 지문·설치 태그 기록 형식 | C-2, D-2 |
| update가 `source.yaml` 태그를 받아 다시 합치고 지문 갱신 | D-1 |

### 8.6 테스트

- 규격 파일·constitution.md·지문 중 하나라도 없으면 `preflight init`과 `preflight develop`이 BLOCKED
- `source.yaml` 태그가 설치 태그와 다르면 PASS와 알림
- 규격이나 constitution.md를 고치면 Core 명령이 멈추고 update 안내
- 규격이 세팅되기 전에는 `require_project`의 규격 검사가 실행되지 않음
- 네트워크 없이 동작

## 9. [제안] 확인 결과 (2026-12-15)

사용자가 6개 모두 제안대로 확정했다. 8절의 [제안] 표시는 확정된 것으로 읽는다.

| # | 내용 | 확정 |
|---|---|---|
| 1 | preflight 확인 범위 | `init`과 `develop` 둘 다 |
| 2 | 안내문·알림문 문구 | 8.1의 문구 |
| 3 | 세팅 전 `require_project` | 규격 검사를 건너뛰고 preflight가 막음 |
| 4 | sdd-init 지시서에 넣을 위치 | "Guided intake" 앞 |
| 5 | Baseline `project.md` 기록 모양 | 8.4 ("미확인 사항 > 규격 차이" 아래 규칙 ID별 한 줄 + 근거) |
| 6 | 규격 파일 이름 | `company-standard.md`, `project-standard.md` (Baseline `project.md`와 헷갈리지 않게) |
