# 코드 작성 가이드라인 (MCU / C언어)

본 문서는 MCU 임베디드 펌웨어(C언어) 프로젝트의 코드 작성 규칙이다.
베어메탈 및 FreeRTOS 기반 프로젝트 모두에 적용한다.
새 프로젝트를 구성할 때 이 가이드라인을 기반으로 코드를 작성한다.

---

# Part A. 공통 규칙 (베어메탈 / RTOS 공통)

---

## 1. 파일 구조

### 디렉토리 구성
- **헤더 파일**: `GnK/source/inc/*.h`
- **소스 파일**: `GnK/source/src/*.c`
- 기능별로 `.c` / `.h` 1:1 쌍으로 파일 분리

### 파일 명명 규칙
- **snake_case** 사용 (소문자 + 언더스코어)
- 예: `app_control.c`, `motor_driver.c`, `temp_sensor.h`

### 파일 역할 분류
| 분류 | 설명 | 예시 |
|------|------|------|
| 하드웨어 드라이버 | 개별 IC/센서 제어 (1 IC = 1 파일) | `motor_driver.c`, `adc_sensor.c` |
| 상태 관리 | 전역 상태 구조체 관리 | `app_state.c` |
| 애플리케이션 로직 | 키 이벤트, 화면 전환, 비즈니스 로직 | `app_control.c` |
| 설정값 (헤더 전용) | 시스템 전체 설정 매크로 집합 | `device_setting.h` |
| 에러 코드 (헤더 전용) | 에러 코드 열거형 정의 | `error_code.h` |
| 유틸리티 | 로깅, 셸, I2C 헬퍼 등 공통 기능 | `log.c`, `shell.c` |

---

## 2. 설정값 관리

### 원칙
- 타이밍, 임계값, 횟수 등 **튜닝 가능한 모든 설정 매크로**는 반드시 `device_setting.h`에 집중 배치
- 소스 파일(.c)에 매직 넘버를 하드코딩하지 말 것
- 테스트/디버그용 매크로(`TEST_*`)도 `device_setting.h`에 배치

### 설정값 위치 기준
| 종류 | 위치 |
|------|------|
| 타이밍, 임계값, 횟수, 테스트 플래그 | `device_setting.h` |
| 하드웨어 I2C 주소, 레지스터 정의 | 해당 드라이버 헤더 |
| 이벤트 플래그 비트 정의 | 해당 모듈 헤더 |
| 에러 코드 | `error_code.h` |

### device_setting.h 작성 규칙
- 기능 섹션별로 구분선 사용
- 각 매크로에 단위와 의미를 주석으로 명시

```c
/* ============================================================================
 * 모터 설정
 * ============================================================================ */

#define MOTOR_HOME_POSITION          1   // 기본 홈 포지션 센서 번호
#define MOTOR_STEPS_PER_CYCLE       20   // 1사이클당 이동 스텝 수

/* ============================================================================
 * 키 입력 설정
 * ============================================================================ */

#define DEBOUNCE_TIME_MS            50   // 디바운싱 시간 (ms)
#define LONG_PRESS_TIME_MS        1000   // 롱 프레스 판정 시간 (ms)
```

---

## 3. 명명 규칙

### 함수
| 구분 | 규칙 | 예시 |
|------|------|------|
| 공개 함수 | `모듈명_PascalCase()` | `AppState_Init()`, `Motor_GetStatus()` |
| 정적(내부) 함수 | `snake_case()` | `update_home_ui()`, `calc_ontime_ms()` |
| 인터럽트 핸들러 | 벤더 API 규칙 준수 | `HAL_GPIO_EXTI_Callback()` (STM32) 등 |

> **금지**: 공개 함수에 snake_case 사용 금지. 반드시 `모듈명_PascalCase()` 형태를 따를 것.

### 변수
| 구분 | 규칙 | 예시 |
|------|------|------|
| 정적 전역 변수 | `g_snake_case` | `g_app_state`, `g_step_count` |
| 지역 변수 | `snake_case` | `ontime_ms`, `step_count` |
| volatile 플래그 | `static volatile bool g_snake_case` | `g_busy`, `g_flag_ready` |

### 타입 정의
| 구분 | 규칙 | 예시 |
|------|------|------|
| 열거형 타입 | `PascalCase_t` | `MotorState_t`, `SensorType_t` |
| 열거형 값 | `UPPER_CASE` | `MOTOR_STATE_IDLE`, `SENSOR_TYPE_TEMP` |
| 구조체 타입 | `PascalCase_t` | `AppState_t`, `MotorStatus_t` |
| 매크로 상수 | `UPPER_CASE` | `DEBOUNCE_TIME_MS`, `MAX_RETRY_COUNT` |

---

## 4. 소스 파일 구성 순서

### 인클루드 순서 규칙
- **1순위**: 자기 헤더 (`#include "motor_driver.h"`)
- **2순위**: 프로젝트 헤더 (`#include "device_setting.h"`, `#include "log.h"`)
- **3순위**: 표준 라이브러리 (`#include <string.h>`, `#include <stdbool.h>`)

```c
/* 1. 인클루드 (자기 헤더 → 프로젝트 헤더 → 표준 라이브러리) */
#include "motor_driver.h"
#include "device_setting.h"
#include "log.h"
#include <string.h>

/* 2. LOG_TAG 정의 */
#define LOG_TAG "MOTOR"

/* 3. 상수 테이블 / LUT */
static const uint16_t ONTIME_LUT[...] = { ... };

/* 4. 정적 전역 변수 */
static MotorState_t g_state = MOTOR_STATE_IDLE;

/* 5. 정적(내부) 함수 구현 */
static uint16_t calc_ontime_ms(...) { ... }

/* 6. 공개 API 구현 */
void Motor_Init(void) { ... }

/* 7. (RTOS 사용 시) 태스크 / 콜백 */
```

각 섹션은 아래 형태의 구분선으로 분리한다:
```c
/* ============================================================================
 * 섹션 제목
 * ============================================================================ */
```

---

## 5. 헤더 파일 구성 순서

```c
/* 1. 인클루드 가드 */
#ifndef INC_MODULE_NAME_H_
#define INC_MODULE_NAME_H_

/* 2. 인클루드 */
#include "main.h"
#include <stdbool.h>

/* 3. 매크로 상수 */
#define MODULE_MAX_RETRY  3

/* 4. 열거형 / 구조체 정의 */
typedef enum { ... } ModuleState_t;
typedef struct { ... } ModuleStatus_t;

/* 5. extern 변수 선언 */

/* 6. 함수 프로토타입 */
void Module_Init(void);

/* 7. 인클루드 가드 종료 */
#endif /* INC_MODULE_NAME_H_ */
```

---

## 6. 로깅 규칙

### 원칙
- LOG 시스템이 있을경우 적용

### LOG_TAG 패턴
- 모든 소스 파일 상단에 `#define LOG_TAG "모듈명"` 정의
- 로그 매크로는 항상 `_T` (태그 포함) 버전 사용
- 문자열 끝에 항상 `\r\n` 포함

```c
#define LOG_TAG "SENSOR"

LOGD_T(LOG_TAG, "Temperature: %d C\r\n", temp);
LOGI_T(LOG_TAG, "Calibration complete\r\n");
LOGW_T(LOG_TAG, "Unexpected value: %d\r\n", value);
LOGE_T(LOG_TAG, "I2C read failed\r\n");
```

### 로그 레벨 사용 기준
| 레벨 | 용도 |
|------|------|
| `LOGD_T` | 상태 변화, 값 변경 등 디버그 정보 |
| `LOGI_T` | 주요 동작 시작/완료 |
| `LOGW_T` | 예상치 못한 상황 (동작은 계속) |
| `LOGE_T` | 오류 발생 (동작 중단 가능) |

---

## 7. 주석 스타일

### 섹션 구분선
```c
/* ============================================================================
 * 섹션 제목
 * ============================================================================ */
```

### 함수 설명 (Doxygen)
```c
/**
 * @brief 센서 데이터 읽기
 * @param data: 데이터를 저장할 구조체 포인터
 * @retval 벤더 상태 타입 (예: HAL_StatusTypeDef)
 */
```

### 인라인 주석
- 한글 사용
- 변수/매크로 뒤에 `//` 주석으로 단위와 의미 설명

```c
#define POLLING_INTERVAL_MS  100  // 센서 폴링 주기 (ms)
#define MAX_RETRY_COUNT        3  // 통신 재시도 횟수
```

---

## 8. GPIO 제어 규칙

> 아래는 STM32 HAL 예시이며, 다른 벤더(GD32, TI, ESP32 등)에서는 해당 벤더의 GPIO API를 사용한다.

### Active LOW 신호
- ON: `GPIO_PIN_RESET`, OFF: `GPIO_PIN_SET`
- 주석으로 Active LOW 여부를 반드시 명시

```c
// LED ON - Active LOW: RESET=ON
HAL_GPIO_WritePin(LED_GPIO_Port, LED_Pin, GPIO_PIN_RESET);
// LED OFF - Active LOW: SET=OFF
HAL_GPIO_WritePin(LED_GPIO_Port, LED_Pin, GPIO_PIN_SET);
```

### 전원 Enable 신호
- 전원 ON: `GPIO_PIN_SET`, 전원 OFF: `GPIO_PIN_RESET`

```c
HAL_GPIO_WritePin(PWR_EN_GPIO_Port, PWR_EN_Pin, GPIO_PIN_SET);    // 전원 ON
HAL_GPIO_WritePin(PWR_EN_GPIO_Port, PWR_EN_Pin, GPIO_PIN_RESET);  // 전원 OFF
```

---

## 9. 에러 코드 체계

- `error_code.h`에 카테고리별 1000 단위 번호 대역으로 정의
- 새 카테고리 추가 시 다음 1000 대역 사용

```c
typedef enum {
    /* 하드웨어 에러 (1xxx) */
    ERROR_CODE_SENSOR_NOT_FOUND   = 1001,
    ERROR_CODE_MOTOR_FAULT        = 1002,
    /* 통신 에러 (2xxx) */
    ERROR_CODE_I2C_TIMEOUT        = 2001,
    ERROR_CODE_SPI_FAIL           = 2002,
    /* 상태 에러 (3xxx) */
    ERROR_CODE_INVALID_STATE      = 3001,
    ERROR_CODE_RESOURCE_EXHAUSTED = 3002,
} ErrorCode_t;
```

---

## 10. 조건부 컴파일

### 테스트/디버그 기능 분기
- `device_setting.h`에 `#define TEST_기능명 1` 정의
- 소스에서 `#if` / `#else` / `#endif`로 분기
- **`#else` 블록에 기존 코드 원본을 반드시 보존**할 것

```c
/* device_setting.h */
#define TEST_CONTINUOUS_MODE  1

/* app_control.c */
static void handle_start_button(void)
{
#if TEST_CONTINUOUS_MODE
    // 테스트용 연속 동작 로직
#else
    // 기존 1회 동작 로직 (원본 보존)
#endif
}
```

---

## 11. 코드 품질 규칙

### 함수 설계
- 함수 하나는 **하나의 역할**만 수행한다
- 함수 길이는 **화면 1~2페이지(약 50~80줄)** 이내를 권장. 초과 시 내부 함수로 분리
- 중첩 깊이(if/for/switch)는 **3단계 이내**를 권장. 초과 시 조기 리턴 또는 함수 분리

### 파라미터 유효성 검증
- **공개 함수**의 진입점에서 파라미터 범위를 체크한다
- 내부(정적) 함수는 호출자가 보장하므로 생략 가능

```c
void StepMotor_SetStepsPerDot(uint16_t steps) {
    if (steps == 0 || steps > 200) {
        LOGE_T(LOG_TAG, "Invalid steps: %d (valid: 1-200)\r\n", steps);
        return;
    }
    g_motor_steps_per_dot = steps;
}
```

### 리턴값 처리
- 벤더 API 함수(HAL 등), I2C/SPI 통신 등의 **리턴값은 반드시 확인**한다
- 무시할 경우 `(void)` 캐스트로 의도를 명시

```c
if (HAL_I2C_Master_Transmit(&hi2c1, addr, data, len, 100) != HAL_OK) {
    LOGE_T(LOG_TAG, "I2C transmit failed\r\n");
    return false;
}

(void)HAL_GPIO_ReadPin(PORT, PIN);
```

### 매직 넘버 금지
```c
// 나쁜 예
if (state == 3) { ... }

// 좋은 예
if (state == MOTOR_STATE_ERROR) { ... }
```

---

## 12. 금지 사항 (공통)

1. **설정값 하드코딩 금지** — 타이밍, 횟수 등 수치를 소스 파일에 직접 쓰지 말 것. 반드시 `device_setting.h`에 매크로로 정의
2. **generated 파일 수정 금지** — CubeMX 등 코드 생성 도구가 만든 파일은 직접 수정하지 말 것. USER CODE 블록 내에서만 작성
3. **공개 함수에 snake_case 금지** — 반드시 `모듈명_PascalCase()` 형태
4. **로그 태그 누락 금지** — 모든 `.c` 파일에 `LOG_TAG` 정의 필수

---

## 13. 버전 관리

### SYSTEM_VERSION 매크로
- `device_setting.h`의 **시스템 정보** 섹션에 `SYSTEM_VERSION` 매크로를 정의한다
- 형식: 3자리 숫자 문자열 (예: `"001"`, `"012"`, `"100"`)

```c
#define SYSTEM_VERSION  "001"   // 펌웨어 버전 (3자리)
```

### 버전 변경 규칙
- 기능 추가/변경 시 버전 번호를 증가시킨다
- 버전 매크로는 `device_setting.h` 외의 파일에 정의하지 않는다

---

# Part B. 베어메탈 전용 규칙

> FreeRTOS 없이 `main()` 루프 + 인터럽트로 동작하는 프로젝트에 적용한다.

---

## B1. 메인 루프 구조

```c
int main(void)
{
    HAL_Init();
    SystemClock_Config();
    Peripheral_Init();

    Module_Init();
    LOGI_T(LOG_TAG, "System started\r\n");

    for (;;) {
        Module_Process();
        AnotherModule_Process();
    }
}
```

- 각 모듈은 `모듈명_Process()` 폴링 함수를 제공
- 블로킹 지연 최소화, 타이머 기반 비블로킹 처리 권장

---

## B2. 상태 관리

- ISR에서 접근하는 변수는 반드시 `volatile` 선언

```c
static volatile bool g_timer_expired = false;

void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim) {
    g_timer_expired = true;
}
```

---

## B3. ISR 처리 원칙

- ISR 내부는 **최소 작업만** 수행 (플래그 설정, 버퍼 저장)
- 실제 처리는 메인 루프의 `_Process()` 함수에서 수행

---

## B4. 소프트웨어 타이머 패턴 (비블로킹)

```c
static uint32_t g_last_tick = 0;

void Sensor_Process(void) {
    uint32_t now = System_GetTick();
    if (now - g_last_tick >= POLLING_INTERVAL_MS) {
        g_last_tick = now;
        Sensor_ReadData();
    }
}
```

---

# Part C. FreeRTOS 전용 규칙

> FreeRTOS(CMSIS-RTOS v2) 기반 멀티태스크 프로젝트에 적용한다.

---

## C1. 태스크 구조

```c
void ModuleTask(void *argument)
{
    Module_Init();
    LOGI_T(LOG_TAG, "Task started\r\n");

    for (;;) {
        switch (state) {
            case STATE_IDLE:
                break;
            case STATE_ACTIVE:
                break;
        }
        Watchdog_Feed(WD_BIT_MODULE);
    }
}
```

---

## C2. 태스크 간 통신 방식

| 방식 | 용도 |
|------|------|
| 메시지 큐 (`osMessageQueue`) | 커맨드/이벤트 전달 |
| 세마포어 (`osSemaphore`) | 완료 통보 (1:1) |
| 이벤트 플래그 (`osEventFlags`) | 다중 이벤트 OR 대기 |
| 뮤텍스 (`osMutex`) | 공유 자원 보호 |

---

## C3. FreeRTOS 핸들 선언 위치

### 여러 모듈이 공유하는 핸들
- **생성**: `app_freertos.c`
- **extern 선언**: 해당 모듈의 헤더 파일

### 모듈 내부 전용 핸들
- **생성**: 해당 모듈의 `.c` 파일에 `static`으로 선언

---

## C4. 상태 관리 (멀티태스크)

```c
void AppState_GetCurrent(AppState_t *state) {
    osMutexAcquire(stateMutexHandle, osWaitForever);
    memcpy(state, &g_app_state, sizeof(AppState_t));
    osMutexRelease(stateMutexHandle);
}

void AppState_SetLevel(uint8_t level) {
    osMutexAcquire(stateMutexHandle, osWaitForever);
    g_app_state.level = level;
    osMutexRelease(stateMutexHandle);
}
```

---

## C5. 금지 사항 (FreeRTOS 추가)

5. **뮤텍스 없는 공유 데이터 접근 금지** — 여러 태스크가 접근하는 구조체는 반드시 뮤텍스 보호

---

# Part D. 새 모듈 추가 체크리스트

> **MCU 프로젝트 검증:** CLI 빌드가 불가한 MCU 프로젝트는 빌드/테스트 검증 단계를 생략할 수 있다. STM32CubeIDE 등 전용 IDE에서 수동 확인한다.

| 상태 | 표시 | 의미 |
|------|------|------|
| 미완료 | `- ⬜` | 아직 시작 안 함 |
| 진행 중 | `- ⏳` | 작업 중 |
| 완료 | `- ✅` | 완료 |
| 제외/실패 | `- ❌` | 기각 또는 생략 |

### 파일 생성
- ⬜ `GnK/source/inc/모듈명.h` 헤더 파일 생성
- ⬜ `GnK/source/src/모듈명.c` 소스 파일 생성

### 필수 구현
- ⬜ `#define LOG_TAG "모듈명"` 추가
- ⬜ `모듈명_Init()` 초기화 함수 구현
- ⬜ 설정 매크로가 필요하면 `device_setting.h`에 섹션 추가

### 베어메탈인 경우
- ⬜ `모듈명_Process()` 폴링 함수 구현
- ⬜ `main.c`의 메인 루프에 `모듈명_Process()` 호출 추가

### FreeRTOS인 경우
- ⬜ `app_freertos.c`에 태스크/큐/세마포어 핸들 생성
- ⬜ 모듈 헤더에 `extern` 선언 추가
- ⬜ `Watchdog_Feed(WD_BIT_모듈명)` 호출 추가
- ⬜ `watchdog.h`에 `WD_BIT_모듈명` 비트 등록

### 버전 관리
- ⬜ `device_setting.h`에 `SYSTEM_VERSION` 확인/업데이트

### 에러 처리
- ⬜ 새 에러 코드가 필요하면 `error_code.h`에 해당 카테고리 번호 대역으로 추가
