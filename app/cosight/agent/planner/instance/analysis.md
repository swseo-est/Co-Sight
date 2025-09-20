# `instance` 디렉토리 분석

`app/cosight/agent/planner/instance` 디렉토리는 `TaskPlannerAgent`의 **"정의(Definition)"** 와 **"실체화(Instantiation)"** 를 담당합니다. 즉, 계획 에이전트가 무엇인지, 어떤 능력을 가졌는지 정의하고, 이를 실행 가능한 객체로 만드는 역할을 합니다.

이 디렉토리는 두 개의 주요 파일로 구성됩니다.

## 1. `planner_agent_skill.py`: 능력의 정의 (The "What")

이 파일은 `TaskPlannerAgent`가 사용할 수 있는 모든 **기술(Skill)** 또는 **도구(Tool)**를 정의합니다. 각 기술은 LLM이 이해하고 사용할 수 있도록 매우 구조화된 형식으로 선언됩니다.

-   **핵심 함수:**
    -   `create_plan_skill()`: 새로운 계획을 생성하는 기술을 정의합니다.
    -   `update_plan_skill()`: 기존 계획을 수정하는 기술을 정의합니다.

-   **구조:**
    -   각 기술은 이름, 설명, 표시명(한글/영문) 등 메타데이터를 포함하는 딕셔너리입니다.
    -   가장 중요한 부분은 `SkillFunction` 객체로, 다음을 명시합니다:
        -   **`name`**: `app.cosight.planner.plan_toolkit.PlanToolkit.create_plan` 과 같이 실제로 호출될 파이썬 클래스 메소드의 전체 경로.
        -   **`description`**: LLM이 이 기술을 언제 사용해야 할지 이해하는 데 도움이 되는 설명.
        -   **`parameters`**: JSON 스키마 형식으로 된 함수의 인자 명세. LLM은 이 스키마를 보고 함수에 필요한 인자를 정확한 형식으로 생성합니다.

결론적으로, 이 파일은 에이전트의 능력을 기계가 읽을 수 있는 "API 문서" 형태로 제공하는 역할을 합니다.

## 2. `planner_agent_instance.py`: 실체의 생성 (The "Who")

이 파일은 `planner_agent_skill.py`에서 정의된 기술들을 가져와, 실제 에이전트 **"템플릿(Template)"** 과 **"인스턴스(Instance)"** 를 생성합니다.

-   **`create_planner_template()` 함수:**
    -   에이전트의 "청사진(Blueprint)"을 정의합니다.
    -   `AgentTemplate` 객체를 생성하며, 이 객체의 `skills` 리스트에 `create_plan_skill`, `update_plan_skill`, 그리고 공통 기술인 `terminate_skill`을 추가합니다. 이것이 바로 계획 에이전트가 가진 능력의 전체 집합입니다.

-   **`create_planner_instance()` 함수:**
    -   위에서 정의한 템플릿을 기반으로, 실행 가능한 에이전트 인스턴스를 생성합니다.
    -   `AgentInstance` 객체를 생성하며, 여기에는 템플릿 정보와 함께 `instance_id`와 같은 고유한 식별 정보가 포함됩니다.

## 종합

`instance` 디렉토리는 다음과 같은 체계적인 방식으로 에이전트를 정의합니다:

1.  **Skills**: 개별 능력을 정의합니다 (`planner_agent_skill.py`).
2.  **Template**: 능력들을 조합하여 특정 유형의 에이전트(템플릿)를 정의합니다 (`create_planner_template`).
3.  **Instance**: 템플릿으로부터 실제 실행될 에이전트 객체(인스턴스)를 생성합니다 (`create_planner_instance`).

이러한 구조는 매우 유연하고 확장 가능하여, 다른 기술 조합을 가진 새로운 유형의 에이전트를 쉽게 생성할 수 있게 해줍니다.
