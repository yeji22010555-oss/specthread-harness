# C-1 sdd-init 규격 확인과 보고 설계

> 현재 버전: 2026-12-15. 상태: **설계 완료.**
> 관련: `05`(규격), `07`(B-14 `/sdd-standards`), `08`(C-2 보호), `09`(설치·업데이트), `02` C-1
> 3계층·sdd-init이 규격을 쓰던 시절의 설계는 [`archive/06-C1-이전설계.md`](archive/06-C1-이전설계.md)로 옮겼다.

## 1. 현재 SpecThread 동작

- sdd-init 지시서는 "constitution을 읽는다"뿐이고 쓰는 단계가 없다 (`../spec-thread/src/sdd_core/skills/sdd-init.md`).
- SpecThread는 `/speckit-constitution`을 부르지 않는다. `specify init`이 만든 빈 기본 양식이 그대로 남는다.
- Core는 constitution 파일이 바뀌었는지 감시만 한다 (`development.py` 77행, `reconciliation.py` 106행).

## 2. C-1이 하는 일 (결정)

규격은 PM이 `/sdd-standards`(B-14)로 미리 세팅하고, 개발자의 `specthread install`이 받아 Core가 constitution.md로 합친다. **sdd-init은 규격을 쓰지 않는다.** C-1이 하는 일은 셋이다.

| 시점 | 하는 일 | 근거 |
|---|---|---|
| 시작 (preflight) | Core가 규격이 세팅됐는지 확인한다 (회사·프로젝트 규격 파일 + constitution.md + `spec-thread.json` 지문). 없으면 멈추고 "PM에게 규격 세팅을 요청하라"고 안내 | 2026-12-15 방향 변경 |
| 시작 (preflight) | `source.yaml` 태그와 설치된 태그가 다르면 `specthread update`를 하라고 알린다 (멈추지 않음) | `07` 25번 |
| 분석 중 (기존 앱) | 코드 규약과 기존 constitution 내용이 회사·프로젝트 규칙과 다른 점을 규칙 ID와 함께 Baseline `project.md`의 미확인 사항에 기록한다. 규격은 고치지 않는다 | 2026-12-15 방향 변경 |
| 항상 | `/speckit-constitution`은 부르지 않는다. 모든 Core 명령에서 규격과 constitution.md를 검사하고, 바뀌었으면 멈추고 `specthread update`로 복구하라고 안내한다 | `03` 21번 |


### 세부 확정

3절 세부 사항 6개는 사용자가 2026-12-15에 확정했다.

| # | 내용 | 확정 |
|---|---|---|
| 1 | preflight 확인 범위 | `init`과 `develop` 둘 다 |
| 2 | 안내문·알림문 문구 | 3.1의 문구 |
| 3 | 세팅 전 `require_project` | 규격 검사를 건너뛰고 preflight가 막음 |
| 4 | sdd-init 지시서에 넣을 위치 | "Guided intake" 앞 |
| 5 | Baseline `project.md` 기록 모양 | 3.4 ("미확인 사항 > 규격 차이" 아래 규칙 ID별 한 줄 + 근거) |
| 6 | 규격 파일 이름 | `company-standard.md`, `project-standard.md` (Baseline `project.md`와 헷갈리지 않게) |

## 3. 변경안

> 구현은 `../spec-thread/`에 한다. 이 폴더에서는 변경안만 적는다 (CLAUDE.md 작업 규칙 3).

### 3.1 Core: preflight에 "규격 세팅" 확인 추가

위치: `cli.py`의 `preflight` 처리(511행 부근). `init`과 `develop` 둘 다 적용한다 (develop에서도 규격 없이 개발하지 않게).

| 확인 | 결과 |
|---|---|
| `.specify/standards/`에 회사 규격·프로젝트 규격 파일이 있다 | 없으면 **BLOCKED** |
| `.specify/memory/constitution.md`가 있다 | 없으면 **BLOCKED** |
| `spec-thread.json`에 세 파일의 지문이 기록돼 있다 | 없으면 **BLOCKED** |
| `source.yaml`의 태그 = `spec-thread.json`에 기록된 설치 태그 | 다르면 **PASS + 알림** (`notice` 필드) |

BLOCKED 안내문: "규격이 세팅되지 않았습니다. PM에게 규격 세팅(/sdd-standards)과 source.yaml 배포를 요청한 뒤 specthread install을 실행하세요."
알림문: "PM이 새 규격(태그 X)을 배포했습니다. 지금 설치된 규격은 태그 Y입니다. specthread update를 실행하세요."

### 3.2 Core: 모든 명령에서 규격 검사 (`require_project`)

위치: `version_sync.py`의 `require_project()`(317행), 기존 `require_skills()` 호출 옆.
- 회사 규격, 프로젝트 규격, constitution.md의 내용을 `spec-thread.json`의 지문과 비교한다. 다르면 멈춘다.
- 안내문: "규격은 PM이 규격 저장소에서 고칩니다. specthread update로 복구하세요." (`03` 21번 문구)
- 규격이 아직 세팅되지 않은 프로젝트(지문 기록 없음)는 이 검사를 건너뛰고, 8.1의 preflight가 막는다. 그래야 `install` 직후의 명령이나 진단 명령이 멈추지 않는다.

> 이 부분은 C-2(보호)와 겹친다. C-2 설계 때 지문 기록 형식과 함께 확정한다.

### 3.3 sdd-init 지시서

SpecThread 스킬 원문이 영어이므로 같은 언어로 쓴다.

**바꿀 문장** (현재 "Run only on explicit user request…" 문단):
`Verify the official Spec Kit integration, read the constitution and inspect existing official artifacts.`
→ `Verify the official Spec Kit integration, read the constitution assembled from the project standards and inspect existing official artifacts.`

**추가할 절** ("Guided intake" 앞 위치):

```markdown
## Project standards

The PM sets the project standards before development; this skill never writes them. If preflight reports that standards are not set, stop and tell the user to ask the PM to run /sdd-standards and publish source.yaml, then run specthread install. If preflight reports a newer standards tag in source.yaml, tell the user to run specthread update before continuing.

Never invoke the official constitution skill and never edit `.specify/standards/` or `.specify/memory/constitution.md`. If Core reports that they changed, tell the user to restore them with specthread update.

For Brownfield, compare the observed code conventions and any earlier constitution content (backed up under `.specify/standards/backup/`) with the company and project rules. Record each difference with its rule ID under the unresolved items of `.specify/baseline/project.md`, so the PM can decide exceptions. Do not treat a difference as approved or change the standards.
```

### 3.4 Baseline `project.md`의 기록 모양

```markdown
## 미확인 사항

### 규격 차이 (PM 확인 필요)
- **CO-STR-01**: `services/order/`는 router가 repository를 직접 호출한다. 근거: `services/order/router.py`
- **PJ-ERR-01**: 기존 에러 응답에 `request_id`가 없다. 근거: `services/auth/errors.py`
- **(기존 constitution)**: "응답 시간 200ms 이하" — 프로젝트 규격에 없음. 근거: `.specify/standards/backup/constitution-20261215-1030.md`
```

### 3.5 다른 기능에 넘기는 것

| 내용 | 넘기는 곳 |
|---|---|
| install 때 기존 constitution.md를 `backup/`에 백업하고 합치기 | D-2 (설치기 통합) |
| `spec-thread.json`의 지문·설치 태그 기록 형식 | C-2, D-2 |
| update가 `source.yaml` 태그를 받아 다시 합치고 지문 갱신 | D-1 |

### 3.6 테스트

- 규격 파일·constitution.md·지문 중 하나라도 없으면 `preflight init`과 `preflight develop`이 BLOCKED
- `source.yaml` 태그가 설치 태그와 다르면 PASS와 알림
- 규격이나 constitution.md를 고치면 Core 명령이 멈추고 update 안내
- 규격이 세팅되기 전에는 `require_project`의 규격 검사가 실행되지 않음
- 네트워크 없이 동작

---

## 변경 이력

| 날짜 | 바뀐 것 |
|---|---|
| 2026-12-11 | 설계 시작. sdd-init이 정보수집 후 프로젝트 규격(과 고객사 규격이 없으면 임시 client.md)을 작성하는 방식. Core `standards-policy` 명령 |
| 2026-12-11 | 보호 시점 설명 정정 후 "모든 Core 명령에서 검사"로 다시 결정 |
| 2026-12-15 | 방향 변경: 규격은 PM이 `/sdd-standards`로 미리 세팅, sdd-init은 확인과 보고만. 이전 변경안 폐기 |
| 2026-12-15 | 2계층 반영, 세부 6개 확정 → 설계 완료 |
| 2026-12-15 | 현재 버전으로 다시 씀. 이전 설계(구 2~7절)는 `archive/06-C1-이전설계.md`로 |
