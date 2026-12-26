# Evaluating RAG: Testing the Generator & Full Pipeline with the RAG Triad | CampusX

---

## Overview

This session focuses on evaluating RAG (Retrieval-Augmented Generation) systems at two critical levels: **Component-Level Evaluation of the Generator** and **Pipeline-Level Evaluation of the Complete RAG System** using the **RAG Triad** framework. 

Following standard software engineering principles, the evaluation suite is built incrementally by testing individual components in isolation before connecting them into a full pipeline. This follows the previous session, which covered the evaluation of the Retriever component using Recall and Precision metrics.

---

## Topics Covered

* **RAG Evaluation Hierarchy**: Component level, Pipeline level, and Application level.
* **Generator Failure Modes**: Unfaithfulness (Hallucinations) and Answer Irrelevance.
* **Generator Evaluation Metrics**: Faithfulness Score and Answer Relevance Score.
* **Evaluation Datasets**: Role and structure of Golden Datasets vs. Reference-Free Evaluations.
* **LLM-as-a-Judge Mechanics**: Claim decomposition and automated scoring.
* **System Prompt Optimization**: Iterative prompt engineering to improve Generator scores.
* **The RAG Triad Framework**: Inter-relationships between Query, Context, and Generated Answer.
* **Pipeline-Level Metrics**: Contextual Relevance alongside Faithfulness and Answer Relevance.
* **The "Curious Case of the Retriever"**: Explaining discrepancies between high Retriever Precision/Recall and low Contextual Relevance due to intra-chunk noise.

---

## Detailed Notes

### 1. Component-Level Evaluation: Generator Setup & First Principles

#### Architecture & Testing Philosophy
RAG evaluation is structured across three distinct tiers:
1. **Component Level**: Testing the Retriever and Generator independently in isolation.
2. **Pipeline Level**: Testing the integrated flow between the Retriever and Generator.
3. **Application Level**: Evaluating end-to-end user experience, including citation accuracy, completeness, and correctness.

Adopting software engineering best practices, each component is created and evaluated independently prior to integration. Having previously evaluated the Retriever using Recall and Precision, the Generator is constructed and tested next.

```text
Build Retriever → Test Retriever → Build Generator → Test Generator → Connect Pipeline → Test Pipeline
```

#### First Principles Evaluation: Identifying Failure Modes
To evaluate any system effectively, one must analyze its potential failure modes. The Generator component exhibits two primary failure modes:

```text
[Retrieved Context + User Question] → Generator → [Failure Mode 1: Unfaithful Answer (Hallucination)]
                                                 → [Failure Mode 2: Irrelevant Answer (Off-Topic)]
```

##### Failure Mode 1: Unfaithfulness (Hallucination / External Knowledge Addition)
* **Definition**: The Generator receives a user query and retrieved context, but incorporates information from its own model weights that was not present in the provided context.
* **Example**: 
  * *Question*: "Does the CampusX AI Engineering program include live classes?"
  * *Retrieved Context*: Mentions recorded lessons, assignments, projects, and doubt sessions, but omits live classes.
  * *Unfaithful Output*: The generator answers "Yes, live classes are included," inventing details or assuming policy details outside the context.
* **Metric**: **Faithfulness** measures how strictly the generated answer relies *only* on the provided context.
* **Faithfulness vs. Correctness**: Faithfulness does not guarantee real-world truth. If the retrieved context contains incorrect facts, a faithful generator must generate an answer strictly adhering to that incorrect context without correcting it using outside knowledge.

##### Failure Mode 2: Answer Irrelevance
* **Definition**: The generated answer is derived entirely from the retrieved context, but fails to directly answer the user's question.
* **Example**:
  * *Question*: "Does the CampusX AI Engineering program include live classes?"
  * *Retrieved Context*: Describes program features including assignments, recorded modules, and weekly doubt-solving sessions.
  * *Irrelevant Output*: "The program includes coding assignments, projects, recorded lessons, and weekly doubt solving sessions." (This statement is 100% faithful to the context, but fails to answer whether live classes are offered).
  * *Relevant Output*: "The provided context does not confirm that the program includes live classes. It only mentions recorded lessons, assignments, projects, and doubt solving sessions."
* **Metric**: **Answer Relevance** measures whether the output addresses the specific question asked by the user.

---

### 2. Algorithmic Mechanics of Generator Metrics

#### Calculating Faithfulness
* **Dataset Requirement**: Requires a **Golden Dataset** containing two columns: `Question` and `Golden Context`.
* **Isolated Testing Setup**: To isolate the Generator, context is provided directly from the Golden Dataset rather than from a live Retriever.

```text
Golden Question + Golden Context → Generator → Generated Answer
                                                     ↓
Generated Answer → LLM-as-a-Judge → Break into Claims (C1, C2, C3...)
                                                     ↓
Every Claim + Golden Context → LLM-as-a-Judge → Verify Presence (Yes/No)
```

1. The Generator receives the `Question` and `Golden Context` from the dataset and generates an `Answer`.
2. An **LLM-as-a-Judge** decomposes the generated `Answer` into discrete factual claims.
3. The Judge evaluates each claim individually against the `Golden Context`.
4. **Mathematical Formula**:
   $$\text{Faithfulness Score} = \frac{\text{Number of Generated Claims Supported by Golden Context}}{\text{Total Number of Generated Claims}}$$
5. The final score is averaged across all test cases in the dataset.
* *Note on Faithfulness vs. Retriever Recall*: Faithfulness is the conceptual inverse of Recall. Recall measures what fraction of ideal context was successfully retrieved, whereas Faithfulness measures what fraction of the generated answer is grounded in the provided context.

#### Calculating Answer Relevance
* **Reference-Free Evaluation**: Answer Relevance does not require reference contexts or ground-truth answers.

```text
User Question + Generated Answer → LLM-as-a-Judge → Break Answer into Claims
                                                               ↓
Each Claim + User Question → LLM-as-a-Judge → Verify Question Relevance (Yes/No)
```

1. The generated `Answer` is decomposed into individual claims by the LLM Judge.
2. The Judge inspects each claim to determine whether it actively helps answer the user's `Question`.
3. **Mathematical Formula**:
   $$\text{Answer Relevance Score} = \frac{\text{Number of Generated Claims Relevant to User Question}}{\text{Total Number of Generated Claims}}$$

---

### 3. Pipeline-Level Evaluation & The RAG Triad

#### Connecting the Pipeline
The re-ranking Retriever and the optimized Generator are combined into a unified execution script (`rag_pipeline.py`).

#### The RAG Triad Framework
The RAG Triad evaluates the three core relationships between the **Question**, **Retrieved Context**, and **Generated Answer**:

```text
                   [ Question ]
                    /        \
                   /          \
    (Contextual   /            \  (Answer 
     Relevance)  /              \  Relevance)
                /                \
        [ Context ] ------------ [ Answer ]
                   (Faithfulness)
```

1. **Faithfulness** (Answer → Context): Verifies the answer is grounded in retrieved context.
2. **Answer Relevance** (Answer → Question): Verifies the answer addresses the user prompt.
3. **Contextual Relevance** (Context → Question): Verifies the retrieved context contains relevant information for the question.

#### Component-Level vs. Pipeline-Level Comparison
* **Component-Level Evaluation**: The Generator receives high-quality `Golden Context` directly from the static dataset.
* **Pipeline-Level Evaluation**: The Generator receives dynamic `Retrieved Context` produced live by the Retriever component.

#### Calculating Contextual Relevance
Contextual Relevance is reference-free and tests the quality of the Retriever's output.

```text
User Question → Retriever → Fetched Chunks (e.g., K=5)
                                    ↓
LLM-as-a-Judge → Decompose Chunks into Context Claims (e.g., 15 claims)
                                    ↓
Each Context Claim + User Question → LLM-as-a-Judge → Check Relevance (Yes/No)
```

1. The Retriever fetches $K$ context chunks for a given `Question`.
2. The LLM Judge breaks all retrieved chunks into atomic claims.
3. Each claim is evaluated against the `Question` for relevance.
4. **Mathematical Formula**:
   $$\text{Contextual Relevance Score} = \frac{\text{Number of Retrieved Context Claims Relevant to Question}}{\text{Total Number of Retrieved Context Claims}}$$

---

### 4. Diagnostic Case Study: "The Curious Case of the Retriever"

During pipeline testing, a notable metric discrepancy was observed:
* **Component-Level Retriever Metrics**: Recall = **99%**, Precision = **89%**.
* **Pipeline-Level Contextual Relevance**: **42%**.
* **Pipeline-Level Faithfulness & Answer Relevance**: Faithfulness = **93%**, Answer Relevance = **86%**.

#### Root Cause Analysis
* **Recall (99%)**: Indicates that almost all necessary ground-truth information was retrieved somewhere within the fetched context chunks.
* **Precision (89%)**: Indicates that 89% of the retrieved chunks contained at least some relevant information.
* **Contextual Relevance (42%)**: Evaluates sentence-by-sentence claim density across all retrieved chunks. A low score reveals substantial **intra-chunk noise**—meaning that while chunks contain relevant answers, they also include surrounding sentences of irrelevant text.

```text
Large Chunk Size → High Chunk Precision (89%) + High Recall (99%)
                 → Significant Intra-Chunk Noise → Low Contextual Relevance (42%)
```

#### Remediation Strategy
* **Reduce Chunk Size**: Decreasing chunk size during document processing isolates key facts, reduces intra-chunk noise, and improves Contextual Relevance without degrading downstream generation quality.
* **Operational Impact**: As long as final Faithfulness (93%) and Answer Relevance (86%) remain high, lower Contextual Relevance does not harm the final output, though optimizing chunk size improves efficiency.

---

## Code & Practical Examples

### 1. Component-Level Generator Evaluation (`eval_generator.py`)
This script evaluates the Generator in isolation using DeepEval and a Golden Dataset.

```python
import json
from deepeval import evaluate
from deepeval.metrics import FaithfulnessMetric, AnswerRelevanceMetric
from deepeval.test_case import LLMTestCase
from deepeval.models import GPTModel

# Load the Golden Dataset created specifically for Generator evaluation
with open("evals/faithfulness_dataset.json", "r") as f:
    golden_dataset = json.load(f)

# Initialize the LLM-as-a-Judge (GPT-4o-mini)
judge_model = GPTModel(model="gpt-4o-mini")
THRESHOLD = 0.7

test_cases = []

# Loop over the Golden Dataset to construct test cases
for item in golden_dataset:
    query = item["question"]
    golden_context = item["golden_context"]
    
    # Generate response using the Generator in isolation with Golden Context
    # Note: Generator is imported from your module (e.g., generator.generate)
    generated_answer = generator.generate(question=query, context=golden_context)
    
    test_case = LLMTestCase(
        input=query,
        actual_output=generated_answer,
        retrieval_context=golden_context  # Using static Golden Context
    )
    test_cases.append(test_case)

# Define DeepEval metrics
faithfulness_metric = FaithfulnessMetric(
    threshold=THRESHOLD, 
    model=judge_model, 
    include_reason=True
)
answer_relevance_metric = AnswerRelevanceMetric(
    threshold=THRESHOLD, 
    model=judge_model, 
    include_reason=True
)

# Run evaluation in parallel across test cases
evaluate(
    test_cases=test_cases,
    metrics=[faithfulness_metric, answer_relevance_metric]
)
```

### 2. RAG Pipeline Assembly (`rag_pipeline.py`)
Connects the re-ranking Retriever and optimized Generator into a single pipeline.

```python
from src.retriever import RerankingRetriever
from src.generator import Generator

class RAGPipeline:
    def __init__(self):
        self.retriever = RerankingRetriever()
        self.generator = Generator()
        
    def run(self, question: str):
        # 1. Fetch live context chunks
        retrieved_contexts = self.retriever.retrieve(question)
        
        # 2. Generate answer using retrieved live context
        answer = self.generator.generate(question=question, context=retrieved_contexts)
        
        return {
            "answer": answer,
            "retrieved_contexts": retrieved_contexts
        }
```

### 3. Pipeline-Level Evaluation (`eval_rag_pipeline.py`)
Evaluates the full RAG pipeline across all three metrics of the RAG Triad.

```python
import json
from deepeval import evaluate
from deepeval.metrics import (
    FaithfulnessMetric, 
    AnswerRelevanceMetric, 
    ContextualRelevanceMetric
)
from deepeval.test_case import LLMTestCase
from deepeval.models import GPTModel
from src.rag_pipeline import RAGPipeline

# Initialize RAG Pipeline and Judge Model
pipeline = RAGPipeline()
judge_model = GPTModel(model="gpt-4o-mini")
THRESHOLD = 0.7

with open("evals/faithfulness_dataset.json", "r") as f:
    dataset = json.load(f)

test_cases = []

for item in dataset:
    query = item["question"]
    
    # Execute full pipeline: returns answer AND live retrieved contexts
    pipeline_output = pipeline.run(query)
    
    test_case = LLMTestCase(
        input=query,
        actual_output=pipeline_output["answer"],
        retrieval_context=pipeline_output["retrieved_contexts"]  # Dynamic context from Retriever
    )
    test_cases.append(test_case)

# Define all three RAG Triad metrics
faithfulness_metric = FaithfulnessMetric(threshold=THRESHOLD, model=judge_model)
answer_relevance_metric = AnswerRelevanceMetric(threshold=THRESHOLD, model=judge_model)
contextual_relevance_metric = ContextualRelevanceMetric(threshold=THRESHOLD, model=judge_model)

# Run evaluation suite
evaluate(
    test_cases=test_cases,
    metrics=[
        faithfulness_metric, 
        answer_relevance_metric, 
        contextual_relevance_metric
    ]
)
```

---

## Errors & Troubleshooting

* **Low Generator Answer Relevance**: 
  * *Cause*: System prompt permits hedging or listing irrelevant context features.
  * *Fix*: Refine the Generator's system prompt iteratively using an LLM (e.g., Claude) to analyze failing test cases and enforce strict query-answering behavior.
* **Low Contextual Relevance despite High Recall/Precision**:
  * *Cause*: Large chunk size introduces irrelevant sentences (intra-chunk noise).
  * *Fix*: Reduce chunk size during document ingestion.
* **Slow Evaluation Suite Execution**:
  * *Fix*: Utilize frameworks like DeepEval that process test cases in parallel rather than sequentially.

---

## Comparisons

| Feature / Metric | Focus / Input Source | Primary Goal | Formula / Benchmark |
| :--- | :--- | :--- | :--- |
| **Faithfulness** | Answer vs. Context | Ensure no hallucinated facts are added. | $$\frac{\text{Valid Claims in Context}}{\text{Total Generated Claims}}$$ |
| **Correctness** | Answer vs. Ground Truth | Ensure output reflects real-world truth. | Measured at Application Level. |
| **Answer Relevance** | Answer vs. Question | Ensure output directly answers the query. | $$\frac{\text{Query-Relevant Claims}}{\text{Total Generated Claims}}$$ |
| **Contextual Relevance** | Context vs. Question | Ensure retrieved chunks contain minimal noise. | $$\frac{\text{Query-Relevant Context Claims}}{\text{Total Context Claims}}$$ |
| **Retriever Precision** | Retrieved Chunks vs. Relevant Set | Check if retrieved chunks contain target info. | Proportion of useful chunks. |
| **Component vs. Pipeline Evaluation** | Isolated Component vs. Integrated Pipeline | Isolate root cause failures before integration. | Golden Context vs. Live Retrieved Context. |

Here is a breakdown of the **required `LLMTestCase` parameters** for each specific RAG evaluation metric (as used in evaluation frameworks like DeepEval):

---

### Required `LLMTestCase` Parameters by Metric

| Metric Name | Target Component / Level | Required `LLMTestCase` Parameters | Parameter Details | Evaluation Type |
| :--- | :--- | :--- | :--- | :--- |
| **Faithfulness** | Generator / Pipeline | `input`, `actual_output`, `retrieval_context` | • **`input`**: User Query / Question<br>• **`actual_output`**: Answer generated by LLM<br>• **`retrieval_context`**: List of retrieved or golden context chunks | **Reference-Based**<br>(Verifies Answer is grounded in Context) |
| **Answer Relevance** | Generator / Pipeline | `input`, `actual_output` | • **`input`**: User Query / Question<br>• **`actual_output`**: Answer generated by LLM | **Reference-Free**<br>(Verifies Answer directly addresses Question) |
| **Contextual Relevance** | Retriever / Pipeline | `input`, `retrieval_context` | • **`input`**: User Query / Question<br>• **`retrieval_context`**: List of retrieved context chunks | **Reference-Free**<br>(Verifies claim density & noise in Context) |
| **Contextual Precision** | Retriever | `input`, `retrieval_context`, `expected_output` | • **`input`**: User Query / Question<br>• **`retrieval_context`**: List of retrieved chunks<br>• **`expected_output`**: Ground-truth target output / reference context | **Reference-Based**<br>(Checks if top retrieved chunks contain target info) |
| **Contextual Recall** | Retriever | `input`, `retrieval_context` (or `actual_output`), `expected_output` | • **`input`**: User Query / Question<br>• **`retrieval_context`**: List of retrieved chunks<br>• **`expected_output`**: Ground-truth target output / ideal context | **Reference-Based**<br>(Checks fraction of ground-truth info retrieved) |

---

### Key Code Comparison

#### 1. Faithfulness & Answer Relevance Test Case (Generator Level)
```python
test_case = LLMTestCase(
    input="Does the program include live classes?",       # Query
    actual_output=generated_answer,                       # Output from Generator
    retrieval_context=[golden_context_or_retrieved]        # Context provided to Generator
)
```

#### 2. Contextual Relevance Test Case (Retriever / Pipeline Level)
```python
test_case = LLMTestCase(
    input="Does the program include live classes?",       # Query
    retrieval_context=live_retrieved_chunks                # Chunks pulled by Retriever
    # actual_output is optional for ContextualRelevanceMetric alone
)
```

#### 3. Contextual Recall & Precision Test Case (Retriever Component Level)
```python
test_case = LLMTestCase(
    input="Does the program include live classes?",       # Query
    retrieval_context=live_retrieved_chunks,               # Chunks pulled by Retriever
    expected_output=ground_truth_ideal_context             # Ground-truth reference from Golden Dataset
)
```

---

I have also updated your full study notes artifact to version **`evaluating-rag-notes-v2.md`** with this metric parameter reference table included. You can access and download it directly from your **Studio** panel.

📊 If you would like to run a synthetic test script to simulate these metric evaluations locally before pushing to GitHub, I can write a mock test runner for you.

---

## Best Practices / Common Mistakes

### Best Practices
1. **Isolated Component Testing**: Test the Generator using a Golden Context dataset before connecting it to the Retriever.
2. **System Prompt Iteration**: Analyze failure reasons from `include_reason=True` and pass failing cases to an LLM to optimize the prompt over 3–4 iterations.
3. **Use Parallel Evaluation**: Run evaluations in parallel to speed up test suites.
4. **Use Cost-Effective Judge Models**: Use models like `GPT-4o-mini` for LLM-as-a-Judge evaluations to balance cost and accuracy.

### Common Mistakes
1. **Conflating Faithfulness with Correctness**: Assuming a faithful answer is factually correct even when the underlying retrieved context is wrong.
2. **Evaluating Everything at Once**: Attempting to evaluate the complete pipeline before verifying individual component scores.
3. **Over-Indexing on Contextual Relevance**: Discarding a pipeline with a lower Contextual Relevance score even when Faithfulness and Answer Relevance are high.

---

## End-to-End Flow

```text
User Question
     │
     ▼
[ Retriever Component ] ──────────────► [ Live Retrieved Context ]
     │                                           │
     ▼                                           ▼
[ Generator Component ] ◄────────────────────────┘
     │
     ▼
[ Generated Answer ]
     │
     ├───► [ Faithfulness Evaluator ] ─────────► (Answer vs. Context)
     │
     ├───► [ Answer Relevance Evaluator ] ────► (Answer vs. Question)
     │
     └───► [ Contextual Relevance Evaluator ] ─► (Context vs. Question)
```

1. **Retriever Ingestion**: User question is passed to the Retriever, generating live context chunks.
2. **Generation**: Question and live context chunks are passed to the Generator to produce an answer.
3. **RAG Triad Scoring**:
   * *Faithfulness*: Evaluates answer claims against context claims.
   * *Answer Relevance*: Evaluates answer claims against the user question.
   * *Contextual Relevance*: Evaluates context claims against the user question.

---

## Key Takeaways

* Evaluating RAG systems requires testing components individually before performing pipeline-level integration tests.
* The Generator has two core failure modes: **Unfaithfulness** (adding external info) and **Answer Irrelevance** (not addressing the prompt).
* System prompt engineering effectively improves Generator performance, increasing Faithfulness to ~96% and Answer Relevance to ~92% in tests.
* The **RAG Triad** consists of **Faithfulness**, **Answer Relevance**, and **Contextual Relevance**.
* High Retriever Precision/Recall paired with low Contextual Relevance indicates **intra-chunk noise**, which can be resolved by reducing chunk size.

---

## Quick Revision

* **Component Evaluation Order**: Retriever → Generator → Integrated Pipeline.
* **Faithfulness Metric**: Reference-based (Answer → Context).
* **Answer Relevance Metric**: Reference-free (Answer → Question).
* **Contextual Relevance Metric**: Reference-free (Context → Question).
* **Primary Optimization Knobs**:
  * *Generator*: System Prompt engineering & LLM model choice.
  * *Retriever / Contextual Relevance*: Chunk size tuning & re-ranking.

---

## Glossary

* **RAG Triad**: Framework assessing the relationships between Question, Context, and Answer via Faithfulness, Answer Relevance, and Contextual Relevance.
* **Faithfulness**: The degree to which an answer is grounded exclusively in the provided context.
* **Answer Relevance**: The degree to which a generated answer directly addresses the user's question.
* **Contextual Relevance**: The proportion of claims within retrieved context chunks that are relevant to the user query.
* **LLM-as-a-Judge**: Using an LLM (e.g., GPT-4o-mini) to evaluate test cases by decomposing outputs into claims and verifying them against rules.
* **Golden Dataset**: A benchmark dataset containing ideal inputs and ground-truth reference contexts or answers.
* **Reference-Free Evaluation**: Evaluation metrics (such as Answer Relevance and Contextual Relevance) that do not require static ground-truth answers for comparison.
* **Intra-Chunk Noise**: Non-relevant text present within a retrieved context chunk that dilutes contextual relevance.
