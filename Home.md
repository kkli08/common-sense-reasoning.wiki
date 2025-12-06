# CommonsenseQA Explanation Generation Pipeline

This step generates **high-quality short explanations** for the CommonsenseQA (CSQA) dataset using a locally deployed large language model (Qwen), with the goal of creating clean supervision data for training smaller reasoning models (e.g., T5-based models).

Prior to this pipeline, we initially considered using the **CoS-E dataset** as a source of explanations. However, empirical inspection revealed significant quality limitations in those explanations, motivating the design of the current approach.

## Why Not Directly Use CoS-E?

The CoS-E dataset provides human-written explanations for CommonsenseQA questions, but many of these explanations suffer from quality and consistency issues that make them suboptimal for training smaller reasoning models.

Common problems include:

* **Overly vague explanations**
  Example:
  *Question:* When you drive and see someone walking across the street what do we do?
  *Explanation:* "pedestrians always have right of way."
  This does not explicitly connect the question to the chosen answer.

* **Extractive or shallow explanations**
  Some explanations simply restate part of the question without adding reasoning, providing little learning signal.

* **Inconsistent structure and granularity**
  Explanation lengths and styles vary significantly, making it difficult for small models to generalize.

* **Weak alignment with answer selection**
  Many explanations do not clearly justify *why* the correct option is correct relative to alternatives.

For large language models these issues are often tolerable, but for **small sequence-to-sequence models (e.g., T5)** they introduce noise that degrades reasoning performance and increases hallucination.

## Our Approach

To address these issues, we construct a **model-generated explanation dataset** with strict structural constraints, using a two-stage generation process.


## Overview of the Pipeline

The explanation generation pipeline follows a **two-stage approach**:

### **Stage 1: Long Explanation Generation**

For each CommonsenseQA question, the script uses a locally deployed **Qwen (7B Instruct)** model to generate a **2–4 sentence natural-language explanation** that justifies the correct answer.

This stage focuses on:

* Capturing correct, explicit reasoning
* Eliminating hallucinated or irrelevant logic
* Ensuring explanations are faithful to commonsense knowledge
* Properly contrasting the correct option against alternatives (implicitly)

At this stage, verbosity is intentionally allowed in order to ensure reasoning correctness and completeness.


### **Stage 2: Short Explanation Compression**

The long explanation is then **re-written by the same model** into a **single concise sentence**, following a strict and consistent pattern:

* One sentence only
* Begins with **“Because”**
* 10–15 words
* Self-contained
* No mention of answer choices or question text

This design is intentional. Rather than directly generating short explanations from the question, we first let the model reason fully, then compress the reasoning.

This avoids common failure modes such as:

* Missing implicit assumptions
* Shallow paraphrasing
* Unjustified answer statements


## Why Two Stages Are Necessary

Directly prompting models (especially smaller ones) to generate short explanations often produces:

* Fragmented logic
* Restatement of the answer
* Incomplete or misleading reasoning

The two-stage approach ensures:

1. **Correct reasoning first**
2. **Compression second**

By separating reasoning correctness from linguistic compactness, we obtain short explanations that are both **accurate and learnable**.


## Why High-Quality Short Explanations Matter

The downstream task is not only answer selection, but **joint answering and reasoning**:

> Given a question and multiple choices, select the correct answer *and* justify it.

For training small models on this task:

* Long explanations introduce unnecessary generation burden
* Inconsistent explanations confuse learning
* Vague explanations fail to teach reasoning

Short, consistent, high-quality explanations provide:

* Strong alignment between input and supervision
* Low-entropy learning signals
* Better generalization with fewer parameters

This makes them ideal for training **T5-style encoder–decoder models**.


## Output Data Format

Each generated sample contains:

```json
{
  "question": "...",
  "choices": ["...", "...", "...", "...", "..."],
  "answer": "B",
  "short_explanation": "Because ..."
}
```

* `csqa_full.jsonl`: one JSON object per line (recommended for training)
* `csqa_full.csv`: spreadsheet-friendly version for inspection

Only **short explanations** are stored in the final dataset to maximize training efficiency and data quality.


## Running the Script

```bash
python3 csqa_explanation_generation.py
```

## Purpose & Motivation

While large language models already possess strong reasoning abilities, **small models do not**. This pipeline leverages a strong LLM to generate **clean, minimal, and structured reasoning data**, enabling:

* Efficient fine-tuning of smaller models
* Reduced hallucination during training
* Better reasoning generalization
* Lower deployment cost and inference latency

This approach prioritizes **data quality over model size**, which is critical for building reliable and interpretable reasoning systems.
