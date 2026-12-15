# A-3~A-5 Git 훅 설계

> 현재 버전: 2026-12-15. 상태: **설계 완료.** 2차의 팀 협업 훅(B-8, B-9, radar)은 `15`에서 같은 훅 파일에 더했다.
> 원본: co-std `co-std-ext/scripts/bash/githooks/`, `install-githooks.sh`, `co-std-common.sh` 84-88행(커밋 메시지 형식). SpecThread에는 Git 훅이 없다.
> 관련: 회사 규격 CO-GIT, `08`(C-2 보호: Git 훅 포함), `09`(D-2 설치: 훅은 이 설계 때 더함)

## 0. 훅의 원칙 (사용자 결정)

**Core가 이미 하는 검사는 훅에 다시 넣지 않는다.** Core가 그 역할을 하고 있으면 Core 그대로 간다. 훅은 Core가 하지 않는 검사만 맡는다. 9·10번(린트·테스트, 보호 파일)이 이 원칙으로 정해졌다.

| 검사 | Core가 하는가 | 훅 |
|---|---|---|
| 린트·테스트 | 한다 (verification.yaml command Gate) | 넣지 않음 (9번) |
| 보호 파일 | 한다 (C-2, 모든 Core 명령) | 넣지 않음 (10번) |
| 규격 위반 | 한다 (B-2 review Gate) | 넣지 않음 |
| 커밋 메시지 형식 | 하지 않음 | 훅 (A-3, Core 명령 호출) |
| main 직접 커밋 | 하지 않음 | 훅 (A-4) |
| 비밀값 | 하지 않음 (`src/sdd_core`에 비밀값 검사 없음) | 훅 (A-5, 11번) |

### 0.1 Core와 훅의 역할

"Core"는 두 가지 뜻으로 쓰였다.
- **Core 코드**: 검사 로직이 들어 있는 곳 (`sdd-core`). 훅도 실제 검사는 Core 코드를 부른다 (2번).
- **Core 흐름**: SpecThread로 작업할 때(sdd-develop 등) Core가 실행되는 시점.

나누는 기준은 **언제 실행되는가**다.
- **Core 흐름**: SpecThread로 작업할 때만 돈다. 그 안에서 할 수 있는 검사는 여기서 한다.
- **Git 훅**: 누가 어떻게 커밋·병합하든 돈다. SpecThread 밖에서도 일어나는 일(사람이 직접 하는 커밋·병합)에서 꼭 잡아야 하는 것만 맡는다.

| 실행 시점 | 기능 |
|---|---|
| Core 흐름 | 규격 설치 확인(C-1), 보호 파일 검사(C-2), 규격 검토 Gate(B-2·C-3), 린트·테스트 Gate, 위험도 분류(C-5), 다른 담당자 기능 알림(A-8), 작업 시작 때 radar 알림(A-7) |
| Git 훅: 커밋 | 커밋 메시지 형식(A-3), main 직접 커밋 차단(A-4), 비밀값(A-5), 작업 기록 없는 변경 알림(B-8) |
| Git 훅: main 병합 | 검증 현재성 확인(B-9), radar 알림(A-7). 훅 파일은 `pre-merge-commit`(충돌 없음)과 `pre-commit`(충돌 해결 후) |

## 1. 결정

| # | 안건 | 결정 | 날짜 |
|---|---|---|---|
| 1 | 훅 설치 방식 (A-3~A-5 공통) | **`.githooks/` + `core.hooksPath`** (co-std 방식). 훅 파일을 저장소 `.githooks/`에 두고 커밋한다. `specthread install`이 `core.hooksPath`를 `.githooks`로 연결한다. 기존 훅은 `<이름>.local`로 보존한다. `core.hooksPath`는 개인 설정이라 clone 후 install을 한 번 실행해야 켜진다 | 2026-12-15 |
| 2 | 훅 언어 (A-3~A-5 공통) | **얇은 셸 + Core 호출** (SpecThread 방식 응용). 훅 파일은 한두 줄 셸이고, 실제 검사는 `python3 .specify/sdd-core <명령>`으로 Core(Python)가 한다 | 2026-12-15 |
| 3 | 커밋 메시지 검사 범위 (A-3) | **형식만** (co-std 방식). `<type>(<scope>): <요약>` 형식과 type 목록만 검사한다. 기능 번호는 브랜치 이름(Spec Kit 기능 브랜치 `003-...`)과 병합 커밋으로 추적하고, SpecThread가 작업 ID로 변경을 기록한다 | 2026-12-15 |
| 4 | type 목록 (A-3) | **회사 고정** (co-std 방식). feat, fix, docs, style, refactor, perf, test, build, ci, chore, revert 11개. 바꾸려면 회사 규격을 고친다. 훅은 프로젝트 규격을 읽지 않는다 | 2026-12-15 |
| 5 | CO-GIT-02 문장 | 3번 결정에 맞춰 "브랜치·커밋에는" → **"브랜치에는"** 기능 번호를 포함한다로 고친다 (`rules/company/standard.md`) | 2026-12-15 |
| 6 | 병합 설정 (A-4) | **①③만.** install이 기본 브랜치에 `mergeoptions --no-ff`(항상 병합 커밋)와 `pull.ff only`를 설정한다. ② `--no-commit`(병합 커밋 직전에 멈춤)은 쓰지 않는다 (병합 문서 기능 A-6 폐기, `15`) | 2026-12-15 |
| 7 | 기본 브랜치 이름 (A-4) | **원격 저장소에서 자동으로 알아낸다.** install 때 origin의 기본 브랜치(`origin/HEAD`)를 읽는다. 원격이 없거나 알 수 없으면 `main` | 2026-12-15 |
| 8 | main 직접 커밋 차단 (A-4) | **막고 환경변수로만 한 번 허용** (co-std 방식). pre-commit에서 기본 브랜치 직접 커밋을 막는다. 병합 마무리 커밋과 저장소 첫 커밋은 통과. 꼭 필요하면 `SPECTHREAD_ALLOW_MAIN_COMMIT=1 git commit ...`으로 허용하고 경고를 낸다. 이유: 예외 길이 없으면 `--no-verify`로 우회해 비밀값 검사(A-5)까지 꺼지고, 새 저장소에 처음 설치해 main에 올리는 경우가 있다 | 2026-12-15 |
| 9 | 커밋 때 린트·테스트 (A-5) | **돌리지 않는다** (SpecThread 방식). 린트·테스트는 verification.yaml의 command Gate가 verify·complete에서 맡는다 | 2026-12-15 |
| 10 | 커밋 때 보호 파일 검사 | **하지 않는다** (C-2 그대로). 보호 파일은 Core 명령을 실행할 때만 검사한다 | 2026-12-15 |
| 11 | 커밋 때 비밀값 검사 (A-5) | **훅에서 한다.** Core에 비밀값 검사가 없고(0절), B-2 review Gate는 verify 단계라 이미 커밋된 뒤다. co-std 패턴(AWS 키, 개인키 블록, password·secret·token·api_key = 8자 이상 값)을 Core(Python)로 옮겨 새로 추가된 줄만 검사한다. 테스트용 가짜 값은 줄 끝 `specthread:allow-secret` 주석으로 통과 | 2026-12-15 |

## 3. 변경안

`../spec-thread`는 직접 고치지 않는다 (세부 12개 2026-12-15 확정).

### 3.1 훅 파일 (`.githooks/`, 저장소에 커밋)

| 파일 | 내용 | 하는 일 |
|---|---|---|
| `commit-msg` | `exec python3 .specify/sdd-core hook commit-msg "$1"` | A-3 형식 검사 |
| `pre-commit` | `exec python3 .specify/sdd-core hook pre-commit` | A-4 main 직접 커밋 차단, A-5 비밀값 검사, B-8 알림, 병합 마무리 때 B-9·radar (`15`) |
| `pre-merge-commit` | `exec python3 .specify/sdd-core hook pre-merge-commit` | 충돌 없는 병합 때 B-9·radar (`15`) |

- 세 파일 모두 첫 줄에 `# specthread` 표시를 둔다. install이 기존 훅과 구별해 `<이름>.local`로 보존할 때 쓴다 (1번).
- `.specify/sdd-core`가 없으면 훅은 커밋을 막고 "`specthread install`을 실행하세요"라고 안내한다 (co-std는 조용히 통과했다).
- `<이름>.local`이 있으면 SpecThread 검사를 통과한 뒤 그것도 실행한다 (기존 팀 훅이 꺼지지 않게).
- co-std의 pre-push, post-merge, post-checkout(알림 훅)과 pre-commit의 담당 영역 알림·push 안내는 가져오지 않는다. 담당자 알림은 Core 흐름(A-8), 충돌 예측은 작업 시작·main 병합 때 radar(`15`), Git 명령마다 브리핑(A-9)은 폐기

### 3.2 Core 명령 `hook` (새로 추가)

- `hook commit-msg FILE`: 첫 줄(주석·빈 줄 제외)이 `<type>(<scope>)?!?: <요약>`이고 type이 11개 중 하나인지 검사 (3·4번). 예외로 통과: `Merge ...`, `Revert "..."`, `fixup! / squash! / amend! ...` (co-std와 같음). co-std의 `[Spec Kit] ...` 예외는 뺀다 (SpecThread는 Spec Kit Git 자동 커밋을 쓰지 않음, 자동 커밋 금지).
- `hook pre-commit`: ① 기본 브랜치 직접 커밋 차단 (8번: 병합 마무리 커밋·첫 커밋은 통과, `SPECTHREAD_ALLOW_MAIN_COMMIT=1`이면 경고 후 통과) ② 스테이징된 새 줄의 비밀값 검사 (11번).
- 기본 브랜치 이름은 install이 알아낸 값(7번)을 쓴다. `.specify/spec-thread.json`에 `default_branch`로 기록한다.
- `hook` 명령은 `require_project`(C-2 보호 검사)를 부르지 않는다. 부르면 커밋 때 보호 파일 검사를 하지 않기로 한 10번과 어긋난다.
- 메시지는 한국어로, 무엇이 틀렸는지와 고치는 방법을 함께 보여 준다 (co-std 문구를 따름).

### 3.3 install·update에 더할 것 (`09` D-2 훅 부분)

1. `.githooks/`에 훅 파일을 쓰고 `core.hooksPath=.githooks`를 설정한다. 다른 값이 이미 있으면 경고 후 바꾼다 (co-std와 같음).
2. 기존 훅(첫 줄 표시 없음)은 `<이름>.local`로 옮긴다.
3. 기본 브랜치를 `origin/HEAD`에서 알아내고, 없으면 `main` (7번).
4. `branch.<기본 브랜치>.mergeoptions=--no-ff`, `pull.ff=only` (6번).
5. co-std의 `.gitattributes` 줄바꿈 고정(`.githooks/* text eol=lf`)을 유지한다. 훅이 셸 한 줄이어도 Windows에서 CRLF가 되면 실행되지 않기 때문이다.
6. update는 1·2·5를 다시 한다 (훅 원본이 바뀌었을 수 있음). 3·4는 이미 설정돼 있으면 그대로 둔다.

### 3.4 C-2 보호에 더할 것 (`08` 3번)

- 보호 대상: `.githooks/commit-msg`, `.githooks/pre-commit`, `.githooks/pre-merge-commit` (배포본과 비교). `<이름>.local`은 팀 파일이라 보호하지 않는다.
- `core.hooksPath`가 `.githooks`가 아니면 보호 위반으로 보고 멈춘다. 훅이 꺼진 상태를 잡기 위해서다.

### 3.5 테스트 (Core)

- commit-msg: 올바른 형식 / 틀린 type / 예외 3종 / 빈 메시지
- pre-commit: 기능 브랜치 통과 / 기본 브랜치 차단 / 병합 마무리 통과 / 첫 커밋 통과 / 환경변수 통과 / 비밀값 차단 / 허용 주석 통과 / 삭제된 줄의 비밀값은 무시
- pre-merge-commit: B-9·radar 테스트는 `15` 3절과 `13` S12
- install: 훅 3개 설치, 기존 훅 `.local` 보존, `core.hooksPath`·병합 설정, 원격 없을 때 main

---

## 변경 이력

| 날짜 | 바뀐 것 |
|---|---|
| 2026-12-15 | 설계 완료. 결정 1~11, 변경안 세부 12개 확정. 원칙 "Core가 하는 검사는 훅에 넣지 않는다" 추가 |
| 2026-12-15 | Core와 훅의 역할 정리(0.1절) 추가. 새 결정 없음 |
| 2026-12-15 | `15`에서 `pre-merge-commit`과 B-8·B-9·radar를 같은 훅에 더함. 병합 설정 ② `--no-commit`은 A-6 폐기로 쓰지 않음 |
| 2026-12-15 | 전체 점검: 보호 대상·테스트에 `pre-merge-commit` 추가. 현재 버전으로 정리 |
