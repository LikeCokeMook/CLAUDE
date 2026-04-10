# 코드 작성 가이드라인 (Python)

본 문서는 Python 프로젝트의 코드 작성 규칙이다.
주로 도구, 스크립트, 자동화, 데이터 처리 등의 용도에 적용한다.

---

## 1. 파일 구조

### 디렉토리 구성
```
project_root/
├── main.py              # 진입점
├── config.py            # 설정값 집중 관리
├── requirements.txt     # 의존성
├── modules/             # 기능별 모듈
│   ├── __init__.py
│   ├── sensor_reader.py
│   └── data_parser.py
├── utils/               # 공통 유틸리티
│   ├── __init__.py
│   ├── logger.py
│   └── serial_helper.py
└── tests/               # 테스트
    └── test_sensor_reader.py
```

### 파일 명명 규칙
- **snake_case** 사용 (소문자 + 언더스코어)
- 예: `serial_reader.py`, `data_parser.py`, `config.py`

### 파일 역할 분류
| 분류 | 설명 | 예시 |
|------|------|------|
| 진입점 | 프로그램 시작점 | `main.py` |
| 설정 | 설정값/상수 집중 관리 | `config.py` |
| 기능 모듈 | 개별 기능 단위 (1 기능 = 1 파일) | `sensor_reader.py` |
| 유틸리티 | 로깅, 시리얼 헬퍼 등 공통 기능 | `logger.py`, `serial_helper.py` |
| 테스트 | 단위/통합 테스트 | `test_sensor_reader.py` |

---

## 2. 설정값 관리

### 원칙
- 튜닝 가능한 모든 설정값은 `config.py`에 집중 배치
- 소스 파일에 매직 넘버를 하드코딩하지 말 것
- 환경별 분기가 필요하면 환경 변수 또는 `.env` 파일 활용

### config.py 작성 규칙
```python
# ==============================================================================
# 시리얼 통신 설정
# ==============================================================================

SERIAL_PORT = "COM3"
SERIAL_BAUDRATE = 115200
SERIAL_TIMEOUT_SEC = 2.0  # 읽기 타임아웃 (초)

# ==============================================================================
# 데이터 처리 설정
# ==============================================================================

SAMPLE_COUNT = 100         # 수집할 샘플 수
POLLING_INTERVAL_SEC = 0.5 # 폴링 주기 (초)
MAX_RETRY_COUNT = 3        # 통신 재시도 횟수
```

### 설정값 위치 기준
| 종류 | 위치 |
|------|------|
| 타이밍, 임계값, 횟수, 경로 | `config.py` |
| 환경별 민감 정보 (비밀번호, API 키) | `.env` 파일 (gitignore) |
| 모듈 내부 상수 (외부 노출 불필요) | 해당 모듈 파일 상단 |

---

## 3. 명명 규칙

### 함수 / 메서드
| 구분 | 규칙 | 예시 |
|------|------|------|
| 일반 함수 | `snake_case()` | `read_sensor()`, `parse_data()` |
| 비공개 함수 | `_snake_case()` | `_validate_input()`, `_calc_checksum()` |
| 클래스 메서드 | `snake_case()` | `self.connect()`, `self.read_data()` |

### 변수
| 구분 | 규칙 | 예시 |
|------|------|------|
| 일반 변수 | `snake_case` | `sample_count`, `timeout_sec` |
| 상수 | `UPPER_CASE` | `MAX_RETRY_COUNT`, `SERIAL_BAUDRATE` |
| 비공개 변수 | `_snake_case` | `_buffer`, `_connection` |

### 클래스 / 타입
| 구분 | 규칙 | 예시 |
|------|------|------|
| 클래스 | `PascalCase` | `SensorReader`, `DataParser` |
| Enum | `PascalCase` | `SensorType`, `ConnectionState` |
| Enum 값 | `UPPER_CASE` | `SensorType.TEMPERATURE`, `ConnectionState.CONNECTED` |

---

## 4. 소스 파일 구성 순서

```python
"""
모듈 설명 (docstring)
"""

# 1. 표준 라이브러리
import os
import time
from enum import Enum

# 2. 서드파티 라이브러리
import serial
import numpy as np

# 3. 프로젝트 내부 모듈
from config import SERIAL_PORT, SERIAL_BAUDRATE
from utils.logger import get_logger

# 4. 로거 초기화
logger = get_logger(__name__)

# 5. 상수 / 타입 정의
class SensorState(Enum):
    IDLE = 0
    READING = 1
    ERROR = 2

# 6. 클래스 또는 함수 구현
class SensorReader:
    ...

# 7. 메인 실행 (진입점인 경우)
if __name__ == "__main__":
    main()
```

---

## 5. 로깅 규칙

### 로거 초기화 패턴
- 모든 모듈에서 `logger = get_logger(__name__)` 사용
- `print()` 대신 `logger` 사용 (디버깅 중 임시 print는 허용하되 커밋 전 제거)

```python
from utils.logger import get_logger

logger = get_logger(__name__)

logger.debug("Temperature: %d C", temp)
logger.info("Calibration complete")
logger.warning("Unexpected value: %d", value)
logger.error("Serial read failed: %s", str(e))
```

### 로그 레벨 사용 기준
| 레벨 | 용도 |
|------|------|
| `debug` | 상태 변화, 값 변경 등 디버그 정보 |
| `info` | 주요 동작 시작/완료 |
| `warning` | 예상치 못한 상황 (동작은 계속) |
| `error` | 오류 발생 (동작 중단 가능) |

---

## 6. 주석 / Docstring 스타일

### 함수 docstring
```python
def read_sensor(port: str, timeout: float = 2.0) -> dict:
    """
    센서 데이터를 읽어 딕셔너리로 반환한다.

    Args:
        port: 시리얼 포트 (예: "COM3")
        timeout: 읽기 타임아웃 (초)

    Returns:
        센서 데이터 딕셔너리 {"temperature": float, "humidity": float}

    Raises:
        serial.SerialException: 포트 열기 실패 시
    """
```

### 인라인 주석
- 한글 사용
- 복잡한 로직에만 주석 (자명한 코드에는 불필요)

---

## 7. 에러 처리

```python
try:
    data = sensor.read()
except serial.SerialTimeoutException:
    logger.warning("Read timeout - retrying")
except serial.SerialException as e:
    logger.error("Serial error: %s", e)
    raise
```

### 원칙
- 예외를 삼키지 말 것 (`except: pass` 금지)
- 복구 가능한 에러: 로그 + 재시도 또는 기본값
- 복구 불가능한 에러: 로그 + `raise`
- 구체적인 예외 타입을 잡을 것 (맨 `Exception` 지양)

---

## 8. 타입 힌트

```python
from typing import Optional

def connect(port: str, baudrate: int = 115200) -> bool:
    ...

def read_data(count: int) -> list[float]:
    ...

def find_device(name: str) -> Optional[str]:
    ...
```

---

## 9. 프로젝트 환경

### 가상환경 (venv)
- 프로젝트별로 반드시 **가상환경**을 사용한다
- `.gitignore`에 `venv/` 추가

### 파일 인코딩
- 모든 `.py` 파일은 **UTF-8** 인코딩 사용
- 파일 읽기/쓰기 시 인코딩을 명시

```python
with open("data.csv", "r", encoding="utf-8") as f:
    data = f.read()
```

### CLI 인자 처리
- 커맨드라인 인자가 필요한 스크립트는 `argparse` 사용
- `sys.argv` 직접 파싱 금지

---

## 10. 시리얼 / 하드웨어 통신 패턴

MCU와 연동하는 Python 스크립트에 적용한다.

### 재시도 패턴
```python
def read_with_retry(ser: serial.Serial, size: int) -> bytes:
    for attempt in range(MAX_RETRY_COUNT):
        try:
            data = ser.read(size)
            if len(data) == size:
                return data
            logger.warning("Incomplete read: %d/%d bytes (attempt %d)",
                          len(data), size, attempt + 1)
        except serial.SerialTimeoutException:
            logger.warning("Timeout (attempt %d/%d)", attempt + 1, MAX_RETRY_COUNT)
    raise IOError(f"Read failed after {MAX_RETRY_COUNT} attempts")
```

### 리소스 정리
- `with` 문 또는 `try/finally`로 시리얼 포트를 반드시 닫는다

---

## 11. 코드 품질 규칙

- 함수 하나는 **하나의 역할**만 수행한다
- 함수 길이는 **약 50줄 이내** 권장
- 중첩 깊이(if/for)는 **3단계 이내** 권장

---

## 12. 금지 사항

1. **설정값 하드코딩 금지** — `config.py`에 상수로 정의
2. **print 디버깅 커밋 금지** — 커밋 전 제거하고 `logger`로 교체
3. **맨 Exception catch 금지** — 구체적 예외 타입 사용
4. **예외 삼키기 금지** — `except: pass` 사용 금지
5. **import * 금지** — 명시적 import만 허용
6. **전역 변수 남용 금지** — 설정 상수 외에 변경 가능한 전역 변수 사용 지양

---

## 13. 새 모듈 추가 체크리스트

| 상태 | 표시 | 의미 |
|------|------|------|
| 미완료 | `- ⬜` | 아직 시작 안 함 |
| 진행 중 | `- ⏳` | 작업 중 |
| 완료 | `- ✅` | 완료 |
| 제외/실패 | `- ❌` | 기각 또는 생략 |

### 파일 생성
- ⬜ `modules/모듈명.py` 또는 적절한 디렉토리에 파일 생성
- ⬜ 모듈 docstring 작성

### 필수 구현
- ⬜ `logger = get_logger(__name__)` 추가
- ⬜ 설정값이 필요하면 `config.py`에 상수 추가
- ⬜ 함수/메서드에 타입 힌트와 docstring 작성

### 의존성
- ⬜ 새 외부 라이브러리 사용 시 `requirements.txt`에 추가
- ⬜ import 순서 준수 (표준 → 서드파티 → 프로젝트 내부)

### 테스트
- ⬜ 필요 시 `tests/test_모듈명.py` 생성
