# Python 스크립트: `app/cosight/agent/base/common_skill.py`

## 1. 개요

`common_skill.py` 스크립트는 여러 에이전트에게 공통적으로 필요할 수 있는 내장(built-in) 기술(skill)을 정의하는 역할을 합니다. 이 파일에 정의된 기술들은 특정 에이전트에 종속되지 않고, 시스템의 기본적인 동작을 제어하는 데 사용될 수 있습니다.

현재 이 파일은 에이전트의 작업 흐름을 제어하는 데 매우 중요한 `terminate` (상호작용 종료) 기술 하나를 정의하고 있습니다.

## 2. `terminate_skill()` 함수

### 목적

이 함수는 `terminate` 기술의 완전한 명세를 담은 딕셔너리를 생성하여 반환합니다. 이 명세는 나중에 `skill_to_tool.py` 유틸리티에 의해 LLM이 이해하고 사용할 수 있는 '도구(tool)' 형식으로 변환됩니다.

### 반환되는 딕셔너리 구조

`terminate_skill()` 함수가 반환하는 딕셔너리에는 다음과 같은 정보가 포함됩니다.

- **`skill_name`**: 기술의 고유 이름 (`terminate`).
- **`skill_type`**: 기술의 유형 (`function`).
- **`display_name_zh` / `display_name_en`**: UI에 표시될 기술의 이름 (중국어/영어).
- **`description_zh` / `description_en`**: LLM이 이 기술의 용도를 이해하는 데 사용하는 설명 (중국어/영어). "요청이 완료되었거나 작업을 더 이상 진행할 수 없을 때 상호작용을 종료합니다."
- **`function`**: 실제 호출될 함수에 대한 상세 정보를 담은 `SkillFunction` 객체.
  - **`name`**: 실행될 파이썬 메소드의 전체 경로 (`app.cosight.planner.terminate_toolkit.TerminateToolkit.terminate`).
  - **`description_zh` / `description_en`**: 함수 자체에 대한 설명.
  - **`parameters`**: 함수가 받는 인수를 정의하는 JSON Schema 형식의 객체.
    - `status`: 상호작용의 종료 상태 (문자열).
    - `reason`: 상호작용을 종료하는 이유 (문자열).
    - 이 두 인수는 모두 `required` (필수)로 지정되어 있습니다.

## 3. 중요성

`terminate` 기술은 에이전트의 자율적인 작동에 있어 필수적입니다. LLM은 이 기술의 설명을 보고, 주어진 과업을 완료했거나 더 이상 진행이 불가능하다고 판단될 때 `terminate` 함수를 호출하도록 결정할 수 있습니다. 이를 통해 에이전트는 무한 루프에 빠지지 않고 스스로 작업 사이클을 정상적으로 종료할 수 있습니다.

## 4. 의존성

- `app.agent_dispatcher.infrastructure.entity.SkillFunction`: 기술에 연결된 함수의 명세를 정의하는 데이터 클래스.
