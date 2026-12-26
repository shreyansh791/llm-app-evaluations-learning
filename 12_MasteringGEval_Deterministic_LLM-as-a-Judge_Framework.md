# Mastering G-Eval: The Deterministic LLM-as-a-Judge Framework Explained | CampusX

## Overview

Evaluating Large Language Model (LLM) applications—such as Retrieval-Augmented Generation (RAG) pipelines—has evolved beyond traditional count-based metrics (e.g. exact match, keyword overlap, or heuristic claim ratios) towards judgment-based evaluations. Judgment-based metrics assess complex qualities such as **Correctness**, **Completeness**, **Helpfulness**, **Safety**, and **Style**.

Standard or naïve LLM-as-a-Judge setups rely on prompting an LLM (such as GPT-4) to evaluate an output and return an integer score from 0 to 10. However, this naïve approach suffers from severe non-deterministic variance: score outputs fluctuate significantly between evaluation runs (e.g. jumping between 60% and 85%). 

**G-Eval** is a deterministic evaluation framework introduced in a 2023 research paper designed to overcome the limitations of standard LLM-as-a-Judge setups. It stabilizes evaluations through two key innovations:
1. **Chain-of-Thought (CoT) Evaluation Steps & Scoring Rubrics**: Translating high-level evaluation criteria into explicit, multi-step evaluation rulebooks.
2. **Probability-Weighted Scoring (Log Probabilities)**: Calculating a continuous expected score using token log probabilities rather than relying on raw auto-regressive integer token outputs.
Here is a detailed explanation of the two core innovations of **G-Eval**, illustrated with concrete examples directly from the source material.

---

### Why Standard LLM-as-a-Judge Fails
In a standard LLM-as-a-Judge setup, an evaluator LLM (like GPT-4) is given an input query, an actual output, and an expected output, and is asked to return a score from 0 to 10. However, this naïve method suffers from high variance—running the exact same evaluation multiple times might yield a score of 8 in one run, 6 in the next, and 7 in another. 

G-Eval solves this using two innovations:

---

### 1. Chain-of-Thought (CoT) Evaluation Steps & Scoring Rubrics

#### **The Problem**
Naïve prompting gives the LLM evaluator a high-level, one-line instruction (e.g., *"Compare the actual answer against the expected answer and rate its correctness"*). Because the definition of "correctness" is left ambiguous, the LLM re-interprets the evaluation criteria differently on each API call (e.g., focusing on sentence style in one run, but strict brevity in the next).

#### **The G-Eval Solution & Example**
Instead of a high-level prompt, G-Eval uses **Chain-of-Thought (CoT) prompting** to decompose the high-level criteria into explicit, step-by-step evaluation rules (a "constitution" or rulebook). It also defines explicit **scoring rubrics** to map performance levels to specific score ranges.

* **High-Level Criteria (Naïve approach)**:  
  *"Compare the actual answer against the expected answer and decide how factually correct it is."*

* **G-Eval CoT Evaluation Steps (Rulebook)**:
  1. Compare only factual claims made in the actual output against the expected output.
  2. Mark a claim incorrect **only** if it directly contradicts the expected output or is factually false.
  3. A factually accurate answer must score high even if it is shorter, less detailed, or covers fewer points than the expected output; **do not deduct points for brevity or omitted points**.
  4. Additional correct information must never lower the score.

* **G-Eval Explicit Scoring Rubric**:
  * **9–10**: All factual claims are accurate and match the expected output.
  * **5–8**: Response is mostly correct, but contains minor non-critical inaccuracies.
  * **0–4**: Response contains clear factual errors or direct contradictions.

#### **Why This Works**
By replacing open-ended instructions with a strict rulebook and explicit score ranges, the evaluator LLM has minimal freedom to apply arbitrary (self-willed) criteria, ensuring consistent evaluation logic across every run.

---

### 2. Probability-Weighted Scoring (Log Probabilities)

#### **The Problem**
LLMs generate text auto-regressively by calculating token probabilities at their final output layer and selecting the single candidate token with the highest probability (argmax/softmax selection). When asked to output an integer score (e.g., `0` to `10`), minor shifts in internal token probabilities can cause the top token to flip from `8` to `6`, resulting in large, erratic score jumps between evaluation runs.

#### **The G-Eval Solution & Example**
Instead of taking the single auto-regressive integer token output, G-Eval inspects the **token log probabilities** of the candidate score tokens (tokens `0` through `10`) from the model's output layer. It normalizes these candidate probabilities so they sum to 1.0 and calculates a **continuous probability-weighted average score**.

#### **Step-by-Step Worked Example**

Imagine an LLM judge evaluates an output and assigns the following internal probabilities to the candidate numerical score tokens:
* Token `"8"` \\(\rightarrow\\) Probability = **0.70** (70%)
* Token `"7"` \\(\rightarrow\\) Probability = **0.20** (20%)
* Token `"9"` \\(\rightarrow\\) Probability = **0.05** (5%)

1. **Naïve LLM Judge Result**:  
   Picks the highest probability token (argmax) \\(\rightarrow\\) **Output Score = 8**.

2. **G-Eval Continuous Score Calculation**:
   * **Step A: Normalize candidate probabilities** (divide each by candidate sum \\(0.70 + 0.20 + 0.05 = 0.95\\)):
     * \\(P(\text{"8"}) = \frac{0.70}{0.95} \approx \mathbf{0.737}\\)
     * \\(P(\text{"7"}) = \frac{0.20}{0.95} \approx \mathbf{0.210}\\)
     * \\(P(\text{"9"}) = \frac{0.05}{0.95} \approx \mathbf{0.053}\\)

   * **Step B: Calculate Weighted Sum**:
     \\[\text{Weighted Score} = (8 \times 0.737) + (7 \times 0.210) + (9 \times 0.053)\\]
     \\[\text{Weighted Score} = 5.896 + 1.470 + 0.477 = \mathbf{7.84}\\]

   * **Step C: Scale to 0–1 Range**:
     \\[\text{Normalized Score} = \frac{7.84}{10} = \mathbf{0.784}\\]

3. **Evaluation Threshold Check**:  
   If your pass threshold is set to `0.70`, then \\(0.784 \ge 0.70 \rightarrow \mathbf{PASS}\\).

#### **Why This Works**
If internal token probabilities shift slightly in the next run (e.g., token `"8"` drops slightly while token `"7"` increases), a naïve judge would jump discretely from `8` down to `7`. In contrast, G-Eval's probability-weighted continuous score only shifts minutely (e.g., from `7.84` to `7.78`), keeping evaluation results smooth, stable, and deterministic across runs.

---

## Topics Covered

* Evolution of LLM Evaluation: Count-Based Metrics vs Judgment-Based Metrics
* Architecture of Standard LLM-as-a-Judge Pipelines
* Core Flaws of Standard LLM-as-a-Judge: Criteria Ambiguity & Probabilistic Token Output Variance
* The G-Eval Framework & 2023 Research Paper Foundations
* Innovation 1: Chain-of-Thought (CoT) Evaluation Steps & Constitution Building
* Innovation 2: Log-Probability Weighted Average Scoring Mechanism
* DeepEval Framework Integration & Python Code Implementation
* Explicit Evaluation Steps vs Dynamic CoT Generation
* Explicit Scoring Rubrics & Controlling Score Boundaries
* Implementing Specific Judgment Metrics: Correctness, Completeness, and Brand Style
* Evaluation Suite Execution, Failure Diagnosis, and Determinism Verification

---

## Detailed Notes

### 1. The Need for Judgment-Based Evaluation

Historically, LLM and RAG evaluation relied on heuristic or count-based metrics. For example, claim-based recall metrics broke down generated text into individual atomic claims and verified their presence in the retrieved context using simple ratios. 

While effective for groundedness, count-based metrics cannot measure subjective or holistic qualities:
* **Correctness**: Whether the output is factually true according to real-world ground truth.
* **Completeness**: Whether all essential sub-points of an ideal answer are addressed.
* **Style**: Whether the tone, structure, and pedagogy match a specific persona or brand voice.

To evaluate these qualities, pipelines use an **LLM-as-a-Judge** setup, where an LLM model evaluates the generated answer against a golden dataset (a curated benchmark of questions and expert-written ideal answers).

```text
Question + Expected Answer + Actual Output → LLM Judge Prompt → Score (0–10)
```

---

### 2. Flaws of Naïve LLM-as-a-Judge

When developers implement a basic LLM judge prompt asking the model to rate an answer from 0 to 10, the system exhibits high non-determinism across repeated runs. This volatility stems from two distinct structural problems:

#### Problem 1: Evaluation Criteria Ambiguity (Lack of Constitution)
Providing a high-level one-line prompt (e.g. *"Compare the actual answer against the expected answer and rate correctness from 0 to 10"*) leaves evaluation criteria underspecified. 
* In Call 1, the LLM might focus on sentence structure or brevity.
* In Call 2, it might focus strictly on numerical precision.
Without a rigid rulebook, the LLM re-interprets the evaluation criteria on every API call, introducing variance.

#### Problem 2: Probabilistic Integer Token Selection
LLMs generate text auto-regressively by computing softmax probability distributions over vocabulary tokens at the final output layer. 
When asked for an integer score, the model assigns probabilities to candidate tokens (e.g. token `"7"` = 40%, token `"8"` = 51%, token `"6"` = 9%). Under standard sampling, the highest probability token (`"8"`) is selected. 
Minor shifts in input formatting or temperature can shift token probabilities slightly, causing the discrete output score to jump drastically (e.g. from 6 to 8, or overall pass rates from 75% to 85%).

```text
Transformer Output Layer → Token Probabilities: ["6": 0.09, "7": 0.40, "8": 0.51] → Hard Token Output: "8" (High Variance)
```

---

### 3. The G-Eval Framework Solution

G-Eval directly resolves both flaws using two foundational innovations:

```text
High-Level Criteria → CoT (GPT-4) → Step-by-Step Rulebook → System Prompt + Log Probabilities → Weighted Continuous Score
```

#### Innovation 1: Chain-of-Thought (CoT) Evaluation Steps
Instead of relying on a high-level prompt, G-Eval uses Chain-of-Thought prompting to decompose the evaluation task into 4–5 precise, sequential steps (a "constitution" or "rulebook"). 
* The evaluator model (typically GPT-4 or GPT-4o) generates or executes explicit evaluation steps.
* Example step rulebook for **Correctness**:
  1. Compare only factual claims made in the actual output against the expected output.
  2. Mark a claim incorrect only if it directly contradicts the expected output or is factually false.
  3. Do not deduct points for brevity, shorter length, or omitted points.
  4. Additional accurate facts must never lower the score.

By constraining the model's reasoning process, the LLM has less freedom to apply arbitrary criteria, ensuring deterministic alignment across evaluation runs.

#### Innovation 2: Probability-Weighted Score Calculation
Rather than taking the generated score token directly, G-Eval inspects the top candidate score tokens ($S \in \{0, 1, 2, \dots, 10\}$) and extracts their output log probabilities $P(s_i)$.

G-Eval calculates the continuous expected score $E[\text{Score}]$ using a weighted sum of probabilities:

$$\text{Weighted Score} = \sum_{i=0}^{N} s_i \times P(s_i)$$

Where:
* $s_i$ is the candidate numerical score token (e.g. 1 to 10).
* $P(s_i)$ is the normalized probability of token $s_i$.

**Worked Mathematical Example:**
Suppose an LLM judge evaluates an output and computes candidate token probabilities for scores 7, 8, and 9:
* $P(\text{"7"}) = 0.40$
* $P(\text{"8"}) = 0.51$
* $P(\text{"9"}) = 0.09$

1. **Naïve LLM Judge Output**: Takes the argmax token $\rightarrow \mathbf{8.0}$.
2. **G-Eval Weighted Output**:
   $$\text{Score} = (7 \times 0.40) + (8 \times 0.51) + (9 \times 0.09) = 2.80 + 4.08 + 0.81 = \mathbf{7.69}$$
3. **Normalization**: Divide by 10 to scale to $[0, 1]$:
   $$\text{Normalized Score} = \frac{7.69}{10} = \mathbf{0.769}$$

If the evaluation threshold is $0.70$, $0.769 \ge 0.70 \rightarrow \mathbf{PASS}$.
Because small probability shifts only cause micro-adjustments in the weighted average (e.g. $7.84 \rightarrow 7.83$), the evaluation output remains stable across multiple runs.

---

### 4. Application Across Judgment Metrics

G-Eval can evaluate any judgment-based metric by swapping the evaluation steps and rubrics:

| Metric | Focus | Input Dependencies | Key Rulebook / Rubric Focus |
| :--- | :--- | :--- | :--- |
| **Correctness** | Ground-truth factual accuracy | Question, Actual Output, Expected Output | Penalises factual contradictions; ignores brevity. |
| **Completeness** | Coverage of key details | Question, Actual Output, Expected Output | Compares output coverage against ideal answer sub-points (e.g. A, B, C). |
| **Style** | Tone and brand alignment | Question, Actual Output (No Expected Output needed) | Scores against target persona (e.g. conversational, intuitive, explaining before formalising). |

---

## Code & Practical Examples

The following production code demonstrates setting up G-Eval using the `deepeval` framework in Python to evaluate a RAG pipeline over a Golden Dataset.

### 1. Golden Dataset (`correctness_goldens.json`)
```json
[
  {
    "input": "What is the primary flaw of standard LLM-as-a-Judge?",
    "expected_output": "High variance across evaluation runs caused by ambiguous criteria and probabilistic integer token sampling."
  },
  {
    "input": "How does G-Eval achieve deterministic scores?",
    "expected_output": "By converting criteria into Chain-of-Thought evaluation steps and calculating a log-probability weighted average score."
  }
]
```

### 2. G-Eval Test Suite (`eval_application.py`)
```python
import json
from deepeval import evaluate
from deepeval.metrics import GEval
from deepeval.test_case import LLMTestCase
from deepeval.test_case import LLMTestCaseParams

# 1. Load Golden Dataset
with open("goldens/correctness_goldens.json", "r") as f:
    golden_dataset = json.load(f)

# 2. Initialize RAG Pipeline Mock/Function
def run_rag_pipeline(question: str) -> str:
    # Simulates RAG application execution
    return "G-Eval uses CoT steps and log probabilities to stabilize evaluation variance."

# 3. Define Explicit G-Eval Metric (Bypassing Dynamic CoT Generation)
correctness_metric = GEval(
    name="Correctness",
    evaluation_params=[
        LLMTestCaseParams.INPUT,
        LLMTestCaseParams.ACTUAL_OUTPUT,
        LLMTestCaseParams.EXPECTED_OUTPUT
    ],
    # Providing explicit evaluation steps directly for strict determinism
    evaluation_steps=[
        "Compare the factual claims in the actual output directly against the expected output.",
        "A claim is incorrect only if it contradicts the expected output or real-world facts.",
        "Do not penalise the actual output for conciseness or omitting non-essential details.",
        "Additional accurate facts in the actual output must not reduce the score."
    ],
    # Explicit Scoring Rubric to control score boundaries
    score_rubric={
        "9-10": "All factual claims are completely accurate and match the expected output.",
        "5-8": "The response is mostly correct but contains minor non-critical inaccuracies.",
        "0-4": "The response contains clear factual errors or direct contradictions."
    },
    model="gpt-4o-mini",
    threshold=0.7,
    strict_mode=False  # MUST be False to enable continuous probability-weighted scoring
)

# 4. Construct Test Cases & Run Suite
test_cases = []
for item in golden_dataset:
    actual_output = run_rag_pipeline(item["input"])
    
    test_case = LLMTestCase(
        input=item["input"],
        actual_output=actual_output,
        expected_output=item["expected_output"]
    )
    test_cases.append(test_case)

# 5. Execute Evaluation Pipeline
if __name__ == "__main__":
    evaluate(test_cases=test_cases, metrics=[correctness_metric])
```

---

## Errors & Troubleshooting

| Error / Issue | Root Cause | Solution |
| :--- | :--- | :--- |
| **High score variance despite using G-Eval** | `strict_mode` parameter set to `True` in `GEval` configuration. | Set `strict_mode=False`. Setting it to `True` disables probability weighting and forces integer token outputs. |
| **Score fluctuations across runs** | High-level `criteria` string used instead of explicit `evaluation_steps`. | Pass an explicit `evaluation_steps` list to bypass dynamic CoT generation on every run. |
| **Arbitrary score boundary assignment** | Missing explicit `score_rubric` dictionary. | Provide explicit score ranges (e.g. `9-10`, `5-8`, `0-4`) in `score_rubric` to constrain LLM boundary choices. |
| **Low score on accurate but brief answers** | LLM judge penalising concise responses. | Add an explicit rule: *"Do not deduct points for brevity or omitted points; only incorrect statements count"*. |

---

## Comparisons

### 1. Correctness vs Faithfulness
* **Faithfulness**: Measures whether the generated answer is strictly grounded in the retrieved context documents (prevents hallucinations relative to context).
* **Correctness**: Measures whether the generated answer matches real-world truth and expert ground-truth answers in the Golden Dataset.

### 2. High-Level Criteria vs Explicit Evaluation Steps
* **Dynamic Criteria**: The user supplies a high-level summary prompt; G-Eval uses CoT to generate evaluation steps dynamically. Best during initial exploration.
* **Explicit Evaluation Steps**: The developer hardcodes the step-by-step rulebook directly in the code. Bypasses the CoT API call, increases execution speed, and guarantees 100% deterministic prompt structure.

---

## Best Practices / Common Mistakes

### Best Practices
1. **Iterative Rulebook Development**: Start by passing high-level `criteria` to allow the LLM to propose evaluation steps. Once stable, inspect the generated steps and hardcode them as explicit `evaluation_steps`.
2. **Always Supply Scoring Rubrics**: Define explicit boundaries (`9-10`, `5-8`, `0-4`) to eliminate ambiguity in score assignments.
3. **Keep `strict_mode=False`**: Ensure probability-weighted continuous scoring remains active.
4. **Use Strong Evaluator Models**: Use GPT-4 or GPT-4o variants as the evaluation model for superior CoT reasoning and reliable log probability output.

### Common Mistakes
* **Using Naïve Integer Extraction**: Relying on raw `int(output)` values rather than log probability weighting.
* **Evaluating Style with Expected Answers**: Requiring an `expected_output` for style metrics. Persona and style metrics should evaluate against rubric definitions directly.
* **Penalising Extra Factual Information**: Failing to instruct the judge that additional accurate details must not reduce correctness scores.

---

## End-to-End Flow

```text
[Golden Dataset: Question + Expected Answer]
                  │
                  ▼
         [RAG Application] ──► Generates Actual Output
                  │
                  ▼
      [Assemble LLMTestCase] (Input + Expected Output + Actual Output)
                  │
                  ▼
          [G-Eval Metric] ──► [Supply Evaluation Steps + Scoring Rubric]
                  │
                  ▼
         [LLM Judge Prompt] (GPT-4 / GPT-4o)
                  │
                  ▼
   [Extract Top Token Log Probabilities] (Scores 0–10)
                  │
                  ▼
 [Compute Weighted Continuous Average] ──► (∑ Score_i * P(Score_i)) / 10
                  │
                  ▼
      [Compare against Threshold] ──► Score ≥ Threshold ? PASS : FAIL
```

---

## Key Takeaways

* Naïve LLM-as-a-Judge setups fail in production due to high evaluation score variance caused by ambiguous criteria and probabilistic integer token sampling.
* G-Eval makes LLM evaluation deterministic by combining Chain-of-Thought (CoT) step generation with log-probability weighted score calculations.
* Extracting log probabilities converts discrete integer outputs into stable continuous expected scores.
* Developers should hardcode explicit `evaluation_steps` and `score_rubric` dictionaries to maximize determinism and eliminate evaluation drift across pipeline runs.

---

## Quick Revision

* **What is G-Eval?** A deterministic framework for LLM-as-a-Judge evaluation using CoT steps and log probability weighting.
* **What are the two core innovations of G-Eval?** 
  1. Decomposing criteria into explicit CoT evaluation steps.
  2. Calculating probability-weighted continuous scores from log probabilities.
* **Why does naïve LLM-as-a-Judge fail?** Due to high score variance across runs caused by ambiguous criteria and discrete token output selection.
* **How does G-Eval compute the final score?** $$\text{Normalized Score} = \frac{\sum (s_i \times P(s_i))}{10}$$.
* **What is the purpose of `strict_mode=False` in DeepEval?** It enables continuous probability-weighted scoring instead of discrete integer outputs.

---

## Glossary

* **LLM-as-a-Judge**: An evaluation technique where a Large Language Model is prompted to grade the output of another AI application.
* **G-Eval**: A 2023 evaluation framework that stabilizes LLM judgment using CoT rulebooks and token log probabilities.
* **Golden Dataset**: A benchmark dataset containing input queries paired with curated human expert ideal answers.
* **Chain-of-Thought (CoT)**: A prompting technique that guides models to solve tasks step-by-step.
* **Log Probabilities (Logprobs)**: The logarithm of token probabilities output by a model's final softmax layer.
* **Weighted Score**: An expected continuous value calculated by summing candidate scores multiplied by their normalized probabilities.
* **Scoring Rubric**: Explicit rules mapping performance levels (e.g. 9–10, 5–8, 0–4) to numerical score ranges.
