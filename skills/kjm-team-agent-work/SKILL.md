---
name: kjm-team-agent-work
description: MCU/C 또는 Python 프로젝트에서 Research → Plan → 코드 작성 → 검증 → 완료 보고서까지 9단계 팀 에이전트 워크플로우를 수행한다. work.md 파일을 읽어 작업 내용을 파악한 후 진행한다.
metadata:
  author: kjm
  version: "1.1.1"
  domain: specialized
  triggers: kjm-team-agent-work
  role: specialist
  scope: implementation
  output-format: code + markdown
---

# KJM Team Agent Work

MCU/C 또는 Python 프로젝트의 기능 구현을 Research → Plan → 코드 작성 → 검증 → 완료 보고서까지 체계적으로 수행하는 워크플로우.

생각과 답변은 항상 한국어로 할 것.

## Reference Guide

각 단계 진입 전 해당 파일을 반드시 Read 툴로 읽어 내용을 숙지한 후 진행한다.

| 주제 | 참조 파일 | Read 시점 |
|------|-----------|-----------|
| 코드 분석 방법 | `references/research.md` | 1단계 진입 전 |
| 계획 작성 방법 | `references/plan.md` | 2단계 진입 전 |
| MCU/C 코드 규칙 | `references/mcu.md` | MCU 프로젝트인 경우 2단계 진입 전 |
| Python 코드 규칙 | `references/python.md` | Python 프로젝트인 경우 2단계 진입 전 |

---

# 작업 시작 전 준비

## work.md 탐색 순서
1. 프로젝트 루트에서 `work.md` 탐색
2. 없으면 `Markdown/work.md` 탐색
3. 둘 다 없거나 파일이 비어있거나 템플릿 플레이스홀더만 있는 경우(실제 작업 내용이 없는 경우) 아래 메시지를 출력하고 작업을 즉시 중단한다. 더 이상 어떤 분석이나 코드 작성도 수행하지 않는다.

> work.md 파일이 없거나 비어 있습니다.
> 아래 경로 중 하나에 work.md를 작성한 후 다시 실행해주세요.
>
> - [프로젝트 루트]/work.md
> - [프로젝트 루트]/Markdown/work.md
>
> 작성 형식:
>
> # 구현 내용
> - (작업 내용을 여기에 작성)
> - 기존 코드 분석이 필요 없는 신규 작업이면 "신규작업" 문구를 추가 (Research 단계 건너뜀)
>
> ## 프로젝트 타입
> - MCU (STM32, FreeRTOS) / Python 중 선택
>
> ## 구현 상세 내용
> 1. (상세 항목 1)
> 2. (상세 항목 2)

4. work.md가 있고 내용이 있으면 프로젝트 타입(MCU/Python)을 확인하여 이후 단계에서 해당 분기를 적용하고, 아래 작업 방식을 따른다.

---

# 작업 형태
- 각 단계는 순차적으로 진행한다. 단, 코드 작성 시 서로 독립적인 파일은 병렬로 작성할 수 있다.

## 작업 방식
1. 구현내용에 "신규작업" 문구가 없으면, `references/research.md` 를 Read한 후 구현내용을 참고하여 현재 해당 기능 구현 사항을 파악하고 Research_[작업명].md 파일을 작성한다. 있으면 이 단계를 건너뛴다.
2. Reference Guide 테이블에 따라 해당 파일들을 Read한 후, Research_[작업명].md를 참고하여 플랜을 작성한다 (신규작업으로 Research를 건너뛴 경우 work.md의 구현 상세 내용을 직접 참고하여 플랜을 작성한다)
   - MCU 프로젝트인 경우 /embedded-systems 스킬 코드 규칙 추가 적용
   - Python 프로젝트인 경우 /python-design-patterns 스킬 코드 규칙 추가 적용
3. 작성된 Plan 1차 검증 — 커버리지 & 구체성 체크. 아래 항목을 순서대로 하나씩 확인하고 각각 [OK] / [FAIL: 이유] 형식으로 결과를 출력한다.
   - work.md의 구현 항목을 하나씩 나열하고, Plan에 대응하는 항목이 있는지 교차 확인. 누락 항목은 명시적으로 표기
   - 각 구현 항목이 파일명 + 함수명 단위로 Plan에 명시되어 있는지 확인 ("적절히 수정" 같은 모호한 표현이 있으면 FAIL)
   - Plan의 실행 순서가 의존성 순서와 맞는지 확인 (A가 B를 호출하는데 B가 나중에 구현되는 경우 등)
   - Plan의 "수정 대상 파일" 테이블과 "구현 계획" 체크리스트가 서로 일치하는지 확인 (테이블에만 있고 체크리스트에 없는 파일, 또는 그 반대)
   - references/plan.md 5장 "프로젝트 유형별 추가 확인 항목"이 Plan에 반영되어 있는지 확인 (MCU 베어메탈/RTOS/일반 소프트웨어 해당 항목)
   - FAIL 항목이 있으면 Plan을 수정한 후 해당 항목만 재검증
4. 작성된 Plan 2차 검증 — 사이드 이펙트 & 연동 체크. 아래 항목을 순서대로 하나씩 확인하고 각각 [OK] / [FAIL: 이유] 형식으로 결과를 출력한다.
   - Research_[작업명].md에서 파악한 기존 호출 체인 / 데이터 흐름과 Plan이 충돌하지 않는지 확인 (신규작업으로 Research를 건너뛴 경우 이 항목은 건너뛴다)
   - 새로 추가/변경되는 함수마다 호출하는 쪽(caller)이 Plan에 반영되어 있는지 확인
   - 새로 추가되는 헤더/모듈마다 include/import 추가 위치가 Plan에 명시되어 있는지 확인
   - 새로 추가되는 변수/객체마다 초기화 위치와 타이밍이 Plan에 명시되어 있는지 확인
   - MCU 프로젝트 추가 확인:
     - 공유 자원(전역변수, 버퍼, 큐)에 대한 뮤텍스/크리티컬섹션 보호가 Plan에 있는지
     - ISR에서 호출되는 함수가 있다면 재진입 안전성이 고려되어 있는지
     - 베어메탈: 새 _Process() 함수의 메인 루프 등록, volatile 선언, 블로킹 호출 영향
     - RTOS: 새 태스크의 우선순위/스택/와치독, 우선순위 역전/데드락 가능성
     - generated 파일(CubeMX) 수정이 필요한 경우 USER CODE 블록 내 작성 여부
   - Python 프로젝트 추가 확인:
     - 예외가 발생할 수 있는 지점에 대한 처리가 Plan에 포함되어 있는지
     - 새 외부 라이브러리 사용 시 requirements.txt 반영이 Plan에 있는지
   - FAIL 항목이 있으면 Plan을 수정한 후 해당 항목만 재검증
5. 위에서 작성된 Plan 파일을 참고하여 코드를 작성 (2단계에서 Read한 코드 규칙 준수)
   - MCU 프로젝트인 경우 /embedded-systems 스킬 사용
   - Python 프로젝트인 경우 /python-design-patterns 스킬 사용
   - 코드 작성 중 Plan과 달라지는 경우 references/plan.md 6장 '작업 중 계획 변경' 절차를 따른다
6. 코드 1차 검증 — Plan-코드 일치성 체크. 아래 항목을 순서대로 하나씩 확인하고 각각 [OK] / [FAIL: 파일명:라인번호 - 이유] 형식으로 결과를 출력한다.
   - Plan 체크리스트 항목을 하나씩 읽고, 실제 작성된 코드에서 해당 구현을 찾아 파일명:라인번호로 근거 제시. 찾을 수 없으면 FAIL
   - MCU/C: 함수 선언부(.h)와 정의부(.c)와 호출부의 시그니처(파라미터 타입, 개수, 리턴 타입)가 완전히 일치하는지 확인 / Python: 함수 타입 힌트와 실제 호출부 인자의 일치, 인터페이스(ABC/Protocol)와 구현의 일치 확인
   - Plan에서 명시한 초기화 호출이 실제로 올바른 위치(main/태스크 시작부/모듈 init)에 있는지 확인
   - Plan에서 명시한 include/import가 실제로 추가되어 있는지 확인
   - Plan에서 명시한 extern 선언이 실제로 해당 헤더에 추가되어 있는지 확인 (MCU)
   - 역방향 확인: 이번 작업에서 변경/추가된 모든 파일을 git diff 또는 직접 읽기로 확인하여, Plan 체크리스트에 없는 변경이 있으면 의도된 것인지 판단
   - FAIL 항목이 있으면 코드를 수정한 후 해당 항목만 재검증
7. 코드 2차 검증 — 코드 작성 규칙 준수 체크. 이번 작업에서 변경/추가된 파일만 대상으로 아래 항목을 하나씩 확인하고 각각 [OK] / [FAIL: 파일명:라인번호 - 이유] 형식으로 결과를 출력한다.
   - MCU/C 프로젝트:
     - 파일 구성 순서: include(자기 헤더 → 프로젝트 헤더 → 표준 라이브러리) → LOG_TAG → 상수/LUT → 정적 전역 → 정적 함수 → 공개 API → 태스크
     - 명명 규칙: 공개 함수 모듈명_PascalCase(), 정적 함수 snake_case(), 변수 g_snake_case, 열거형/구조체 타입 PascalCase_t, 열거형 값 UPPER_CASE
     - LOG_TAG 정의가 모든 새 .c 파일에 있는지 (프로젝트에 LOG 시스템이 있는 경우)
     - 모든 로그 출력이 _T(태그 포함) 버전이고 \r\n으로 끝나는지 (프로젝트에 LOG 시스템이 있는 경우)
     - 하드코딩 수치값이 device_setting.h 매크로로 대체되어 있는지
     - HAL/벤더 API 리턴값을 확인하거나, 무시 시 (void) 캐스트가 있는지
     - 공개 함수 진입점에서 파라미터 유효성 검증이 있는지
     - 함수 길이 50~80줄 이내, 중첩 3단계 이내인지
     - 헤더 파일에 인클루드 가드(#ifndef, #define, #endif)가 있는지
     - Doxygen 주석이 공개 함수에 있는지
     - GPIO 제어 시 Active HIGH/LOW 주석이 있는지
     - RTOS: 공유 데이터 접근에 뮤텍스가 있는지
     - 기능 추가/변경 시 device_setting.h의 SYSTEM_VERSION이 업데이트되었는지
     - 새 에러 코드 추가 시 error_code.h에 올바른 카테고리 번호 대역(1000 단위)으로 추가했는지
     - #if TEST_* 분기 사용 시 #else 블록에 기존 코드 원본이 보존되어 있는지
     - generated 파일(CubeMX 등) 수정이 USER CODE 블록 내에서만 이루어졌는지
   - Python 프로젝트:
     - 파일 구성 순서: docstring → 표준 라이브러리 → 서드파티 → 내부 모듈 → 로거 → 상수/타입 → 구현
     - 명명 규칙: 함수 snake_case(), 클래스 PascalCase, 상수 UPPER_CASE
     - logger = get_logger(__name__) 초기화가 모든 새 모듈에 있는지
     - print() 대신 logger를 사용하는지
     - public 함수에 docstring과 타입 힌트가 있는지
     - 하드코딩 값이 config.py 상수로 분리되어 있는지
     - bare except: 또는 except Exception 남용이 없는지, 예외를 삼키지 않는지
     - 리소스(파일, 시리얼, 커넥션) 사용 시 with 문으로 처리하는지
     - import * 사용이 없는지
     - 함수 길이 50줄 이내, 중첩 3단계 이내인지
     - 파일 읽기/쓰기 시 encoding="utf-8" 명시가 있는지
     - 변경 가능한 전역 변수(설정 상수 제외)를 사용하지 않는지
   - FAIL 항목이 있으면 코드를 즉시 수정한 후 해당 항목만 재검증
8. /simplify 로 최종 정리 — Plan의 '수정 대상 파일' 테이블에 나열된 파일들을 대상으로 실행한다
9. 완료 보고서 Done_[작업명].md 파일 작성
   - 구현한 내용 요약
   - 변경된 파일 목록
   - Plan 검증 결과 요약 (3~4단계)
   - 코드 검증 결과 요약 (6~7단계)
   - 빌드/동작 확인 결과 (MCU 프로젝트는 CLI 빌드 불가 시 생략 가능)
   - 주의사항 또는 후속 작업

## 참고사항
1. Guidelines 파일명 규칙(Research_[작업명].md, Plan_[작업명].md, Done_[작업명].md)을 따른다
2. 코드 구현 완료 후 Plan 파일 체크리스트 업데이트
3. 코드 검증 완료 후 Plan 파일 체크리스트 업데이트
4. 작업 결과물(Research, Plan, Done) md 파일은 프로젝트 루트에 Markdown/ 폴더가 존재하면 그 안에 생성, 없으면 루트 폴더에 생성
5. 검증에서 동일 항목이 2회 연속 FAIL이면 사용자에게 보고하고 판단을 요청한다 (무한 루프 방지)
6. 각 단계 시작 시 `[N/9단계] 단계명 시작` 형식으로 진행 상황을 출력한다
