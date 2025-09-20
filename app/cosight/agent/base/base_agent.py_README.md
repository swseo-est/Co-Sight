# Python 스크립트: `app/cosight/agent/base/base_agent.py`

## 1. 개요

`base_agent.py`는 Co-Sight 시스템에 있는 모든 에이전트의 추상 기반 클래스(Abstract Base Class)인 `BaseAgent`를 정의합니다. 이 클래스는 에이전트의 핵심적인 실행 로직, 특히 ReAct (Reason+Act) 스타일의 추론 및 행동 사이클을 구현합니다. 구체적인 에이전트(예: `TaskPlannerAgent`, `TaskActorAgent`)들은 이 클래스를 상속받아 특정 목적에 맞게 확장됩니다.

## 2. `BaseAgent` 클래스

### 초기화 (`__init__`)

- **목적:** 에이전트 인스턴스를 초기화합니다.
- **주요 매개변수:**
  - `agent_instance`: 에이전트의 메타데이터, 사용 가능한 기술(skills) 등을 담고 있는 `AgentInstance` 객체.
  - `llm`: 상호작용할 `ChatLLM` 인스턴스.
  - `functions`: 에이전트가 호출할 수 있는 파이썬 함수들의 딕셔너리.
- **프로세스:**
  - `agent_instance`에 정의된 기술 목록을 가져와 OpenAI API의 'tool' 형식으로 변환합니다. 이 과정에서 일반 기술과 특별한 'MCP(Multi-Copilot Protocol)' 기술을 모두 처리합니다.

### 핵심 메소드

#### `execute(messages, max_iteration=10)`

- **목적:** 에이전트의 메인 실행 루프를 담당합니다.
- **로직 (ReAct 사이클):**
  1. **반복:** 최대 `max_iteration` 횟수만큼 추론과 행동을 반복합니다.
  2. **추론 (Reason):** 현재까지의 대화 내역(`messages`)과 사용 가능한 도구 목록을 `llm.create_with_tools`에 전달하여 LLM을 호출합니다.
  3. **행동 (Act):** LLM의 응답을 `_process_response` 메소드로 처리합니다.
     - LLM이 도구 사용을 요청하면, `_execute_tool_calls`를 통해 해당 도구를 실행합니다.
     - 도구 실행 결과는 다시 대화 내역에 추가되어 다음 추론 단계의 입력으로 사용됩니다.
  4. **종료:** 도구 실행 결과 중 `terminate`와 같은 종료 조건이 감지되면 루프를 중단하고 최종 결과를 반환합니다.
  5. **최대 반복 도달:** 루프가 최대 횟수에 도달하면, `_handle_max_iteration`을 호출하여 LLM에게 대화를 요약하고 작업을 마무리하도록 요청합니다.

#### `_execute_tool_calls(tool_calls, step_index)`

- **목적:** LLM이 요청한 하나 이상의 도구 호출을 실행합니다.
- **주요 특징:**
  - **병렬 실행:** `ThreadPoolExecutor`를 사용하여 여러 개의 도구 호출을 동시에 병렬로 실행하여 효율성을 높입니다.
  - **도구 유형 구분:** 일반 파이썬 함수와 'MCP' 도구를 구분하여 각각에 맞는 실행 메소드(`_execute_tool_call` 또는 `_execute_mcp_tool_call`)를 호출합니다.

#### `_execute_tool_call(...)`

- **목적:** 일반 파이썬 함수를 도구로서 실행합니다.
- **주요 특징:**
  - **인자 처리:** LLM이 생성한 JSON 형식의 인자를 파싱하고 정리합니다.
  - **동기/비동기 함수 처리:** `inspect.iscoroutinefunction`을 사용하여 실행할 함수가 동기 함수인지 비동기 함수인지 자동으로 감지하고, 그에 맞는 방식으로 실행합니다. 이는 매우 유연하고 안정적인 설계입니다.
  - **결과 포맷팅:** 실행 결과를 OpenAI API가 요구하는 형식에 맞게 래핑하여 반환합니다.

#### `_execute_mcp_tool_call(...)`

- **목적:** 특별한 'MCP' 도구를 실행합니다.
- **로직:** `MCPEngine.invoke_mcp_tool`을 호출하여 MCP 도구를 실행합니다. 이는 별도의 프로세스나 환경에서 도구를 실행하기 위한 메커니즘으로 보입니다. 또한, Windows와 다른 운영체제에 맞는 `asyncio` 이벤트 루프를 설정하는 등 플랫폼 종속적인 처리를 포함합니다.

## 3. 의존성

- `asyncio`, `concurrent.futures`: 비동기 및 병렬 처리를 위해 사용됩니다.
- `inspect`, `json`: 함수 메타데이터 확인 및 JSON 파싱을 위해 사용됩니다.
- `app.agent_dispatcher.*`: MCP 엔진 및 에이전트 인스턴스 관련 클래스.
- `app.cosight.llm.chat_llm.ChatLLM`: LLM 클라이언트.
- `app.cosight.agent.base.skill_to_tool`: 기술(skill)을 도구(tool) 형식으로 변환하는 유틸리티.
- `app.common.logger_util`: 로깅 유틸리티.
