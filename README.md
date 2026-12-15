# SpecThread 개발자 하네스

> 상태: 1~3차 설계 완료, 구현 전 (2026-12-15)

SpecThread에 흡수되는 **개발자 PC용 하네스**를 설계하고 구현하는 작업 공간이다.
기존 SpecThread(기능 지도, 작업 기록, 검증)에 co-std(공통 규격, Git 훅, 팀 협업)를 입히고, 둘 다 없는 개발자 기능을 보충한다. Spec Kit은 유지하되 큰 기능을 설계할 때 쓰는 도구로 둔다.

## 한 줄 요약

> **SpecThread = 공통 규격(co-std) + 기능 지도와 검증 기록(Core) + 자동 감시(훅) + PM 화면(Team).**
> Spec Kit은 큰 기능 설계용 공식 도구로 함께 설치된다.

## 관련 폴더

| 폴더 | 내용 | 이 작업에서의 역할 |
|---|---|---|
| `../spec-thread/` | 팀 프로젝트 SpecThread (Core 0.9.0, 설계 3.0) | 흡수 대상. 하네스가 최종적으로 들어갈 제품 |
| `../sdlc-handoff/` | co-std 0.5.0 시제품과 기능 분류 자료 | 흡수 원천. 공통 규격, Git 훅, 협업 기능 |
| `./` (이 폴더) | 설계 방향, 기능 목록, 결정 기록 | 설계 원본. 구현이 시작되면 코드도 여기서 관리 |

## 문서

| 문서 | 내용 |
|---|---|
| [docs/00-작업기록.md](docs/00-작업기록.md) | 날짜별 작업 기록 (최신이 위). 이어서 작업할 때 먼저 본다 |
| [docs/01-설계방향.md](docs/01-설계방향.md) | 확정한 방향과 이유, 역할 분담, 완성된 모습, 진행 순서 |
| [docs/02-기능목록.md](docs/02-기능목록.md) | 후보 49개 중 만들 기능 33개와 폐기 16개 (A 가져올 것 / B 새로 만들 것 / C 기존 기능 고도화 / D 흡수 작업) |
| [docs/03-충돌과-결정대기.md](docs/03-충돌과-결정대기.md) | SpecThread와 co-std가 겹치는 부분의 설계 방향, 아직 정하지 않은 것 |
| [docs/04-SpecThread-동작정리.md](docs/04-SpecThread-동작정리.md) | 분석하면서 확인한 SpecThread의 실제 동작 (init, develop, sync, publish, Core) |
| [docs/05-공통규격-3계층-설계.md](docs/05-공통규격-3계층-설계.md) | 공통 규격 계층 설계. 회사 + 프로젝트 2계층 |
| [docs/06-C1-sdd-init-규격작성-설계.md](docs/06-C1-sdd-init-규격작성-설계.md) | C-1: sdd-init의 규격 확인과 보고. 설계 완료 (이전 설계는 `docs/archive/`) |
| [docs/18-정리와설치-설계.md](docs/18-정리와설치-설계.md) | ⑤ 정리·설치 D-3~D-5 (설계 완료) |
| [docs/17-기능기록과흐름-설계.md](docs/17-기능기록과흐름-설계.md) | ④ 기능 기록과 흐름 A-10, C-6~C-12 (설계 완료) |
| [docs/16-에이전트훅-설계.md](docs/16-에이전트훅-설계.md) | ③ 에이전트 훅 B-4~B-7, C-13, C-14 (설계 완료) |
| [docs/15-팀협업Git훅-설계.md](docs/15-팀협업Git훅-설계.md) | ② 팀 협업 Git 훅 A-6~A-9, B-8, B-9 (설계 완료) |
| [docs/14-B3-C5-가벼운경로와위험도-설계.md](docs/14-B3-C5-가벼운경로와위험도-설계.md) | B-3 가벼운 경로(폐기), C-5 위험도 분류 (설계 완료) |
| [docs/13-D6-실제세션검증-설계.md](docs/13-D6-실제세션검증-설계.md) | D-6 실제 세션 검증 (설계 완료) |
| [docs/12-A3-A5-Git훅-설계.md](docs/12-A3-A5-Git훅-설계.md) | A-3~A-5 Git 훅 (설계 완료) |
| [docs/11-B2-C3-규격검사-설계.md](docs/11-B2-C3-규격검사-설계.md) | B-2 규격 검사, C-3 검증 기준 관리 (설계 완료) |
| [docs/10-A2-C4-양식과-plan점검-설계.md](docs/10-A2-C4-양식과-plan점검-설계.md) | A-2 팀 양식(폐기), C-4 plan 규격 점검(SpecThread 기본대로), constitution 4000자 잘림 대응 (설계 완료) |
| [docs/09-D1-D2-설치와업데이트-설계.md](docs/09-D1-D2-설치와업데이트-설계.md) | D-1·D-2: 설치와 업데이트의 규격 부분. 설계 완료 |
| [docs/08-C2-규격보호-설계.md](docs/08-C2-규격보호-설계.md) | C-2: 규격 보호. 설계 완료 |
| [docs/07-B14-sdd-standards-설계.md](docs/07-B14-sdd-standards-설계.md) | B-14: PM 규격 세팅 스킬 `/sdd-standards`. 설계 완료 |

## PM 보고 자료

| 파일 | 내용 |
|---|---|
| [report/하네스-설계-소개.html](report/하네스-설계-소개.html) | co-std를 SpecThread에 합친 기준, 기능 목록을 뽑은 방법, 주요 설계, 남은 결정 |
| [report/하네스-기능목록.html](report/하네스-기능목록.html) | 후보 49개의 판정·판단 기준·근거. `report/src/catalog_data.py` 고친 뒤 `python3 report/src/build.py`로 다시 생성 |

## 규격 초안

| 파일 | 내용 |
|---|---|
| [rules/company/standard.md](rules/company/standard.md) | 회사 공통 규칙 (CO-) |
| [rules/project-template/standard.md](rules/project-template/standard.md) | 프로젝트 규칙 틀 (PJ-). 원래 고객사 항목 포함 |

## 읽는 순서

1. 이 파일, 그리고 `docs/00-작업기록.md`의 최신 항목
2. `docs/01-설계방향.md`
3. `docs/02-기능목록.md`
4. `docs/03-충돌과-결정대기.md`
5. SpecThread 동작이 헷갈리면 `docs/04-SpecThread-동작정리.md`

## 다음 할 일

1. **1~3차 설계 완료 (2026-12-15).** 남은 기능 33개, 폐기 16개 (`docs/02` 요약). 상세는 `docs/00-작업기록.md` 2026-12-15 (21)
2. 팀이 정할 것: A-1 규칙 문장 확정(전체 점검에서 넘긴 4건 포함: CO-SVC-02·03·06, CO-DOC-04, 프로젝트 틀 참조 문서, `05` 1절 설명. `docs/00` (23)), 결정 대기 1·4·5·6·10·11번 (`docs/03` 2절)
   - 2026-12-15 (23) 전체 설계 점검 완료: 이미 내린 결정이 문서 전체에 반영됨
3. PM 보고 (`report/`) 후 팀 합의. 그 뒤 단계는 사용자와 정한다
4. Git 원격: `https://github.com/yeji22010555-oss/specthread-harness.git` (2026-12-15 연결)
