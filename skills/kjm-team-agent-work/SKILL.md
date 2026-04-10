---
name: kjm-team-agent-work
description: MCU/C 또는 Python 프로젝트에서 Research → Plan → 코드 작성 → 검증 → 완료 보고서까지 9단계 팀 에이전트 워크플로우를 수행한다. work.md 파일을 읽어 작업 내용을 파악한 후 진행한다.
metadata:
  author: kjm
  version: "1.0.0"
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

4. work.md가 있고 내용이 있으면 아래 작업 방식을 따른다.

---

# 작업 형태
- 각 단계는 순차적으로 진행한다. 단, 코드 작성 시 서로 독립적인 파일은 병렬로 작성할 수 있다.

## 작업 방식
1. 구현내용에 "신규작업" 문구가 없으면, `references/research.md` 를 Read한 후 구현내용을 참고하여 현재 해당 기능 구현 사항을 파악하고 Research_[작업명].md 파일을 작성한다. 있으면 이 단계를 건너뛴다.
2. Reference Guide 테이블에 따라 해당 파일들을 Read한 후, Research_[작업명].md를 참고하여 플랜을 작성한다
   - MCU 프로젝트인 경우 /embedded-systems 스킬 코드 규칙 추가 적용
   - Python 프로젝트인 경우 /python-design-patterns 스킬 코드 규칙 추가 적용
3. 작성된 Plan 1차 검증: Plan이 구현 내용을 빠짐없이 커버하는지, 파일/함수 단위로 구체적인지 확인
4. 작성된 Plan 2차 검증: 사이드 이펙트, 누락된 extern/include/초기화 호출, RTOS의 경우 공유자원 보호 여부 확인
5. 위에서 작성된 Plan 파일을 참고하여 코드를 작성 (2단계에서 Read한 코드 규칙 준수)
   - MCU 프로젝트인 경우 /embedded-systems 스킬 사용
   - Python 프로젝트인 경우 /python-design-patterns 스킬 사용
6. 코드 1차 검증: Plan 체크리스트 항목과 실제 구현이 일치하는지 확인, 함수 시그니처/호출부/선언부 불일치 확인
7. 코드 2차 검증: 코드 작성 규칙 준수 여부 검토
   - MCU/C 프로젝트: LOG_TAG 정의, 로그 형식(\r\n), device_setting.h 매크로 사용, HAL 리턴값 확인
   - Python 프로젝트: logger 초기화, docstring/타입 힌트, config.py 상수 사용, 예외 처리 패턴
8. /simplify 로 최종 정리 — 이번 작업에서 변경/추가된 파일만 대상으로 한다
9. 완료 보고서 Done_[작업명].md 파일 작성
   - 구현한 내용 요약
   - 변경된 파일 목록
   - 테스트/검증 결과
   - 주의사항 또는 후속 작업

## 참고사항
1. Guidelines 파일명 규칙(Research_[작업명].md, Plan_[작업명].md, Done_[작업명].md)을 따른다
2. 코드 구현 완료 후 Plan 파일 체크리스트 업데이트
3. 코드 검증 완료 후 Plan 파일 체크리스트 업데이트
4. 작업 결과물(Research, Plan, Done) md 파일은 프로젝트 루트에 Markdown/ 폴더가 존재하면 그 안에 생성, 없으면 루트 폴더에 생성
