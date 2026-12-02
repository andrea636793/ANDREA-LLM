# ANDREA-LLM V0.12

Independent Language Model Research Engine

## Latest Development Update

- Korean text processing
- Parquet data adaptation
- Integrated language model research engine
- Automated regression tests: 237/237 passed

[Read the V0.12 integration report](integration-v0.12.md)

The model evaluation metrics below are from V0.11.
No additional model training was performed for V0.12.

---

## V0.11 Research Report


**Research Report | 2026-12-02**

## Project Overview

ANDREA-LLM is an independent experimental language model research engine implemented in Python and PyTorch.

외부 사전학습 LLM에 의존하지 않고 데이터 처리, 토크나이저, Transformer, 학습, 추론 및 평가 시스템을 직접 구현하는 연구 프로젝트입니다.

## Development Milestones

| Version | Capability |
|---|---|
| V0.1 | Transformer implementation |
| V0.2 | Data collection and preprocessing |
| V0.3 | BPE tokenizer |
| V0.4 | Streaming and memory-mapped token storage |
| V0.5 | Epoch sampling and resumable checkpoints |
| V0.6 | Inference and generation benchmarks |
| V0.7 | Learning rate scheduling |
| V0.8 | Adaptive training control |
| V0.9 | Exact arithmetic verification |
| V0.10 | Configurable Transformer architecture |
| V0.11 | Independent QA and answer-only training |

## Development Environment

| Component | Specification |
|---|---|
| CPU | Intel Core i9-13900 |
| GPU | NVIDIA GeForce RTX 4070 12GB |
| RAM | 32GB DDR5 |
| Language | Python |
| Framework | PyTorch |
| Tokenizer | BPE, vocabulary 8192 |
| Parameters | 9,064,448 |
| Context | 512 tokens |
| Automated tests | 186 passed |

## Dataset

GSM8K mathematical reasoning dataset.

| Split | Questions | Answer targets |
|---|---:|---:|
| Training | 6,758 | 641,135 |
| Validation | 715 | 69,785 |

The original dataset is not redistributed here.

## Prompt Encoding Correction

The previous inference pipeline automatically appended an EOS token to unfinished question-answer prompts.

A controlled experiment with unchanged model weights reduced role-marker regeneration from 100% to 3.125% after removing the premature EOS token.

The ablation evaluated 192 responses and reproduced all 64 historical legacy responses.

## Five-Epoch Common QA Evaluation

| Model | Train PPL | Validation PPL | Validation accuracy | Generalization gap |
|---|---:|---:|---:|---:|
| D-medium-512 | 9.3621 | 12.9797 | 52.8996% | 0.3267 |
| F-QA-full | 7.1048 | 12.2223 | 53.6519% | 0.5425 |
| G-QA-answer-only | 6.0946 | 12.4912 | 54.3799% | 0.7176 |

## Mathematical Reasoning Benchmark

32 validation questions, two decoding strategies, three models, 192 generated responses.

| Model | Strategy | Exact final-number matches | Arithmetic accuracy | Role restart | Strict joint |
|---|---|---:|---:|---:|---:|
| D-medium-512 | greedy | 1/32 | 19.59% | 3.125% | 0 |
| D-medium-512 | sample | 1/32 | 11.65% | 3.125% | 0 |
| F-QA-full | greedy | 2/32 | 15.22% | 0.000% | 0 |
| F-QA-full | sample | 2/32 | 14.56% | 0.000% | 0 |
| G-QA-answer-only | greedy | 0/32 | 23.00% | 0.000% | 0 |
| G-QA-answer-only | sample | 0/32 | 13.33% | 0.000% | 0 |

## Research Findings

- Independent QA models achieved better common validation answer-token metrics than the stream model.
- The full-loss QA model achieved the lowest validation answer perplexity.
- The answer-only model achieved the highest validation token accuracy but a larger generalization gap.
- Neither objective demonstrated reliable mathematical reasoning at this training scale.
- Six final-number matches were observed, but all failed the strict joint criterion.

## Limitations

This is a small experimental model, not a production-ready mathematical assistant.

Teacher-forced token accuracy is not problem-solving accuracy. The generation benchmark uses a repeatedly evaluated validation subset, not an untouched test set.

The D/F comparison also differs in batching and learning-rate schedules. The F/G comparison controls these settings but uses only one seed.

Arithmetic verification alone does not establish semantic correctness.

## Experimental Results

- [Learning curves](learning-curve.csv)
- [Common QA evaluation](common-qa-evaluation.csv)
- [Reasoning benchmark](reasoning-comparison.csv)

## Next Research Directions

- Length bucketing and training efficiency
- Larger-scale dataset preparation and pretraining
- Independent test-set evaluation
- Multi-seed objective comparisons
- Improved mathematical reasoning

## Research Snapshot

- Date: 2026-12-02
- Version: V0.11
- Final verified experiment: STEP 181
- Automated tests: 186/186

This public report contains aggregate experimental statistics only. Model weights, raw data, credentials and internal development history are not included.
