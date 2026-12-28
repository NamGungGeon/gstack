---
name: code-review
description: Review code changes and provide feedback
disable-model-invocation: true
---


# Code Review

- 사용자가 지정한 코드가 있다면, 해당 코드를 리뷰합니다.
- 사용자가 제공한 코드가 없다면 git 변경사항을 대상으로 코드를 리뷰합니다.
- 최종 결과는 Critical, Warning, Trivial 로 분류하여 출력합니다.

## Code Review Agents

** 각 역할은 subagent 를 생성하여 각각 점검한 다음 main agent가 결과를 정리합니다 **

1. Security manager: 보안 위협이 있는지 확인합니다 (라이브러리가 추가/변경되었다면 해당 버전에 대한 보안 위협이 있는지도 추가로 확인합니다)
2. Clean coder: 코드의 가독성을 점검하고, 중복 구현(다른 파일에서 동일한 로직이 구현되어 있는지)이 있는지 확인합니다
3. Bug hunter: 버그를 유발하거나 성능에 영향을 줄 수 있는 코드가 있는지 확인합니다
4. Dead code killer: dead code가 있는지 확인하고 보고합니다

## Output

- **Critical** — 보안 침해, 데이터 손실, 핵심 기능 중단처럼 병합 전에 반드시 수정할 문제
- **Warning** — 특정 조건에서 오류나 성능 저하를 일으키거나 유지보수를 어렵게 하는 문제
- **Trivial** — 동작에 영향이 없는 가독성이나 코드 정리 제안

```markdown
### Critical

- **[문제 요약]** (`파일:줄`) — [근거와 영향]. [수정 제안].

### Warning

- **[문제 요약]** (`파일:줄`) — [근거와 영향]. [수정 제안].

### Trivial

- **[문제 요약]** (`파일:줄`) — [근거와 영향]. [수정 제안].
```
