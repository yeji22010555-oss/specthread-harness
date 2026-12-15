# A-2 팀 양식 · C-4 plan 규격 점검 설계

> 현재 버전: 2026-12-15. 상태: **설계 완료. A-2 폐기, C-4는 SpecThread 기본대로.**
> 원본: co-std 0.5.0 `co-std-preset/templates/{spec,plan,tasks}-addendum.md`
> 관련: `05`(규격), `11`(규격 검토 Gate), `03` 2번

## 1. 결정

| # | 안건 | 결정 |
|---|---|---|
| 4 | 가져올 양식 | **가져오지 않는다.** co-std에서 가져오려던 것은 constitution(규격)이다. SpecThread는 constitution이 약해서 co-std를 가져온 것이고, spec·plan·tasks는 SpecThread·Spec Kit 방식을 그대로 따른다. 프로젝트에 맞는 형식은 프로젝트 규격이 정한다 |
| 6 | A-2 처리 | **폐기.** C-2 보호 대상과 D-2 설치 대상에도 팀 양식은 없다 |
| 5 | C-4 처리 | **SpecThread 기본대로.** plan 단계에 규격 점검을 따로 추가하지 않는다. 규격은 constitution.md에 조립되어 있고 SpecThread·Spec Kit이 constitution.md를 보는 기본 흐름으로 충분하다. 규격 준수는 구현 뒤 규격 검토 Gate(`11`)가 확인한다 |
| 7 | constitution 4000자 잘림 | **잘리면 전체를 다시 읽는다 (SpecThread 방식).** Core는 바꾸지 않는다. sdd-develop 지시에 한 줄 추가: session 결과에서 constitution.md가 `truncated`이면 `python3 .specify/sdd-core query --document .specify/memory/constitution.md`로 전체를 읽는다 |

## 2. 4000자 잘림 문제

| 문제 | 근거 | 대응 |
|---|---|---|
| sdd-develop 세션이 constitution.md를 **앞 4000자만** 읽는다 | `../spec-thread/src/sdd_core/development.py` 70-81행 `session()`: Baseline·constitution 원문을 `[:4000]`으로 자르고 `truncated` 표시 | 회사 규격 약 3,970자 + 프로젝트 규격 약 1,690자 = 약 5,660자라 뒤쪽(프로젝트 규격)이 잘린다. SpecThread에 이미 있는 잘리지 않는 `query --document`(`development.py` 90-115행, `.specify/memory/` 허용)를 쓴다 → 7번 |

---

## 변경 이력

| 날짜 | 바뀐 것 |
|---|---|
| 2026-12-15 | 처음 결정: 팀 양식을 SpecThread가 설치하는 별도 파일로 두고 sdd-develop이 채우게 함(1번), 양식은 회사 소유·보호(2번), C-4는 review Gate로 plan 점검(3번) |
| 2026-12-15 | 사용자 정정: co-std에서 가져오려던 것은 constitution뿐 → 양식 가져오지 않음(4번), A-2 폐기(6번), C-4 SpecThread 기본(5번). 1·2·3번은 폐기 |
| 2026-12-15 | 4000자 잘림 대응 결정 (7번) → 설계 완료 |
| 2026-12-15 | 현재 버전으로 다시 씀 |
