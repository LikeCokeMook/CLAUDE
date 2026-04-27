# CLAUDE Skills

- Embedded 기반 F/W 를 위한 작업자동화 스킬입니다.
- 추가로 Python PC App 도 지원가능.

## 설치

일반 설치
```bash
npx skills add https://github.com/LikeCokeMook/CLAUDE/ --skill <스킬명>
```

Claude Code 전용 설치
```bash
npx skills add https://github.com/LikeCokeMook/CLAUDE/ --skill <스킬명> --agent claude-code
```

---

## 스킬 목록

### kjm-team-agent-work

MCU/C 또는 Python 프로젝트의 9단계 워크플로우(Research → Plan → 코드 작성 → 검증 → 완료 보고서)를 서브에이전트로 분산 실행하는 스킬.

#### 실행 모델 (요약)

- **MUST**: 1, 2, 3, 4, 5, 6, 7, 9 단계는 `Agent` 툴로 호출한다. 메인 인라인 실행 금지.
- **MUST**: 8단계(`/simplify`)는 메인 컨텍스트가 직접 호출한다.
- **MUST**: 워크플로우 제어 로직(work.md 탐색, 신규작업 분기, 작업명·산출물 폴더 결정, 단계 진행 출력, 2회 연속 FAIL 에스컬레이션)은 메인이 수행한다.
- **MUST**: 검증 단계의 FAIL → 수정 → 재검증 루프는 서브에이전트 내부에서 닫는다. 메인은 최종 결과만 받는다.
- **MUST NOT**: 서브에이전트는 다른 스킬(`/embedded-systems`, `/python-design-patterns`, `/simplify`)을 호출하지 않는다. `references/*.md`를 Read하여 규칙을 따른다.

#### 설치

일반 설치
```bash
npx skills add https://github.com/LikeCokeMook/CLAUDE/ --skill kjm-team-agent-work
```

Claude Code 전용 설치
```bash
npx skills add https://github.com/LikeCokeMook/CLAUDE/ --skill kjm-team-agent-work --agent claude-code
```

#### 의존 스킬 사전 설치 (선택)

본 스킬의 서브에이전트는 다른 스킬을 직접 호출하지 않고 `references/*.md`를 Read하여 규칙을 따른다. 따라서 아래 두 스킬은 **필수 의존이 아니다.** 사용자가 별도 컨텍스트에서 직접 호출하려는 경우에만 설치한다.

| 스킬 | 용도 | 참고 |
|------|------|------|
| `embedded-systems` | MCU/C 코드 규칙 (사용자 직접 호출용) | [skills.sh](https://skills.sh/jeffallan/claude-skills/embedded-systems) |
| `python-design-patterns` | Python 코드 규칙 (사용자 직접 호출용) | [skills.sh](https://skills.sh/wshobson/agents/python-design-patterns) |

```bash
npx skills add https://github.com/jeffallan/claude-skills --skill embedded-systems --agent claude-code
npx skills add https://github.com/wshobson/agents --skill python-design-patterns --agent claude-code
```

---

#### 사전 준비

프로젝트 루트 또는 `Markdown/` 폴더에 `work.md` 파일을 작성한다.

```markdown
# 구현 내용
- (작업 내용을 여기에 작성)
- 기존 코드 분석이 필요 없는 신규 작업이면 "신규작업" 문구를 추가 (Research 단계 건너뜀)

## 프로젝트 타입
- MCU (STM32, FreeRTOS) / Python 중 선택

## 구현 상세 내용
1. (상세 항목 1)
2. (상세 항목 2)
```

#### 워크플로우 (9단계)

| 단계 | 작업 | 실행 위치 | `subagent_type` | `model` | 산출물 |
|------|------|-----------|-----------------|---------|--------|
| 1 | Research (신규작업이면 스킵) | 서브에이전트 | `general-purpose` | `sonnet` | `Research_[작업명].md` |
| 2 | Plan 작성 | 서브에이전트 | `general-purpose` | `opus` | `Plan_[작업명].md` |
| 3 | Plan 1차 검증 (커버리지·구체성) | 서브에이전트 | `general-purpose` | `sonnet` | Plan 수정 + 결과 리턴 |
| 4 | Plan 2차 검증 (사이드 이펙트·연동) | 서브에이전트 | `general-purpose` | `sonnet` | Plan 수정 + 결과 리턴 |
| 5 | 코드 작성 | 서브에이전트 | `general-purpose` | `sonnet` | 변경/추가 파일 |
| 6 | 코드 1차 검증 (Plan-코드 일치성) | 서브에이전트 | `general-purpose` | `opus` | 코드 수정 + 결과 리턴 |
| 7 | 코드 2차 검증 (규칙 준수) | 서브에이전트 | `general-purpose` | `opus` | 코드 수정 + 결과 리턴 |
| 8 | `/simplify` 최종 정리 | 메인 컨텍스트 | — | — | 정리된 파일 |
| 9 | Done 보고서 | 서브에이전트 | `general-purpose` | `sonnet` | `Done_[작업명].md` |

검증 단계(3, 4, 6, 7)는 각 항목을 `[OK]` 또는 `[FAIL: 이유]` 형식으로 기록하고, FAIL → 수정 → 재검증 루프를 서브에이전트 내부에서 닫는다. 동일 항목 2회 연속 FAIL 시 메인에 보고하고 사용자 판단을 요청한다.

#### 운영 규칙

- 단계 진행 출력 형식: `[N/9단계] <단계명> 시작 (실행: 서브에이전트/메인, 모델: <model>)`.
- 검증에서 동일 항목 2회 연속 FAIL → 서브에이전트가 메인에 보고 → 메인이 사용자 판단 요청. 사용자 응답 전 다음 단계 진행 금지.
- 코드 작성 중 Plan과 달라지면 `references/plan.md` 6장 절차 적용.
- 서브에이전트 호출 프롬프트 필수 포함 항목: 작업명, 프로젝트 타입, 산출물 폴더 절대경로, Read 대상 reference 절대경로, 직전 단계 산출물 절대경로, 기대 산출물 파일명/경로, 리턴 형식.
- 서브에이전트는 산출물을 파일로 저장하고, 메인에는 파일 경로 + 짧은 결과 요약만 리턴.
- 권한 안내: 최초 실행 시 단계마다 Agent 툴 권한 승인 프롬프트가 발생할 수 있다. 운용 부담 완화를 위해 `.claude/settings.json`에서 Agent 호출을 사전 허용 권장.

#### 지원 프로젝트 타입

- **MCU (STM32, FreeRTOS)** — `references/mcu.md` 코드 규칙 적용.
- **Python** — `references/python.md` 코드 규칙 적용.

#### 산출물

| 파일 | 생성 시점 |
|------|-----------|
| `Research_[작업명].md` | 1단계 완료 후 |
| `Plan_[작업명].md` | 2단계 완료 후 |
| `Done_[작업명].md` | 9단계 완료 후 |

> `Markdown/` 폴더가 프로젝트 루트에 있으면 그 안에 생성, 없으면 루트에 생성.

---

## 저장소 구조

```
CLAUDE/
└── skills/
    └── kjm-team-agent-work/
        ├── SKILL.md
        └── references/
            ├── research.md     # 코드 분석 가이드라인
            ├── plan.md         # 계획 작성 가이드라인
            ├── mcu.md          # MCU/C 코드 작성 규칙
            └── python.md       # Python 코드 작성 규칙
```
