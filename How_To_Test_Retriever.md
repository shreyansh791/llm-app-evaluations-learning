# Evaluating RAG Retrievers: Hands-On Guide

A comprehensive repository for building, testing, evaluating, and systematically optimizing **Retrieval-Augmented Generation (RAG)** retrievers using **LangChain**, **Chroma DB**, and the **DeepEval** framework.

---

## 📌 Table of Contents
- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Evaluation Methodology & Metrics](#evaluation-methodology--metrics)
  - [Contextual Recall](#contextual-recall)
  - [Contextual Precision](#contextual-precision)
  - [The Precision-Recall Trade-off and K](#the-precision-recall-trade-off-and-k)
- [Golden Dataset & LLM-as-a-Judge](#golden-dataset--llm-as-a-judge)
- [Project Directory Structure](#project-directory-structure)
- [Code Implementation](#code-implementation)
- [Experimental Results & Optimization Progression](#experimental-results--optimization-progression)
- [Troubleshooting & Best Practices](#troubleshooting--best-practices)

---

## 🔍 Overview

In Retrieval-Augmented Generation (RAG) applications, overall system quality depends directly on the quality of retrieved context. A weak retriever supplies noisy or incomplete context to the LLM generator, leading to hallucinations, inaccurate answers, or elevated API costs.

This repository demonstrates a **component-wise development lifecycle**: building and evaluating the retriever in isolation before assembling the full end-to-end generator pipeline.

```text
User Query Q → Embedding Model → Vector DB Search → Top-K Chunks C → Reranker → LLM Generator → Final Answer
```

---

## 📐 Evaluation Methodology & Metrics

Retrieval metrics measure two primary failure modes:
1. **Missed Context (Low Recall)**: Ground-truth chunks required to answer the query are absent from the retrieved set.
2. **Noisy Context (Low Precision)**: Retrieved set contains irrelevant chunks alongside useful ones, polluting the generation context.

### Contextual Recall
Measures the proportion of ground-truth relevant context in the database that was successfully retrieved.

$$\text{Contextual Recall} = \frac{\text{Count of Relevant Contexts Retrieved}}{\text{Total Count of Relevant Contexts Available in Vector DB for Query } Q}$$

### Contextual Precision
Measures the proportion of retrieved chunks that are relevant to the query, penalizing noisy context and accounting for chunk rank order.

$$\text{Contextual Precision} = \frac{\text{Count of Relevant Contexts Retrieved}}{\text{Total Count of Contexts Retrieved } (K)}$$

### The Precision-Recall Trade-off and K
- **Increasing K (e.g., K=5 to 10)**: Boosts **Recall** by catching missed chunks, but degrades **Precision** by introducing extra noise.
- **Decreasing K (e.g., K=5 to 3)**: Improves **Precision** by filtering lower-ranked noise, but risks lowering **Recall**.

---

## 🎯 Golden Dataset & LLM-as-a-Judge

Traditional reference datasets map questions directly to specific document **Chunk IDs** (`Question_1 -> [Chunk_72, Chunk_81]`). However, modifying chunking parameters (`chunk_size`, `chunk_overlap`) changes chunk boundaries and invalidates hardcoded Chunk IDs.

To solve this, the **LLM-as-a-Judge paradigm** pairs questions with ground-truth **Ideal Answers** extracted strictly from source transcripts:

```text
Golden Test Case = {
    "Question": Q,
    "Ideal Answer": A_ideal
}
```

During evaluation, an LLM judge (such as GPT-4o) dynamically checks whether the retrieved raw text chunks contain the factual claims needed to support the `Ideal Answer`.

---

## 📁 Project Directory Structure

```text
evaluating-rag-retrievers/
├── data/
│   └── transcript.txt           # Lecture/Video source transcripts
├── datasets/
│   └── golden_dataset.json      # Questions & Ideal Answers reference dataset
├── src/
│   ├── __init__.py              # Package initializer
│   ├── ingest.py                # Text loading, chunking & Chroma DB indexing
│   ├── retriever.py             # Vector store retrieval & Cross-Encoder reranking
│   └── evaluate.py              # DeepEval metric setup & test execution
└── README.md                    # Project documentation
```

---

## 💻 Code Implementation

### 1. Data Ingestion & Indexing (`src/ingest.py`)

```python
from langchain_community.document_loaders import TextLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from langchain_openai import OpenAIEmbeddings
from langchain_community.vectorstores import Chroma

def build_vectorstore(
    file_path: str = "data/transcript.txt",
    persist_directory: str = "chroma_db",
    chunk_size: int = 1000,
    chunk_overlap: int = 150,
    embedding_model: str = "text-embedding-3-small"
):
    loader = TextLoader(file_path)
    documents = loader.load()

    text_splitter = RecursiveCharacterTextSplitter(
        chunk_size=chunk_size,
        chunk_overlap=chunk_overlap,
        separators=["\n\n", "\n", " ", ""]
    )
    chunks = text_splitter.split_documents(documents)

    embeddings = OpenAIEmbeddings(model=embedding_model)
    vectorstore = Chroma.from_documents(
        documents=chunks,
        embedding=embeddings,
        persist_directory=persist_directory
    )
    return vectorstore
```

### 2. Retriever & Cross-Encoder Reranker (`src/retriever.py`)

```python
from langchain_community.vectorstores import Chroma
from langchain_openai import OpenAIEmbeddings
from sentence_transformers import CrossEncoder

class AdvancedRetriever:
    def __init__(
        self,
        persist_directory: str = "chroma_db",
        embedding_model: str = "text-embedding-3-small",
        use_reranker: bool = False
    ):
        embeddings = OpenAIEmbeddings(model=embedding_model)
        self.vectorstore = Chroma(
            persist_directory=persist_directory,
            embedding_function=embeddings
        )
        self.use_reranker = use_reranker
        if use_reranker:
            self.reranker = CrossEncoder("cross-encoder/ms-marco-MiniLM-L-6-v2")

    def retrieve(self, query: str, top_k: int = 5):
        fetch_k = top_k * 2 if self.use_reranker else top_k
        docs = self.vectorstore.similarity_search(query, k=fetch_k)

        if not self.use_reranker:
            return docs[:top_k]

        pairs = [[query, doc.page_content] for doc in docs]
        scores = self.reranker.predict(pairs)
        scored_docs = sorted(zip(docs, scores), key=lambda x: x[1], reverse=True)
        return [doc for doc, score in scored_docs[:top_k]]
```

### 3. DeepEval Evaluation Suite (`src/evaluate.py`)

```python
import json
from deepeval import evaluate
from deepeval.test_case import LLMTestCase
from deepeval.metrics import ContextualRecallMetric, ContextualPrecisionMetric
from src.retriever import AdvancedRetriever

def run_evaluation():
    retriever = AdvancedRetriever(use_reranker=True)
    
    with open("datasets/golden_dataset.json", "r") as f:
        golden_data = json.load(f)

    test_cases = []
    for item in golden_data:
        query = item["question"]
        ideal_answer = item["ideal_answer"]
        
        retrieved_docs = retriever.retrieve(query, top_k=5)
        retrieved_contexts = [doc.page_content for doc in retrieved_docs]

        test_case = LLMTestCase(
            input=query,
            actual_output="Retriever evaluation only",
            expected_output=ideal_answer,
            retrieval_context=retrieved_contexts
        )
        test_cases.append(test_case)

    recall_metric = ContextualRecallMetric(threshold=0.7, model="gpt-4o", include_reason=True)
    precision_metric = ContextualPrecisionMetric(threshold=0.7, model="gpt-4o", include_reason=True)

    results = evaluate(test_cases=test_cases, metrics=[recall_metric, precision_metric])
    return results
```

---

## 📊 Experimental Results & Optimization Progression

Five sequential experiments were performed to optimize retriever performance:

| Experiment | Configuration | Contextual Recall | Contextual Precision | Test Failures (out of 15) | Key Outcome & Takeaway |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Run 1: Baseline** | `chunk_size=750`, `overlap=100`, `text-embedding-3-small`, K=5, No Reranker | **80%** | **80%** | 5 / 15 | Baseline configuration; 5 failures due to split semantic context. |
| **Run 2: Larger Chunks** | `chunk_size=1000`, `overlap=150`, `text-embedding-3-small`, K=5, No Reranker | **97%** | **83%** | 3 / 15 | +17% Recall improvement by preserving larger contiguous context blocks. |
| **Run 3: Cross-Encoder Reranker** | `chunk_size=1000`, `overlap=150`, `text-embedding-3-small`, K=5, **+ CrossEncoder** | **92%** | **85%** | 2 / 15 | Reranking improved rank order and Precision by placing relevant context at rank 1–2. |
| **Run 4: Upgrade Embeddings** | `chunk_size=1000`, `overlap=150`, **`text-embedding-3-large`**, K=5, + CrossEncoder | **100%** | **85%** | 1 / 15 | High-dimensional embeddings captured subtle semantic domain nuances. |
| **Run 5: Optimal K Parameter** | `chunk_size=1000`, `overlap=150`, `text-embedding-3-large`, **K=3**, + CrossEncoder | **97%** | **93%** | **0 / 15** | Trimming K to 3 eliminated noisy chunks, achieving **0 test failures** and high Precision. |

---

## 🛠️ Troubleshooting & Best Practices

1. **`ModuleNotFoundError: No module named 'src'`**:
   - Ensure an empty `__init__.py` file exists inside `src/`.
   - Run python scripts as modules from the root directory: `python3 -m src.evaluate`.
2. **Golden Dataset Creation**:
   - Always extract `Ideal Answer` text directly from source transcripts rather than external web sources to maintain strict grounding.
3. **Decouple Components**:
   - Never evaluate the full LLM generator until the retriever achieves high Contextual Recall and Contextual Precision.
