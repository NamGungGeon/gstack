---
name: mermaid
description: 사용자가 순서나 관계를 시각화해 달라고 요청하면 Mermaid 다이어그램을 작성합니다.
---

# Mermaid

## 요청 해석

- 사용자 요청에 포함된 설명, 데이터, 코드를 입력으로 사용합니다. 시각화할 내용이 요청에 없으면 앞선 대화에서 대상과 순서 또는 관계를 유추합니다.
- 유형을 지정했다면 그대로 사용합니다. 지정이 없으면 아래 목록에서 표현할 관계에 맞는 유형을 고르고 해당 예제를 읽습니다.

## 기본 문법

- 선택 사항인 YAML 프런트매터를 맨 위에 둡니다. `title`은 제목, `config`는 해당 다이어그램의 테마나 레이아웃 같은 설정입니다.
- 프런트매터와 주석 다음 첫 줄에 `flowchart TD`, `sequenceDiagram`처럼 유형을 선언하고, 아래에 해당 유형의 문장을 작성합니다.
- `%%`로 시작하는 줄은 주석입니다. `%%{`는 지시문으로 해석될 수 있으므로 주석 시작에 쓰지 않습니다.
- 소문자 `end`나 괄호 같은 문법 기호가 라벨에 들어가면 `A["end"]`처럼 큰따옴표로 감쌉니다.
- 지원하는 라벨에서는 큰따옴표 안에 백틱을 사용해 마크다운 서식을 적용하고, `\n`으로 줄을 나눌 수 있습니다.
- 지원하는 유형에서는 `accTitle`과 `accDescr`로 접근성용 제목과 설명을 제공합니다. `mindmap`과 `ishikawa`에는 이 구문을 사용하지 않습니다.

[공식 Mermaid 기본 문법](https://mermaid.js.org/intro/syntax-reference.html)

## 다이어그램 선택

### [절차와 시간](references/process.md)

| 다이어그램 | 선택 기준 |
| --- | --- |
| Flowchart | 작업 단계와 의사결정 분기를 보여줍니다. |
| Sequence Diagram | 참여자 사이의 메시지 순서와 병렬 호출을 보여줍니다. |
| State Diagram | 상태 전이와 전이 조건을 보여줍니다. |
| Gantt Chart | 작업별 기간과 선후 의존성을 보여줍니다. |
| Timeline Diagram | 주요 사건이나 마일스톤을 시간순으로 배치합니다. |
| User Journey Diagram | 사용자가 겪는 단계와 단계별 경험을 보여줍니다. |
| Kanban Diagram | 업무 카드를 진행 상태별로 배치합니다. |
| Git Graph | 커밋, 브랜치, 병합 이력을 보여줍니다. |
| Event Modeling Diagram | 명령, 이벤트, 읽기 모델이 시간에 따라 연결되는 모습을 보여줍니다. |

### [구조와 관계](references/structure.md)

| 다이어그램 | 선택 기준 |
| --- | --- |
| Class Diagram | 클래스의 속성, 상속, 연관 관계를 보여줍니다. |
| Entity Relationship Diagram | 데이터 엔터티와 관계의 카디널리티를 보여줍니다. |
| C4 Diagram | 시스템의 외부 맥락이나 내부 컨테이너를 보여줍니다. |
| Architecture Diagram | 서비스, 리소스, 그룹 사이의 연결을 보여줍니다. |
| Block Diagram | 구성 요소를 블록으로 배치하고 포함 및 연결 관계를 보여줍니다. |
| Use Case Diagram | 행위자와 시스템 기능의 관계 및 시스템 경계를 보여줍니다. |
| Mindmap | 중심 주제에서 하위 아이디어가 갈라지는 구조를 보여줍니다. |
| TreeView | 폴더와 파일 같은 중첩 계층을 트리로 보여줍니다. |
| JSON Diagram | JSON의 객체와 배열 구조를 펼쳐 보여줍니다. |
| YAML Diagram | YAML 설정의 중첩 키와 값을 보여줍니다. |

### [비교와 분석](references/analysis.md)

| 다이어그램 | 선택 기준 |
| --- | --- |
| Sankey Diagram | 범주 사이로 이동하는 수량을 선의 폭으로 보여줍니다. |
| XY Chart | 축을 기준으로 수치를 막대나 선으로 비교합니다. |
| Pie Chart | 하나의 전체에서 각 항목이 차지하는 비율을 보여줍니다. |
| Ishikawa Diagram | 문제의 원인 후보를 범주별로 정리합니다. |
| Requirement Diagram | 요구사항과 이를 충족하거나 검증하는 요소를 연결합니다. |
| Radar Diagram | 여러 평가 항목에 걸친 수치의 분포를 비교합니다. |
| Quadrant Chart | 두 평가 축으로 항목의 위치나 우선순위를 비교합니다. |
| Packet Diagram | 프로토콜 패킷에서 각 필드가 차지하는 비트 범위를 보여줍니다. |
| Treemap | 계층별 비중을 중첩된 사각형 크기로 보여줍니다. |
| Venn Diagram | 집합 간 공통 영역과 차이를 보여줍니다. |
| Wardley Maps | 사용자 가치 사슬과 구성 요소의 진화 단계를 함께 배치합니다. |
| Cynefin Framework | 상황을 판단 영역에 배치하고 영역 사이의 이동을 보여줍니다. |
| Railroad Diagram (IR) | 순서, 선택, 반복을 열거해 문법 경로를 직접 표현합니다. |
| Railroad Diagram (EBNF) | EBNF로 작성한 문법 규칙을 경로로 보여줍니다. |
| Railroad Diagram (ABNF) | ABNF로 작성한 프로토콜이나 텍스트 문법을 보여줍니다. |
| Railroad Diagram (PEG) | PEG의 우선순위 선택과 조건을 문법 경로로 보여줍니다. |

공식 갤러리 예제의 [출처와 라이선스](references/LICENSE.md)를 참고합니다.

## 작성

- 제공된 자료에서 구성 요소, 관계, 순서를 확인합니다. 관계나 전이 조건이 불명확하고 결과에 영향을 주면 가정을 밝히거나 확인합니다.
- 흐름도는 단계가 위에서 아래로 읽히는 `TD`를 기본으로 하고, 나란히 비교하거나 좌우로 진행하는 흐름에는 `LR`을 사용합니다.
- 식별자는 짧고 고유하게 정하고, 화면에 표시되는 라벨에는 사용자가 쓰는 용어를 유지합니다. 분기에는 각 경로의 조건을 표시합니다.
- 기존 다이어그램을 수정할 때는 요청과 관련된 부분을 편집하고 기존 유형, 관계, 표기 관례를 따릅니다.
- 대상 문서나 앱에서 쓰는 Mermaid 문법에 맞춥니다. 렌더링 도구가 이미 있으면 결과를 확인합니다.

## 출력

채팅에는 `mermaid` 코드 블록으로 반환합니다. `.mmd` 파일에는 코드 펜스 없이 Mermaid 원문을 저장합니다.

```mermaid
flowchart TD
    request["요청 접수"] --> valid{"필수 정보가 있는가?"}
    valid -->|예| process["요청 처리"]
    valid -->|아니요| supplement["정보 보완 요청"]
```
