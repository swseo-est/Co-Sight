# Python 스크립트: `app/cosight/agent/base/skill_to_tool.py`

## 1. 개요

`skill_to_tool.py` 스크립트는 Co-Sight 시스템의 내부적인 '기술(Skill)' 명세를 OpenAI API가 요구하는 '도구(Tool)' 형식으로 변환하는 핵심 유틸리티 함수들을 제공합니다. 이 변환 과정은 LLM이 에이전트가 사용할 수 있는 기능들을 이해하고, 언제 어떻게 호출할지 결정하는 데 필수적입니다.

이 스크립트는 두 가지 종류의 기술을 처리합니다:
1.  애플리케이션 내에 직접 정의된 일반 파이썬 함수 기술.
2.  별도의 프로세스로 실행될 수 있는 외부 'MCP(Multi-Copilot Protocol)' 기술.

## 2. 핵심 함수

### `convert_skill_to_tool(skill, lang='en')`

- **목적:** 일반적인 단일 '기술' 딕셔너리를 OpenAI 도구 형식으로 변환합니다.
- **프로세스:**
  1. `common_skill.py` 등에서 정의된 것과 같은 기술 딕셔너리를 입력으로 받습니다.
  2. 기술의 이름(`skill_name`), 지정된 언어(`lang`)의 설명(`description_{lang}`), 그리고 파라미터 명세(`parameters`)를 추출합니다.
  3. 이 정보들을 사용하여 `{"type": "function", "function": {"name": ..., "description": ..., "parameters": ...}}` 구조의 딕셔너리를 생성하여 반환합니다.
  4. 파라미터의 설명 필드도 지정된 언어에 맞게 정리합니다.

### `get_mcp_tools(skills)`

- **목적:** `LOCAL_MCP` 타입의 기술들을 처리하여, 해당 MCP 서버로부터 실제 도구 목록을 가져옵니다.
- **프로세스:**
  1. `skill_type`이 `LOCAL_MCP`인 기술만 필터링합니다.
  2. 각 MCP 기술에 대해, `MCPEngine.get_mcp_tools`를 비동기적으로 호출합니다. 이 호출은 실행 중인 MCP 서버에 연결하여 해당 서버가 제공하는 도구들의 명세(이름, 설명, 파라미터 등)를 가져옵니다.
  3. `async_event_loop` 컨텍스트 매니저를 사용하여 동기 코드 내에서 이 비동기 호출을 안전하게 실행합니다.
  4. MCP 서버로부터 받은 도구 목록을 MCP 설정 정보와 함께 묶어서 반환합니다.
- **중요성:** 이 함수는 MCP 도구가 애플리케이션에 하드코딩되지 않고, 런타임에 동적으로 발견(discovery)될 수 있게 해주는 핵심적인 부분입니다.

### `convert_mcp_tools(mcp_configs)`

- **목적:** `get_mcp_tools` 함수가 반환한 MCP 도구 목록을 받아, 각각을 최종적인 OpenAI 도구 형식으로 변환합니다.
- **프로세스:**
  1. `get_mcp_tools`의 출력값을 입력으로 받습니다.
  2. 목록에 있는 각 MCP 도구를 순회하며, `convert_skill_to_tool`과 유사한 방식으로 OpenAI 도구 형식의 딕셔너리를 생성합니다.
  3. 모든 MCP 도구를 변환한 후, 전체 리스트를 반환합니다.

## 3. `async_event_loop` 컨텍스트 매니저

- **목적:** 스레드 환경에서 `asyncio` 이벤트 루프를 안전하게 생성하고, 사용 후에는 반드시 정리(close)하도록 보장하는 컨텍스트 매니저입니다.
- **사용처:** `get_mcp_tools`에서 동기 함수 내에서 비동기 함수인 `MCPEngine.get_mcp_tools`를 호출할 때 사용됩니다.

## 4. 의존성

- `asyncio`: 비동기 작업을 위해 사용됩니다.
- `app.agent_dispatcher.domain.plan.action.skill.mcp.*`: MCP 관련 상수(`LOCAL_MCP`) 및 엔진(`MCPEngine`)을 가져옵니다.
