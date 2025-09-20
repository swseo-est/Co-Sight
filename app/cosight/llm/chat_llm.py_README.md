# Python 스크립트: `app/cosight/llm/chat_llm.py`

## 1. 개요

`chat_llm.py` 스크립트는 `ChatLLM` 클래스를 정의합니다. 이 클래스는 OpenAI의 API 클라이언트를 감싸는(wrapping) 역할을 하며, LLM과의 상호작용에 안정성과 편의성을 더하는 여러 추가 기능을 제공합니다. 기본 API 호출을 넘어 재시도 로직, 오류 처리, 입력값 정제, 출력값 후처리 등 프로덕션 환경에 필수적인 기능들을 구현합니다.

## 2. `ChatLLM` 클래스

### 초기화 (`__init__`)

- **목적:** 클래스를 초기화하고 LLM 클라이언트 및 관련 설정을 구성합니다.
- **매개변수:**
  - `client`: 사전에 설정된 `OpenAI` 클라이언트 인스턴스.
  - `model`: 사용할 LLM 모델 이름.
  - `temperature`, `max_tokens`: LLM 생성 시의 매개변수.
  - 기타 API 관련 정보 (`base_url`, `api_key`).

### 핵심 메소드

#### `create_with_tools(messages, tools)`

- **목적:** '도구 사용(function calling)'을 포함한 LLM과의 채팅을 생성합니다. 에이전트가 특정 기능을 수행해야 할 때 주로 사용됩니다.
- **주요 기능:**
  - **입력 정제:** `clean_none_values` 메소드를 호출하여 `messages`에서 `None` 값을 제거합니다.
  - **강력한 재시도 메커니즘:** LLM API 호출 실패 시 최대 5회까지 재시도를 수행합니다. 특히 'TPM(Tokens Per Minute) 한도 도달' 오류 발생 시 60초 대기 후 재시도하는 등 특정 오류에 대한 처리 로직이 포함되어 있습니다.
  - **도구 호출 인자 자가 수정:** `check_and_fix_tool_call_params`를 호출하여 LLM이 반환한 도구 호출의 JSON 인자가 깨져있는 경우, 이를 수정하도록 LLM에 다시 요청하는 독창적인 자가 수정(self-correction) 기능을 수행합니다.
  - **출력 후처리:** LLM의 응답에서 `<think>...</think>`와 같은 내부적인 사고 과정을 나타내는 태그를 제거하여 최종 사용자에게 깔끔한 결과만 반환합니다.

#### `chat_to_llm(messages)`

- **목적:** 도구 사용 없이 간단한 텍스트 기반의 채팅을 수행합니다.
- **주요 기능:**
  - `create_with_tools`와 마찬가지로 입력값을 정제하고, LLM 응답에서 `<think>` 태그를 제거합니다.
  - 재시도 로직은 이 메소드에는 명시적으로 포함되어 있지 않지만, `client` 수준에서 처리될 수 있습니다.

### 헬퍼 메소드

#### `clean_none_values(data)`

- **목적:** 재귀적으로 딕셔너리와 리스트를 순회하며 모든 `None` 값을 빈 문자열(`""`)로 대체합니다. 이는 LLM API가 `None` 값을 허용하지 않는 경우에 발생할 수 있는 오류를 사전에 방지합니다.

#### `check_and_fix_tool_call_params(response)`

- **목적:** LLM이 생성한 도구 호출의 `arguments`가 유효한 JSON 형식인지 확인하고, 아닐 경우 수정합니다.
- **프로세스:**
  1. `json.loads()`를 사용하여 인자 파싱을 시도합니다.
  2. `JSONDecodeError` 발생 시, "이 JSON 문자열의 형식이 잘못되었으니 수정해달라"는 내용의 프롬프트를 구성하여 LLM에 다시 한번 요청합니다.
  3. 수정된 JSON 문자열로 기존 인자를 교체합니다.

## 3. 의존성

- `openai`: LLM API와 상호작용하기 위한 공식 라이브러리.
- `app.agent_dispatcher.infrastructure.entity.exception.ZaeFrameworkException`: 프레임워크의 사용자 정의 예외 클래스.
- `app.cosight.task.time_record_util`: 메소드 실행 시간을 기록하기 위한 데코레이터.
- `app.common.logger_util`: 로깅을 위한 유틸리티.
- `json`, `time`: 표준 라이브러리.
