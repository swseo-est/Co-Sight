# `instance` 디렉토리 분석 (Actor Agent)

`app/cosight/agent/actor/instance` 디렉토리는 `TaskActorAgent`의 **"정의(Definition)"** 와 **"실체화(Instantiation)"** 를 담당합니다. 이 디렉토리는 액터 에이전트가 가진 방대한 능력을 정의하고, 실행 환경에 맞춰 동적으로 능력을 조립하여 최종 에이전트 객체를 생성하는 매우 정교한 로직을 포함합니다.

## 1. `actor_agent_skill.py`: 능력의 총망라 (The "What")

이 파일은 `TaskActorAgent`가 잠재적으로 사용할 수 있는 모든 **기술(Skill)** 의 거대한 라이브러리입니다. 플래너와 달리, 액터는 실제 세계와 상호작용해야 하므로 훨씬 더 다양하고 구체적인 기술들을 정의합니다.

-   **주요 기술 분야:**
    -   **코드 실행:** `execute_code_skill`
    -   **웹 검색:** `search_google_skill`, `tavily_search_skill`, `search_baidu_skill` 등 다수의 검색 엔진 지원
    -   **파일 시스템:** `file_saver_skill`, `file_read_skill`, `file_str_replace_skill` 등 파일의 생성, 읽기, 수정에 관한 모든 기능
    -   **웹 브라우징:** `browser_use_skill`, `fetch_website_content_skill`
    -   **멀티미디어 분석:** `ask_question_about_video_skill`, `audio_recognition_skill`, `ask_question_about_image_skill`
    -   **상태 보고:** `mark_step_skill` (자신의 작업 진행 상태를 시스템에 보고)
    -   **보고서 생성:** `create_html_report_skill`

-   **특징:**
    -   각 기술은 LLM이 그 목적과 사용법을 명확히 이해할 수 있도록 상세한 설명(한글/영문)과 엄격한 파라미터 스키마를 가지고 있습니다.
    -   `register_mcp_tools()` 함수를 통해 외부 설정에서 추가 기술을 로드할 수 있는 확장성을 제공합니다.

## 2. `actor_agent_instance.py`: 동적 조립 및 생성 (The "Who")

이 파일은 `actor_agent_skill.py`에서 정의된 방대한 기술들을 가져와, 실행 환경에 맞게 **동적으로 에이전트를 조립**하는 핵심적인 역할을 합니다.

-   **`create_actor_template()` 함수:**
    -   액터 에이전트의 "청사진(Blueprint)"인 `AgentTemplate`을 생성합니다.
    -   정적인 기술 목록을 만드는 대신, 다음과 같은 동적 조립 과정을 거칩니다:
        1.  `execute_code`, `file_saver` 등 필수적인 핵심 기술들을 기본으로 포함합니다.
        2.  `register_mcp_tools()`를 호출하여 외부 기술들을 추가로 로드합니다.
        3.  `load_search_skill()` 함수를 호출하여 특정 검색 기술을 **조건부로 로드**합니다.

-   **`load_search_skill()` 함수:**
    -   이 함수는 `GOOGLE_API_KEY`, `TAVILY_API_KEY` 같은 **환경 변수**의 존재 여부를 확인합니다.
    -   해당 API 키가 환경에 설정되어 있을 경우에만, `search_google_skill`, `tavily_search_skill` 등을 에이전트의 능력 목록에 추가합니다.
    -   이는 에이전트의 능력이 실행 환경에 따라 유연하게 변경될 수 있음을 의미합니다. API 키가 없으면 에이전트는 해당 능력을 아예 가지지 않게 됩니다.

-   **`create_actor_instance()` 함수:**
    -   동적으로 완성된 템플릿을 기반으로, 실행 가능한 `AgentInstance` 객체를 최종적으로 생성합니다.

## 종합

액터 에이전트의 `instance` 디렉토리는 다음과 같은 고도로 정교하고 유연한 방식으로 에이전트를 구성합니다:

1.  **잠재적 능력 정의**: 에이전트가 가질 수 있는 모든 기술을 정의합니다 (`actor_agent_skill.py`).
2.  **동적 능력 조립**: 환경 변수나 외부 설정을 확인하여, 현재 실행 환경에서 사용 가능한 기술들만 선택적으로 조합하여 최종 능력 목록을 만듭니다 (`create_actor_template`).
3.  **최종 인스턴스 생성**: 완성된 템플릿으로부터 실제 에이전트 객체를 생성합니다 (`create_actor_instance`).

이 설계는 에이전트의 이식성과 설정 유연성을 극대화하는 매우 뛰어난 아키텍처 패턴입니다.
