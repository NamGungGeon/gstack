# gstack

[English](README.md)

직접 만든 스킬과 유용한 외부 스킬을 모아 둔 AI 에이전트 스킬 저장소입니다.

## 설치

```sh
npx skills add NamGungGeon/gstack
```

## 스킬

| 이름 | 설명 | 출처 | 라이선스 | 개별 설치 |
| --- | --- | --- | --- | --- |
| [hello-world](skills/hello-world/SKILL.md) | `hello world` 한 줄로만 응답합니다. | [@NamGungGeon](https://github.com/NamGungGeon) | [MIT](skills/hello-world/LICENSE.md) | `npx skills add NamGungGeon/gstack --skill hello-world` |
| [bro](skills/bro/SKILL.md) | 직전 답변을 전문 용어 없이 쉽고 간결하게 다시 설명합니다. | [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack/skills/bro) | [MIT](skills/bro/LICENSE) | `npx skills add NamGungGeon/gstack --skill bro` |
| [in-your-own-words](skills/in-your-own-words/SKILL.md) | 사용자의 목표와 해결하려는 문제를 에이전트가 이해한 대로 다시 설명합니다. | [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack/skills/in-your-own-words) | [MIT](skills/in-your-own-words/LICENSE) | `npx skills add NamGungGeon/gstack --skill in-your-own-words` |
| [why](skills/why/SKILL.md) | 커밋과 PR 논의를 근거로 설계 결정의 이유와 장단점을 설명합니다. | [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack/skills/why) | [MIT](skills/why/LICENSE) | `npx skills add NamGungGeon/gstack --skill why` |
| [unslop](skills/unslop/SKILL.md) | 글의 의미와 어조를 유지하면서 AI 특유의 표현을 다듬습니다. | [cursor/plugins](https://github.com/cursor/plugins/tree/main/pstack/skills/unslop) | [MIT](skills/unslop/LICENSE) | `npx skills add NamGungGeon/gstack --skill unslop` |
| [code-review](skills/code-review/SKILL.md) | 코드 변경사항을 검토하고 발견한 문제를 심각도별로 보고합니다. | [@NamGungGeon](https://github.com/NamGungGeon) | [MIT](skills/code-review/LICENSE.md) | `npx skills add NamGungGeon/gstack --skill code-review` |
| [mermaid](skills/mermaid/SKILL.md) | 순서와 관계를 Mermaid 다이어그램으로 시각화합니다. | [@NamGungGeon](https://github.com/NamGungGeon) | [MIT](skills/mermaid/LICENSE.md) | `npx skills add NamGungGeon/gstack --skill mermaid` |
| [torture](skills/torture/SKILL.md) | 합의한 목표를 달성할 때까지 작업 공간을 분리한 서브에이전트로 가설을 병렬 검증합니다. | [@NamGungGeon](https://github.com/NamGungGeon) | [MIT](skills/torture/LICENSE.md) | `npx skills add NamGungGeon/gstack --skill torture` |

## 기여

이 저장소는 풀 리퀘스트(PR)를 받지 않습니다.

## 라이선스

- 직접 만든 스킬과 문서에는 [MIT 라이선스](LICENSE.md)를 적용합니다.
- 외부 스킬은 원본 라이선스와 저작권 고지를 유지합니다.

각 스킬 폴더에서 라이선스 전문을 확인할 수 있습니다.
