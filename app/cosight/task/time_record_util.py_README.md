# Python 스크립트: `app/cosight/task/time_record_util.py`

## 1. 개요

`time_record_util.py` 스크립트는 함수의 실행 시간을 측정하고 기록하는 데 사용되는 간단한 데코레이터(decorator)인 `time_record`를 제공합니다. 이 유틸리티는 애플리케이션의 성능을 분석하거나 특정 작업에 소요되는 시간을 파악하여 병목 현상을 진단하는 데 매우 유용합니다.

## 2. `time_record` 데코레이터

### 목적

이 데코레이터는 어떤 함수에든 적용할 수 있으며, 해당 함수의 시작부터 종료까지 걸린 시간을 측정하여 로그로 출력합니다.

### 작동 방식

1.  **`@time_record`**: 데코레이터가 적용된 함수가 호출되면, `wrapper` 함수가 대신 실행됩니다. `functools.wraps`가 사용되어 원본 함수의 이름이나 독스트링 같은 메타데이터가 보존됩니다.
2.  **시간 측정 시작:** 원본 함수가 실행되기 직전에 `time.time()`을 사용하여 시작 시간을 기록합니다.
3.  **원본 함수 실행:** `func(*args, **kwargs)`를 통해 원본 함수를 실행하고 그 결과를 `result` 변수에 저장합니다.
4.  **`try...finally` 블록:** 함수 실행 중 예외가 발생하더라도 시간 기록 로직이 반드시 실행되도록 보장합니다.
5.  **시간 측정 종료 및 로깅:** 함수 실행이 끝나면(성공하든 실패하든) `time.time()`으로 종료 시간을 기록하고, 소요된 시간(`elapsed_time`)을 계산합니다.
6.  **로그 메시지 형식:** 다음과 같은 형식으로 정보(INFO) 수준의 로그를 출력합니다.
    ```
    [현재시간] Function '함수이름' called with args: [특정인자]: executed in [실행시간] seconds
    ```
    - `function_name`이나 `step_index`와 같은 특정 키워드 인자가 있는 경우, 해당 값을 로그에 포함시켜 어떤 컨텍스트에서 실행되었는지 더 명확하게 보여줍니다.
7.  **결과 반환:** 원본 함수의 실행 결과(`result`)를 그대로 반환합니다.

### 사용 예시

`CoSight.py`나 `chat_llm.py`와 같은 다른 모듈에서 이 데코레이터를 사용하여 중요한 메소드의 실행 시간을 추적합니다.

```python
from app.cosight.task.time_record_util import time_record

@time_record
def my_long_running_function(arg1, function_name="DataProcessing"):
    # 시간이 오래 걸리는 작업 수행
    time.sleep(2)
    return "Complete"

# 함수를 호출하면 실행 시간이 자동으로 로깅됨
my_long_running_function("some_value", function_name="DataProcessing")
# 로그 출력 예시: [14:30:15] Function 'my_long_running_function' called with args: DataProcessing: executed in 2.0012 seconds
```

## 3. 의존성

- `time`: 시간 측정을 위한 표준 라이브러리.
- `functools`: `wraps` 데코레이터를 사용하기 위한 표준 라이브러리.
- `app.common.logger_util`: 로그 메시지를 출력하기 위한 전역 로거.
