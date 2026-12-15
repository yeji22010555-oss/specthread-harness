# [PROJECT_NAME] 프로젝트 규격 (PJ)

> 상태: **틀(초안)**. 장 구성은 co-std 0.5.0 constitution 4장을 따랐다. 예외 표는 2026-12-10 결정으로 추가했다.
> 2026-12-15: 고객사 계층을 없애고(고객사 1 = 프로젝트 1) 고객사 규격 항목(에러 응답 포맷, 로그 형식, API 경로 규칙, 인증 방식, 보안·감사 요구)을 이 파일로 옮겼다. 원래 `rules/client-template/standard.md`의 `CL-` 규칙이다.
> PM이 `/sdd-standards`(B-14)로 작성한다. 개발자와 sdd-init은 쓰지 않는다.
> 설계: [`../../docs/05-공통규격-3계층-설계.md`](../../docs/05-공통규격-3계층-설계.md)

## 1. 기술 스택 (TEC)

- **PJ-TEC-01**: [TECH_STACK]

<!-- 예: Python 3.12, FastAPI, PostgreSQL 16 / React 18 -->

## 2. 프로젝트 고유 원칙과 제약 (RULE)

- **PJ-RULE-01**: [PROJECT_PRINCIPLES]

<!-- 예: 사내망 전용, 외부 API 호출 금지; 응답 시간 300ms 이하 -->

## 3. 에러 응답 포맷 (ERR)

- **PJ-ERR-01**: 모든 API 에러 응답은 [ERROR_FORMAT] 포맷을 따른다.

<!-- co-std 0.5.0 값(참고): {"code": "<DOMAIN>_<REASON>", "message": "...", "request_id": "..."} -->

## 4. 로그 형식 (LOG)

- **PJ-LOG-01**: 로그는 [LOG_FORMAT] 형식으로 남기고 [LOG_REQUIRED_FIELDS] 필드를 포함한다.

<!-- co-std 0.5.0 값(참고): JSON 한 줄 형식, timestamp, level, request_id, message -->

## 5. API 경로 규칙 (API)

- **PJ-API-01**: [API_PATH_RULES]

<!-- co-std 0.5.0 값(참고): URL 경로는 복수형 명사, 버전은 /v1/ 경로로 표기한다 -->

## 6. 인증 방식 (AUTH)

- **PJ-AUTH-01**: [AUTH_METHOD]

## 7. 고객사 보안·감사 요구 (SEC)

- **PJ-SEC-01**: [SECURITY_AUDIT_REQUIREMENTS]

## 8. 참조 문서

- 역할과 개발 영역: `docs/project/roles.md`
- 환경과 Git·CI: `docs/project/environment.md`

## 9. 예외

회사(CO) 규칙 중 이 프로젝트가 따르지 않는 것을 적는다. 모든 규칙에 예외를 둘 수 있다.

| 규칙 ID | 예외 내용 | 이유 |
|---|---|---|
| [RULE_ID] | [무엇을 다르게 하는지] | [이유] |

<!-- 예외는 PM이 정한다 (2026-12-15). 승인 해시는 쓰지 않는다 -->

## 10. 변경 이력

| 날짜 | 태그 | 바뀐 규칙 ID | 내용 |
|---|---|---|---|
| [DATE] | [TAG] | [RULE_IDS] | [SUMMARY] |

<!-- /sdd-standards가 규격을 고칠 때마다 한 줄씩 추가한다 (2026-12-15 결정) -->
