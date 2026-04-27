# 코드 작성 가이드라인 (일반 소프트웨어)

본 문서는 MCU/C, Python을 제외한 **일반 소프트웨어 프로젝트**(TypeScript, JavaScript, Go, Rust, Java, C#, Kotlin, Swift 등)의 코드 작성 규칙이다.
언어별 관용 컨벤션이 우선이며, 본 문서는 **언어 중립적 공통 원칙**을 정의한다.

---

# Part A. 공통 원칙 (모든 언어 공통)

---

## 1. 파일 구조

### 디렉토리 구성 원칙
- 언어/프레임워크의 **표준 디렉토리 구조**를 우선 따른다
  - 예: Node.js → `src/`, `dist/`, `tests/`
  - 예: Go → `cmd/`, `internal/`, `pkg/`
  - 예: Rust → `src/`, `tests/`, `examples/`
- 기능별로 파일을 분리하되, **1 모듈 = 1 책임** 원칙을 따른다
- 진입점(entry point)과 비즈니스 로직 파일을 명확히 구분한다

### 파일 역할 분류
| 분류 | 설명 | 예시 |
|------|------|------|
| 진입점 | 프로그램 시작점 | `main.ts`, `main.go`, `main.rs`, `Program.cs` |
| 설정 | 설정값/상수 집중 관리 | `config.ts`, `config.go`, `settings.json` |
| 도메인/비즈니스 로직 | 핵심 기능 (1 기능 = 1 파일) | `user_service.ts`, `order_handler.go` |
| 인프라/어댑터 | 외부 시스템 연동 (DB, API, FS) | `db_client.ts`, `http_client.go` |
| 유틸리티 | 공통 헬퍼 | `logger.ts`, `string_utils.go` |
| 테스트 | 단위/통합 테스트 | `*.test.ts`, `*_test.go` |

### 파일 명명 규칙
- **언어 관용 컨벤션을 따른다**:
  - JavaScript/TypeScript: `kebab-case.ts` 또는 `camelCase.ts` (프로젝트 일관성 유지)
  - Go: `snake_case.go`
  - Rust: `snake_case.rs`
  - Java/Kotlin: `PascalCase.java` (1 파일 = 1 클래스)
  - C#: `PascalCase.cs`
  - Swift: `PascalCase.swift`
- **프로젝트 내 기존 파일들의 명명 패턴을 따른다**

---

## 2. 설정값 관리

### 원칙
- 튜닝 가능한 모든 설정값은 **설정 파일/모듈**에 집중 배치한다
- 소스 파일에 매직 넘버를 하드코딩하지 말 것
- 환경별 분기는 환경 변수 또는 설정 파일로 처리한다

### 설정값 위치 기준
| 종류 | 위치 |
|------|------|
| 타이밍, 임계값, 횟수, 경로 | 프로젝트 설정 모듈 (`config.ts`, `config.go` 등) |
| 환경별 민감 정보 (비밀번호, API 키, 토큰) | 환경 변수 또는 `.env` (gitignore 필수) |
| 모듈 내부 전용 상수 (외부 노출 불필요) | 해당 모듈 파일 상단 |
| 빌드 타임 상수 | 빌드 도구 설정 (Webpack, Vite, Cargo, Gradle 등) |

### 설정 모듈 작성 예시 (TypeScript)
```typescript
// ============================================================================
// 네트워크 설정
// ============================================================================

export const API_BASE_URL = process.env.API_BASE_URL ?? "https://api.example.com";
export const REQUEST_TIMEOUT_MS = 5000;
export const MAX_RETRY_COUNT = 3;

// ============================================================================
// 비즈니스 로직 설정
// ============================================================================

export const PAGE_SIZE_DEFAULT = 20;
export const SESSION_EXPIRY_HOURS = 24;
```

---

## 3. 명명 규칙

> **원칙**: 언어 관용 컨벤션을 우선한다. 아래는 일반적인 기본값이며, 언어/프로젝트 컨벤션이 다르면 그쪽을 따른다.

### 함수 / 메서드
| 언어 | 일반 함수 | 비공개 함수 |
|------|-----------|-------------|
| JS/TS | `camelCase()` | `_camelCase()` 또는 private 키워드 |
| Go | `PascalCase()` (export) / `camelCase()` (unexport) | unexport로 표현 |
| Rust | `snake_case()` | 비공개는 `pub` 미사용 |
| Java/Kotlin/C#/Swift | `camelCase()` | private 키워드 |

### 변수
| 구분 | 일반 규칙 |
|------|-----------|
| 일반 변수 | 언어 관용 (대부분 `camelCase` 또는 `snake_case`) |
| 상수 | `UPPER_SNAKE_CASE` (대부분 언어 공통) |
| 비공개 변수 | 언어별 가시성 키워드 또는 `_` 접두사 |

### 클래스 / 타입
| 구분 | 규칙 |
|------|------|
| 클래스/구조체/인터페이스 | `PascalCase` (대부분 언어 공통) |
| 열거형(Enum) 타입 | `PascalCase` |
| 열거형 값 | `UPPER_SNAKE_CASE` 또는 `PascalCase` (언어 관용) |

### 부울 변수/함수
- `is`, `has`, `can`, `should` 접두사 사용
- 예: `isReady`, `hasPermission`, `canEdit`, `shouldRetry`

---

## 4. 소스 파일 구성 순서

```
1. 파일 docstring/주석 (모듈 설명)
2. import / use / require (정렬: 표준 → 외부 → 내부)
3. 로거 초기화
4. 상수 / 타입 / 인터페이스 정의
5. 구현 (클래스 / 함수)
6. 진입점 또는 export
```

### import 정렬 원칙
- **그룹 1**: 언어 표준 라이브러리
- **그룹 2**: 외부(서드파티) 라이브러리
- **그룹 3**: 프로젝트 내부 모듈
- 그룹 사이는 빈 줄로 구분
- 그룹 내에서는 알파벳 순 권장

### 예시 (TypeScript)
```typescript
/**
 * 사용자 인증 서비스
 */

// 1. 표준 라이브러리
import { createHash } from "crypto";

// 2. 서드파티
import jwt from "jsonwebtoken";
import { z } from "zod";

// 3. 프로젝트 내부
import { API_BASE_URL } from "../config";
import { getLogger } from "../utils/logger";

// 4. 로거 초기화
const logger = getLogger("auth-service");

// 5. 상수 / 타입 정의
const TOKEN_EXPIRY_SEC = 3600;

interface AuthResult {
  token: string;
  expiresAt: Date;
}

// 6. 구현
export class AuthService {
  // ...
}
```

---

## 5. 로깅 규칙

### 원칙
- **표준 출력(`console.log`, `fmt.Println`, `System.out.println`) 대신 logger를 사용**한다
- 모든 모듈에서 모듈 단위 logger를 초기화하여 사용한다
- 디버깅용 임시 출력은 커밋 전 반드시 제거한다

### 로거 초기화 예시
```typescript
// TypeScript
const logger = getLogger(__filename);
```
```go
// Go
var logger = log.With().Str("module", "user_service").Logger()
```
```rust
// Rust (tracing)
use tracing::{debug, info, warn, error};
```

### 로그 레벨 사용 기준
| 레벨 | 용도 |
|------|------|
| `debug` / `trace` | 상태 변화, 값 변경 등 디버그 정보 |
| `info` | 주요 동작 시작/완료, 비즈니스 이벤트 |
| `warn` | 예상치 못한 상황 (동작은 계속) |
| `error` | 오류 발생 (동작 중단 가능) |
| `fatal` | 복구 불가 — 프로세스 종료 |

### 구조화 로깅 권장
- 가능한 경우 key-value 형태의 구조화 로그 사용
- 민감 정보(비밀번호, 토큰, 개인정보)는 절대 로그에 포함하지 말 것

---

## 6. 주석 / 문서화 스타일

### 공개 API 문서화
- public 함수/클래스/메서드에는 **반드시 docstring 또는 doc comment** 작성
- 언어별 표준 문서화 형식 사용:
  - TypeScript/JavaScript: JSDoc (`/** ... */`)
  - Go: 함수 위에 `// FunctionName ...` 형식
  - Rust: `///` 또는 `//!`
  - Java: Javadoc (`/** ... */`)
  - C#: XML 주석 (`/// <summary>`)

### JSDoc 예시
```typescript
/**
 * 사용자 정보를 조회한다.
 *
 * @param userId - 사용자 ID
 * @param options - 조회 옵션
 * @returns 사용자 객체. 존재하지 않으면 null
 * @throws {DatabaseError} DB 연결 실패 시
 */
async function getUser(userId: string, options?: GetUserOptions): Promise<User | null> {
  // ...
}
```

### 인라인 주석
- 한글 사용 가능 (프로젝트 컨벤션 따름)
- 자명한 코드에는 주석 불필요
- **WHY**(왜)를 설명하고 **WHAT**(무엇을)은 코드로 보여줄 것
- 비자명한 제약/우회/외부 이슈 참조 등 미래 독자가 놓치기 쉬운 맥락에만 작성

---

## 7. 에러 처리

### 원칙
- **예외를 삼키지 말 것** (`catch (e) {}` 금지)
- **구체적인 예외 타입**을 잡을 것 (포괄 `catch (Exception)` 지양)
- 복구 가능한 에러: 로그 + 재시도 또는 기본값
- 복구 불가능한 에러: 로그 + 재발생(rethrow) 또는 명시적 종료
- **사용자 입력은 반드시 검증** (시스템 경계에서)

### 언어별 패턴
- **JS/TS**: `try/catch` + 구체적 에러 클래스 + `Result<T, E>` 패턴 권장
- **Go**: 다중 리턴값 `(value, error)` 명시적 처리, 절대 `_ = err` 무시 금지
- **Rust**: `Result<T, E>` 또는 `Option<T>` 사용, `?` 연산자 활용, `unwrap()` 신중히
- **Java/Kotlin**: 체크 예외 적절히 활용, `RuntimeException` 남용 금지
- **C#**: 구체적 예외 타입, `using` 패턴으로 리소스 관리

### 예시 (TypeScript)
```typescript
try {
  const user = await db.findUser(userId);
  return user;
} catch (e) {
  if (e instanceof NotFoundError) {
    logger.info({ userId }, "User not found");
    return null;
  }
  if (e instanceof DatabaseError) {
    logger.error({ userId, err: e }, "DB query failed");
    throw e;
  }
  throw e;
}
```

---

## 8. 타입 시스템 활용

### 원칙
- 정적 타입 언어(TS, Go, Rust, Java, C#, Swift, Kotlin): **타입을 적극 활용**
  - public API 시그니처에 타입 명시
  - `any`, `interface{}`, `Object` 등 회피 가능한 곳에서 사용 금지
- 동적 타입 언어(JS): JSDoc 또는 별도 타입 시스템(TS) 도입 검토

### TypeScript 예시
```typescript
// Bad
function process(data: any): any { ... }

// Good
interface UserData { id: string; name: string; }
interface ProcessedResult { success: boolean; data: UserData; }
function process(data: UserData): ProcessedResult { ... }
```

---

## 9. 의존성 관리

### 원칙
- 의존성은 **언어/프레임워크 표준 도구**로 관리
  - JS/TS: `package.json` + `npm`/`pnpm`/`yarn`
  - Go: `go.mod` + `go get`
  - Rust: `Cargo.toml`
  - Java: Maven/Gradle
  - C#: NuGet (`*.csproj`)
- 락 파일(`package-lock.json`, `Cargo.lock`, `go.sum`)은 반드시 커밋한다
- 새 외부 라이브러리 추가 시:
  - 라이선스 확인
  - 활성 유지보수 여부 확인
  - 동등 기능을 표준 라이브러리로 해결 가능한지 먼저 검토

---

## 10. 코드 품질 규칙

### 함수 설계
- 함수 하나는 **하나의 역할**만 수행한다 (Single Responsibility)
- 함수 길이는 **약 50줄 이내** 권장. 초과 시 내부 함수로 분리
- 중첩 깊이(if/for/switch)는 **3단계 이내** 권장. 초과 시 조기 리턴(early return) 또는 함수 분리
- 파라미터 개수는 **5개 이내** 권장. 초과 시 옵션 객체/구조체로 묶기

### 파라미터 유효성 검증
- public 함수의 진입점에서 파라미터 유효성 검증
- 시스템 경계(사용자 입력, 외부 API 응답)에서 반드시 검증
- 내부 함수는 호출자가 보장하므로 생략 가능

### 매직 넘버/문자열 금지
```typescript
// Bad
if (status === 3) { ... }
if (role === "admin") { ... }

// Good
if (status === OrderStatus.Cancelled) { ... }
if (role === Role.Admin) { ... }
```

### 불변성(Immutability) 선호
- 가능하면 불변 자료구조 사용
  - TS: `readonly`, `const`, `Readonly<T>`
  - Java: `final`, `record`
  - Rust: 기본 immutable, `mut`은 명시적
- 함수에 전달된 인자를 직접 변경하지 말 것 (side effect 최소화)

---

## 11. 리소스 관리

- 파일, 네트워크 커넥션, DB 핸들 등 리소스는 **언어별 RAII 패턴**으로 관리
  - JS/TS: `try/finally` 또는 `using` (TC39 stage 3)
  - Go: `defer`
  - Rust: 자동 `Drop`
  - Java: `try-with-resources`
  - C#: `using` 문
  - Python: `with`
- **수동 close/release 누락은 리소스 누수의 주요 원인** — 자동 정리 패턴을 우선 사용

### 예시 (Go)
```go
func readFile(path string) ([]byte, error) {
    f, err := os.Open(path)
    if err != nil {
        return nil, err
    }
    defer f.Close()
    return io.ReadAll(f)
}
```

---

## 12. 테스트

### 원칙
- 비즈니스 로직 핵심 경로는 **단위 테스트** 작성
- 외부 시스템 연동은 **통합 테스트**로 검증
- 테스트 파일 명명은 언어 관용 따름:
  - JS/TS: `*.test.ts`, `*.spec.ts`
  - Go: `*_test.go`
  - Rust: `tests/` 디렉토리 또는 `#[cfg(test)] mod tests`
  - Java: `src/test/java/`
- 테스트는 **결정론적**이어야 한다 (외부 시간/네트워크/랜덤 의존 회피 또는 모킹)
- public API의 동작을 검증하고, 내부 구현 디테일에 의존하지 말 것

---

## 13. 동시성 / 비동기

### 원칙
- 공유 가변 상태(shared mutable state)는 최소화
- 동시 접근이 필요하면 언어별 안전 메커니즘 사용:
  - JS/TS: 단일 스레드 이벤트 루프 (Promise, async/await)
  - Go: 채널, mutex, `sync` 패키지
  - Rust: `Arc<Mutex<T>>`, `RwLock`, 채널, `async`
  - Java: `synchronized`, `java.util.concurrent`
  - C#: `lock`, `Task`, `SemaphoreSlim`
- async 함수는 호출 측에서 반드시 await 또는 명시적으로 fire-and-forget 처리
- **race condition, deadlock 가능성**을 코드 리뷰 시 항상 점검

---

## 14. 보안

### 원칙
- **사용자 입력은 절대 신뢰하지 말 것** — 검증/sanitize/escape 필수
- SQL 쿼리는 **반드시 파라미터화**(prepared statement) — 문자열 concat 금지
- 민감 정보(비밀번호, API 키, 토큰)는 **로그/에러 메시지/응답에 절대 포함 금지**
- 비밀번호는 항상 해시(bcrypt, argon2 등)로 저장
- HTTPS 사용, 인증 토큰은 안전한 저장소에 보관
- 외부 명령 실행(`exec`, `system`)은 입력 검증 후에만, 가능하면 회피

---

## 15. 금지 사항 (공통)

1. **설정값 하드코딩 금지** — 설정 모듈/환경 변수로 분리
2. **표준 출력 디버깅 커밋 금지** — `console.log`, `fmt.Println`, `print` 등 커밋 전 제거하고 logger로 교체
3. **포괄 catch 금지** — 구체적 예외 타입 사용
4. **예외 삼키기 금지** — 빈 catch 블록 금지, 최소한 로그 또는 rethrow
5. **wildcard import 금지** — `import *`, `using namespace` 등 회피, 명시적 import만 허용
6. **변경 가능한 전역 변수 남용 금지** — 설정 상수 외 전역 가변 상태 회피
7. **검증 없는 외부 입력 사용 금지** — 사용자 입력, 외부 API 응답은 반드시 검증
8. **민감 정보 하드코딩 금지** — 코드/설정 파일에 비밀번호, API 키, 토큰을 직접 쓰지 말 것
9. **dead code 커밋 금지** — 사용하지 않는 import, 변수, 함수는 제거 (주석 처리한 코드 블록도 제거)

---

## 16. 버전 관리

### 패키지 버전
- `package.json`, `Cargo.toml`, `go.mod` 등 패키지 매니페스트에 버전 명시
- **Semantic Versioning(SemVer)** 준수: `MAJOR.MINOR.PATCH`
- 기능 추가/변경 시 적절한 버전 증가:
  - 호환성 깨짐 → MAJOR
  - 기능 추가 (호환) → MINOR
  - 버그 수정 → PATCH

### 변경 이력
- `CHANGELOG.md` 또는 git tag로 변경 이력 관리 권장

---

# Part B. 새 모듈 추가 체크리스트

| 상태 | 표시 | 의미 |
|------|------|------|
| 미완료 | `- ⬜` | 아직 시작 안 함 |
| 진행 중 | `- ⏳` | 작업 중 |
| 완료 | `- ✅` | 완료 |
| 제외/실패 | `- ❌` | 기각 또는 생략 |

### 파일 생성
- ⬜ 언어/프로젝트 표준 위치에 파일 생성
- ⬜ 파일 docstring / module 주석 작성

### 필수 구현
- ⬜ logger 초기화 추가
- ⬜ 설정값이 필요하면 설정 모듈에 상수 추가
- ⬜ public API에 타입 명시 (정적 타입 언어) 및 docstring 작성
- ⬜ 에러 처리 (구체적 예외 타입, 빈 catch 금지)

### 의존성
- ⬜ 새 외부 라이브러리 사용 시 패키지 매니페스트(`package.json` 등)에 추가
- ⬜ 락 파일 갱신 후 커밋
- ⬜ import 순서 준수 (표준 → 서드파티 → 프로젝트 내부)

### 테스트
- ⬜ 핵심 비즈니스 로직 단위 테스트 작성
- ⬜ 외부 의존성은 모킹/스텁 처리

### 보안 검토
- ⬜ 사용자 입력 검증 추가
- ⬜ 민감 정보 노출 여부 점검 (로그, 에러 메시지)

### 빌드 / 정적 분석
- ⬜ 빌드/타입체크 통과 (`tsc`, `go build`, `cargo build` 등)
- ⬜ 린터/포매터 통과 (`eslint`, `gofmt`, `clippy`, `prettier` 등)
- ⬜ 테스트 통과
