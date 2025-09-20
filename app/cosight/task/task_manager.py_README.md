# Python 스크립트: `app/cosight/task/task_manager.py`

## 1. 개요

`task_manager.py` 스크립트는 `TaskManager` 클래스를 정의합니다. 이 클래스는 애플리케이션 전체에서 실행되는 모든 작업 계획(`Plan` 객체)을 관리하기 위한 중앙 저장소 역할을 합니다. 클래스 변수를 사용하여 모든 `Plan` 인스턴스를 메모리에 저장하고, 간단한 ID 기반의 접근을 제공합니다.

## 2. `TaskManager` 클래스

이 클래스는 싱글톤(Singleton)과 유사한 패턴으로 작동하여, 애플리케이션의 어느 부분에서든 동일한 계획 데이터에 접근할 수 있도록 보장합니다.

### 클래스 속성

- **`plans = {}`**: 모든 `Plan` 객체를 저장하는 클래스 수준의 딕셔너리입니다.
  - **Key**: 각 계획을 식별하는 고유한 ID (문자열).
  - **Value**: `todolist.py`에 정의된 `Plan` 클래스의 인스턴스.

### 클래스 메소드

#### `set_plan(cls, id, plan)`

- **목적:** 주어진 `id`를 키로 사용하여 `plan` 객체를 `plans` 딕셔너리에 저장하거나 업데이트합니다.
- **매개변수:**
  - `cls`: 클래스 자신을 가리킵니다 (클래스 메소드).
  - `id`: 계획을 식별할 고유 ID.
  - `plan`: 저장할 `Plan` 객체.

#### `get_plan(cls, id)`

- **목적:** 주어진 `id`에 해당하는 `Plan` 객체를 `plans` 딕셔너리에서 검색하여 반환합니다.
- **매개변수:**
  - `cls`: 클래스 자신을 가리킵니다.
  - `id`: 검색할 계획의 ID.
- **반환값:**
  - 해당 `id`를 가진 `Plan` 객체. 만약 ID가 존재하지 않으면 `KeyError`가 발생할 수 있습니다.

## 3. 사용 예시

`CoSight.py`와 같은 다른 모듈에서 이 매니저를 사용하여 계획의 상태를 공유합니다.

```python
# CoSight.py에서 계획을 생성하고 TaskManager에 등록
from app.cosight.task.task_manager import TaskManager
from app.cosight.task.todolist import Plan

# 새로운 계획 생성
my_plan = Plan(title="새로운 연구 계획")
plan_id = "plan_12345"

# TaskManager를 통해 계획을 전역적으로 저장
TaskManager.set_plan(plan_id, my_plan)

# ... 다른 모듈이나 다른 스레드에서 ...

# 동일한 ID를 사용하여 저장된 계획에 접근
retrieved_plan = TaskManager.get_plan(plan_id)
print(retrieved_plan.title)  # "새로운 연구 계획" 출력
```

이러한 중앙 관리 방식은 애플리케이션의 여러 컴포넌트(예: 플래너 에이전트, 액터 에이전트)가 동일한 계획의 상태를 일관되게 읽고 수정할 수 있도록 해줍니다.
