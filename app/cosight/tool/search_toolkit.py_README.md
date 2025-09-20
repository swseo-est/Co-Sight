# Python 스크립트: `search_toolkit.py`

## 1. 개요

`search_toolkit.py` 스크립트는 `SearchToolkit` 클래스를 정의합니다. 이 클래스는 웹상의 정보를 수집하기 위한 다양한 검색 엔진 및 질의응답(Q&A) API를 하나의 통합된 도구 모음으로 제공합니다. 연구 조사를 수행하는 에이전트에게 있어, 외부 세계의 최신 정보에 접근할 수 있게 해주는 가장 기본적인 핵심 능력 중 하나입니다.

## 2. `SearchToolkit` 클래스

### 초기화 (`__init__`)

- `PROXY` 환경 변수가 설정되어 있는 경우, 모든 API 요청에 사용할 프록시 설정을 초기화합니다.

### 핵심 검색 도구 메소드

에이전트가 사용할 수 있는 주요 검색 도구들은 다음과 같습니다. 각 도구는 일반적으로 해당 서비스의 API 키가 환경 변수로 설정되어 있어야 합니다.

#### `search_wiki(entity)`

- **목적:** 위키피디아에서 주어진 개체(`entity`)에 대한 정보를 검색합니다.
- **기능:** 위키피디아 요약 정보를 반환합니다. 동음이의어(disambiguation) 페이지가 나올 경우, 첫 번째 제안을 자동으로 선택하여 요약합니다.

#### `search_linkup(query, ...)`

- **목적:** 'Linkup'이라는 검색 서비스를 사용합니다.
- **기능:** 단순 검색(`standard`), 심층 검색(`deep`) 등 다양한 검색 깊이와, 원시 검색 결과(`searchResults`), 출처가 포함된 답변(`sourcedAnswer`), 정해진 스키마에 따른 구조화된 답변(`structured`) 등 여러 출력 형식을 지원하는 강력한 검색 도구로 보입니다.

#### `search_duckduckgo(query, source='text', ...)`

- **목적:** DuckDuckGo 검색 엔진을 사용합니다.
- **기능:** `duckduckgo-search` 라이브러리를 사용하여 텍스트, 이미지, 비디오 검색을 수행합니다.

#### `search_brave(q, ...)`

- **목적:** Brave 검색 엔진 API를 사용합니다.
- **기능:** 검색 국가, 언어, 최신성(`freshness`) 등 Brave API가 제공하는 매우 상세하고 다양한 파라미터를 노출하여 정밀한 검색이 가능하도록 합니다.

#### `search_google(query)`

- **목적:** 구글 커스텀 검색(Google Custom Search) API를 사용합니다.
- **기능:** `GOOGLE_API_KEY`와 `SEARCH_ENGINE_ID` 환경 변수를 사용하여 구글 검색을 수행하고, 웹사이트의 제목, 설명, URL 등을 포함한 결과 목록을 반환합니다.

#### `query_wolfram_alpha(query, is_detailed=False)`

- **목적:** 계산 지식 엔진(computational knowledge engine)인 Wolfram|Alpha에 질의합니다.
- **기능:**
  - 간단한 사실이나 계산에 대한 직접적인 답변을 얻는 데 특화되어 있습니다.
  - `is_detailed=True`로 설정하면, 문제에 대한 단계별 풀이 과정을 상세히 받아볼 수 있습니다.
  - XML 형식의 API 응답을 파싱하기 위한 내부 헬퍼 메소드(`_parse_wolfram_result`, `_get_wolframalpha_step_by_step_solution`)를 포함합니다.

#### `tavily_search(query, ...)`

- **목적:** Tavily 검색 API를 사용합니다.
- **기능:** Tavily는 LLM 에이전트를 위해 특별히 설계된 검색 엔진으로 알려져 있으며, 이 도구는 해당 API를 호출하는 래퍼(wrapper) 역할을 합니다.

## 3. 역할 및 중요성

`SearchToolkit`은 에이전트에게 세상에 대한 '눈과 귀'를 제공합니다. 에이전트는 이 도구 모음을 통해 자신의 지식 기반에 없는 최신 정보를 얻거나, 특정 주제에 대해 깊이 있는 조사를 수행할 수 있습니다. 각기 다른 강점을 가진 여러 검색 엔진을 제공함으로써, 에이전트는 주어진 질문의 성격에 따라 가장 적합한 도구를 선택하여 사용할 수 있는 유연성을 갖게 됩니다.
