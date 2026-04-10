# CLAUDE Skills

KJM이 만든 Claude Code 전용 스킬 모음입니다.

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

MCU/C 또는 Python 프로젝트에서 **Research → Plan → 코드 작성 → 검증 → 완료 보고서**까지 9단계 팀 에이전트 워크플로우를 수행하는 스킬.

#### 설치

일반 설치
```bash
npx skills add https://github.com/LikeCokeMook/CLAUDE/ --skill kjm-team-agent-work
```

Claude Code 전용 설치
```bash
npx skills add https://github.com/LikeCokeMook/CLAUDE/ --skill kjm-team-agent-work --agent claude-code
```

#### 의존 스킬 사전 설치

이 스킬은 아래 두 스킬을 내부적으로 사용하므로 **먼저 설치**해야 한다.

| 스킬 | 용도 | 참고 |
|------|------|------|
| `embedded-systems` | MCU/C 프로젝트 코드 규칙 적용 | [skills.sh](https://skills.sh/jeffallan/claude-skills/embedded-systems) |
| `python-design-patterns` | Python 프로젝트 코드 규칙 적용 | [skills.sh](https://skills.sh/wshobson/agents/python-design-patterns) |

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

| 단계 | 내용 |
|------|------|
| 1. Research | 현재 코드 분석 → `Research_[작업명].md` 작성 (신규작업이면 생략) |
| 2. Plan | 구현 계획 수립 → `Plan_[작업명].md` 작성 |
| 3. Plan 1차 검증 | 구현 내용 커버 여부, 파일/함수 단위 구체성 확인 |
| 4. Plan 2차 검증 | 사이드 이펙트, extern/include/초기화 누락, 공유자원 보호 확인 |
| 5. 코드 작성 | Plan 기반 코드 구현 |
| 6. 코드 1차 검증 | Plan 체크리스트 vs 실제 구현 일치 여부 확인 |
| 7. 코드 2차 검증 | 코드 작성 규칙 준수 여부 검토 |
| 8. 최종 정리 | `/simplify` 로 변경/추가된 파일 정리 |
| 9. 완료 보고서 | `Done_[작업명].md` 작성 |

#### 지원 프로젝트 타입

- **MCU (STM32, FreeRTOS)** — `references/mcu.md` 코드 규칙 적용, `/embedded-systems` 스킬 연계
- **Python** — `references/python.md` 코드 규칙 적용, `/python-design-patterns` 스킬 연계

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
