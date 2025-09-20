# Python 스크립트: `task_planner_agent.py`

(원래 파일명: `task_plannr_agent.py`)

## 1. 개요

`task_planner_agent.py`는 `TaskPlannerAgent` 클래스를 정의합니다. 이 클래스는 사용자의 초기 질문을 받아 실행 가능한 단계별 계획으로 전환하고, 중간에 계획을 수정하며, 마지막으로 전체 결과를 종합하여 최종 보고서를 생성하는 역할을 전담하는 특수 에이전트입니다.

이 에이전트는 `BaseAgent`를 상속받아 핵심 실행 루프를 재사용하지만, 계획 수립 및 관리에 특화된 도구(Tool)와 프롬프트(Prompt)를 사용하여 목적을 달성합니다.

## 2. `TaskPlannerAgent` 클래스

### 상속

- **`BaseAgent`**: `base_agent.py`에 정의된 기본 에이전트 클래스를 상속받습니다. 이를 통해 LLM과의 ReAct 스타일 상호작용 로직을 그대로 활용합니다.

### 초기화 (`__init__`)

- **목적:** 계획 수립 에이전트를 초기화합니다.
- **프로세스:**
  1. `plan_id`를 사용하여 전역 `TaskManager`로부터 자신이 관리할 `Plan` 객체를 가져옵니다.
  2. 계획을 생성(`create_plan`)하고 수정(`update_plan`)하는 메소드를 포함하는 `PlanToolkit`을 인스턴스화합니다.
  3. 상호작용을 종료(`terminate`)하는 메소드를 포함하는 `TerminateToolkit`을 인스턴스화합니다.
  4. 이 에이전트가 사용할 도구를 `{"create_plan": ..., "update_plan": ..., "terminate": ...}`와 같이 명시적으로 정의합니다.
  5. `BaseAgent`의 `__init__` 메소드를 호출하여 최종적으로 에이전트를 설정합니다.

### 핵심 메소드

#### `create_plan(question, output_format)`

- **목적:** 사용자의 질문(`question`)에 대한 초기 실행 계획을 생성합니다.
- **로직:**
  1. `planner_system_prompt`와 `planner_create_plan_prompt`를 사용하여 LLM에게 계획 생성을 요청하는 프롬프트를 구성합니다.
  2. `self.execute(max_iteration=1)`를 호출합니다. `max_iteration`을 1로 설정한 것은, LLM이 한 번의 호출로 `create_plan` 도구를 사용하여 계획을 생성할 것을 기대한다는 의미입니다.

#### `re_plan(question, output_format)`

- **목적:** 실행 중간에 계획을 수정하거나 재계획합니다.
- **로직:**
  1. `planner_re_plan_prompt`를 사용하여 현재 계획의 상태(`self.plan.format()`)를 LLM에게 제공하고, 이를 바탕으로 계획을 수정하도록 요청합니다.
  2. `create_plan`과 마찬가지로 `self.execute(max_iteration=1)`를 호출하여 LLM이 `update_plan` 도구를 사용하도록 유도합니다.

#### `finalize_plan(question, output_format)`

- **목적:** 모든 계획 단계가 완료된 후, 최종 요약 보고서를 생성합니다.
- **로직:**
  1. `planner_finalize_plan_prompt`를 사용하여 완료된 전체 계획을 LLM에게 제공하고, 최종 요약을 생성하도록 요청합니다.
  2. 이 단계에서는 도구 호출이 필요 없으므로, `BaseAgent`의 `execute` 루프를 사용하지 않고 `self.llm.chat_to_llm`을 직접 호출하여 순수한 텍스트 응답을 받습니다.
  3. 생성된 요약 결과를 `Plan` 객체에 최종 결과로 저장합니다.
  4. `plan_report_event_manager`를 통해 `plan_result` 이벤트를 발행(publish)하여, UI 등 다른 컴포넌트에게 최종 결과가 나왔음을 알립니다.

## 3. 의존성

- `app.cosight.agent.base.base_agent.BaseAgent`: 상속받는 부모 클래스.
- `app.cosight.agent.planner.prompt.*`: 계획 수립, 수정, 마무리의 각 단계에 맞는 특정 프롬프트를 가져옵니다.
- `app.cosight.llm.chat_llm.ChatLLM`: LLM 클라이언트.
- `app.cosight.task.*`: `TaskManager`로부터 계획을 가져오고, `plan_report_event_manager`로 이벤트를 발행합니다.
- `app.cosight.tool.*`: `PlanToolkit`과 `TerminateToolkit`을 가져와 에이전트의 기능으로 사용합니다.
