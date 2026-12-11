# Legal RAG — Hybrid Search Experiment

**Dense Retrieval · BM25 · RRF · Reranking**

한국어 법령 RAG 시스템에서 Dense Retrieval의 한계를 분석하고,
도로교통법 관련 문서를 대상으로 Hybrid Search와 Reranking을
실험한 검색 품질 개선 프로젝트입니다.

## Project Background

초기 Legal RAG 시스템의 평가 과정에서 의미적으로 유사한
조문은 검색되지만, 정확한 법령 용어와 직접 근거 조문이
누락되는 문제가 확인되었습니다.

이를 개선하기 위해 BM25 기반 키워드 검색을 추가하고,
Dense Retrieval과 BM25 검색 결과를 RRF 방식으로 결합했습니다.

[Initial Legal RAG Repository](https://github.com/zczc729/legal-rag)

## Experiment Scope

| Metric | Result |
| --- | ---: |
| Legal PDF Documents | 3 |
| Chunks Before Deduplication | 622 |
| Final Chunks | 553 |
| Intermediate Evaluation Questions | 5 |
| Final Pipeline Evaluation Questions | 10 |

### Document Corpus

- 도로교통법
- 도로교통법 시행령
- 도로교통법 시행규칙

본 실험은 도로교통법 계열 문서를 대상으로 수행했습니다.

초기 Legal RAG의 전체 법령 인덱스와는 별도의 실험이며,
전체 법령에 대한 검색 성능 개선을 의미하지 않습니다.

## Retrieval Pipeline

```mermaid
flowchart TD
    A[User Query] --> B[Dense Retrieval]
    A --> C[BM25 Retrieval]
    B --> D[RRF Fusion]
    C --> D
    D --> E[GTE Reranker]
    E --> F[Context Selection]
    F --> G[Local LLM]
    G --> H[Answer with Legal References]
```

## Key Engineering Decisions

### 1. Dense Retrieval

Jina Embeddings v3와 ChromaDB를 사용하여
사용자 질문과 의미적으로 관련된 법령 조문을 검색합니다.

### 2. BM25 Retrieval

한국어 형태소 분석 기반 토큰화를 적용하여
법령 용어와 핵심 키워드가 포함된 조문을 검색합니다.

의미 기반 검색에서 누락될 수 있는 직접 근거를
보완하는 검색 경로로 활용했습니다.

### 3. Reciprocal Rank Fusion

Dense Retrieval과 BM25의 검색 순위를 결합하여
서로 다른 검색 점수 체계에 의존하지 않는
통합 후보 순위를 구성했습니다.

RRF 설정: k = 60

### 4. Reranking

GTE Reranker를 사용하여 통합 검색 후보와
사용자 질문의 관련성을 재평가하고 순위를 조정합니다.

### 5. Answer Generation

EEVE-Korean-Instruct-10.8B를 LM Studio에서 실행하고,
검색된 조문을 근거로 한국어 답변을 생성합니다.

## Evaluation

검색 성능과 최종 답변 품질을 구분하여 검토했습니다.

| Evaluation Criteria | Description |
| --- | --- |
| Evidence Retrieval | 직접 근거 조문의 포함 여부 |
| Document Ranking | 관련 조문의 최종 검색 순위 |
| Evidence Utilization | 검색 근거의 답변 반영 여부 |
| Citation Accuracy | 법령명 및 조문 번호의 일치 여부 |
| Hallucination | 검색 근거에 없는 내용의 생성 여부 |

중간 검색 실험 5문항과 최종 파이프라인 10문항을
별도로 검토했습니다.

저장된 결과는 당시 평가 Notebook과 실행 코드에서 얻었습니다. 현재 공개 모듈은 PDF 정제·조문 분할 규칙과 BM25 불용어·복합어 사전이 당시 실행본과 일부 다릅니다. 공개 모듈을 다시 실행하면 검색 순위와 답변 결과가 달라질 수 있습니다.

현재 결과는 소규모 실험과 질의별 사례 분석이며,
전체 정확도나 일반화 성능을 확정하는 평가가 아닙니다.

## Case Studies

| Question Type | Observation |
| --- | --- |
| 어린이 보호구역 제한속도 | 직접 근거 조문이 최종 1위에 위치 |
| 주차위반 차량 견인 | 관련 시행령 및 시행규칙 검색, 일부 조문 오인용 |
| 운전 중 휴대폰 사용 | 사용자 표현과 법령 표현 차이로 직접 근거 누락 |
| 스쿨존 속도위반 처벌 | 규정 조문은 검색됐으나 처분 기준 검색 부족 |

검색 결과가 적절하더라도 최종 답변에서
조문 번호를 잘못 인용할 수 있음을 확인했습니다.

이를 통해 Retrieval 성능과 Answer Generation의
신뢰성을 별도로 검증할 필요성을 확인했습니다.

## Tech Stack

| Category | Technology |
| --- | --- |
| Language | Python |
| PDF Processing | PyMuPDF |
| Embedding | Jina Embeddings v3 |
| Vector Database | ChromaDB |
| Tokenization | Okt |
| Sparse Retrieval | BM25 |
| Rank Fusion | RRF |
| Reranker | GTE Reranker |
| LLM | EEVE-Korean-Instruct-10.8B |
| LLM Serving | LM Studio |

## Repository Structure

| Directory | Description |
| --- | --- |
| src/ | 검색 및 답변 생성 파이프라인 |
| notebooks/ | 단계별 검색 및 평가 실험 |
| data_sample/ | 샘플 평가 질의 및 결과 |
| docs/ | 기술 문서 및 실패 사례 분석 |
| assets/ | 파이프라인 관련 자료 |
| requirements.txt | Python 의존성 |

원본 법령 PDF 및 대용량 벡터 데이터베이스는
저장소에 포함하지 않았습니다.

## Technical Documentation

- [Pipeline](docs/pipeline.md)
- [Evaluation Report](docs/evaluation_report.md)
- [Failure Analysis](docs/failure_analysis.md)
- [Prompt Template](docs/prompt_template.md)

## Limitations & Future Work

- 법령 용어와 사용자 표현을 연결하는 동의어 처리
- 규정 확인형 및 위반 처분형 질문 분류
- 메타데이터 기반 조문 인용
- 항·호 단위 세부 검색
- Recall@K, MRR, nDCG 기반 정량 평가
- 평가 질의 및 법령 코퍼스 확대

## Related Projects

- [Legal RAG](https://github.com/zczc729/legal-rag)
- [RAG RetrieverBench](https://github.com/zczc729/rag-retrieval-evaluation)

## Note

본 프로젝트는 개인 학습 및 포트폴리오 목적으로
진행한 법령 검색 실험입니다.

생성된 답변은 실제 법률 자문을 대체하지 않습니다.
