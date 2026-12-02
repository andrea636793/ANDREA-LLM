# ANDREA-LLM V0.12

**Independent Language Model Research Engine**

데이터부터 언어 모델까지 직접 구현하는 독립적인 AI 연구개발 프로젝트입니다.

[Research Website](https://andrea636793.github.io/ANDREA-LLM/)

## Research Highlights

| Metric | Result |
|---|---:|
| Model Parameters | 9,064,448 |
| Software Tests | 237/237 passed |
| QA Examples | 7,473 |
| Best Validation PPL (V0.11) | 12.2223 |
| Best Token Accuracy (V0.11) | 54.38% |

## System Architecture

Data Collection → Parquet Adapter → Preprocessing → BPE Tokenizer → Transformer → Training → Evaluation

Korean text cleaning is available as a standalone module.

## Learning Performance

![Validation Perplexity](assets/learning-curve.svg)

![Token Accuracy](assets/token-accuracy.svg)

## Research Findings

- Full Loss achieved the lowest validation perplexity.
- Answer-only Loss achieved the highest token accuracy.
- Final-number matches: 6/192.
- Strict joint reasoning criterion: 0/192.

Token accuracy is not mathematical problem-solving accuracy.

V0.12 integrates software modules. Model metrics are from V0.11.

## Research Documents

- [V0.12 Integration Report](integration-v0.12.md)
- [V0.11 Research Report](research-v0.11.md)
- [Learning Curve](learning-curve.csv)
- [QA Evaluation](common-qa-evaluation.csv)
- [Reasoning Comparison](reasoning-comparison.csv)

## Interactive Laboratory

[Browser Training Playground](https://andrea-llm-classroom.amicablesun5.chatgpt.site/)

The browser demonstration is separate from the research model.

## Limitations

Independent test-set evaluation and multi-seed experiments remain necessary.
Raw data, model weights and internal source code are not redistributed.

Research date: 2026-12-02
