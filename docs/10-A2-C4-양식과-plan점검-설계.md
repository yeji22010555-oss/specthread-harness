# A-2 팀 양식 · C-4 plan 규격 점검 설계

> 상태: **A-2 폐기, C-4는 SpecThread 기본대로** (2026-12-15). 4절 constitution 4000자 잘림 대응도 결정됨 (7번). **설계 완료.** 사용자가 답한 결정만 적는다.
> 원본: co-std 0.5.0 `co-std-preset/templates/{spec,plan,tasks}-addendum.md`
> 관련: `05`(규격), `08`(보호: 팀 양식 보호), `03` 2번

## 1. 결정

| # | 안건 | 결정 | 날짜 |
|---|---|---|---|
| 1 | 넣는 방식 | **sdd-develop 지시 + 별도 양식 파일** (SpecThread 방식). Spec Kit 양식은 건드리지 않는다. 팀 양식은 SpecThread가 설치하는 별도 파일로 두고, sdd-develop이 공식 단계 뒤에 그 섹션을 채우라고 지시한다. Spec Kit preset·extension은 쓰지 않는다 | 2026-12-15 |
| 2 | 양식 소유 | **회사 (배포본 고정).** 회사 규격처럼 SpecThread 배포본에 들어 있고 모든 프로젝트가 같다. 앱 저장소에서 보호한다 (`08` 3번) | 2026-12-15 |
| 3 | plan 점검 방식 (C-4) | ~~SpecThread 리뷰 Gate로.~~ → **5번으로 바뀜**. Claude가 규칙 ID별로 점검하고 근거를 남기면 Core가 기록한다. 필수 표가 비었는지는 Core가 직접 확인한다 | 2026-12-15 |
| 4 | 가져올 양식 | **가져오지 않는다.** co-std에서 가져오려던 것은 constitution(규격)뿐이다. SpecThread는 constitution이 약해서 co-std를 가져온 것이고, spec·plan·tasks는 SpecThread 방식을 그대로 따른다. 이 결정으로 1·2번과 3번 일부가 영향을 받는다 (3절) | 2026-12-15 |
| 6 | A-2 처리 | **폐기.** 1·2번 결정은 이력으로만 남긴다. C-2 보호 대상과 D-2 설치 대상에서 팀 양식을 뺀다 | 2026-12-15 |
| 7 | constitution 4000자 잘림 | **잘리면 전체를 다시 읽는다 (SpecThread 방식).** Core는 바꾸지 않는다. sdd-develop 지시에 한 줄 추가: session 결과에서 constitution.md가 `truncated`이면 `python3 .specify/sdd-core query --document .specify/memory/constitution.md`로 전체를 읽는다 | 2026-12-15 |
| 5 | C-4 처리 | **SpecThread 기본대로.** 규격 점검을 따로 추가하지 않는다. 규격은 constitution.md에 조립되어 있으므로 SpecThread·Spec Kit이 constitution.md를 보는 기본 흐름으로 충분하다고 본다 | 2026-12-15 |

## 2. 미정

없음 (영향 정리는 3절에서 확인 중)

## 3. 4번 결정의 영향 (6번으로 정리됨)

| 대상 | 영향 |
|---|---|
| 1번 넣는 방식, 2번 양식 소유 | 넣을 양식이 없으므로 의미가 없어진다 |
| 3번 (C-4 점검 방식) | 5번 결정으로 바뀜 (SpecThread 기본대로) |
| A-2 기능 자체 (`02`) | 할 일이 없어진다 → 폐기 (6번) |
| C-2 보호 대상의 "팀 양식" (`08` 3번) | 보호할 파일이 없어진다 → `08`·`09`에서 뺌 |

## 4. 확인 중 발견한 문제 (7번으로 결정됨)

| 문제 | 근거 | 메모 |
|---|---|---|
| sdd-develop 세션이 constitution.md를 **앞 4000자만** 읽는다 | `../spec-thread/src/sdd_core/development.py` 70-81행 `session()`: Baseline·constitution 원문을 `[:4000]`으로 자르고 `truncated` 표시 | 현재 회사 규격 약 3,970자 + 프로젝트 양식 약 1,690자 = 약 5,660자. 조립된 constitution.md는 뒤쪽(프로젝트 규격)이 잘린다. C-4를 "SpecThread 기본대로" 하면 이 점이 중요해진다. SpecThread에는 잘리지 않는 `query --document` (`development.py` 90-115행, `.specify/memory/` 허용)가 이미 있다 → 7번 |
