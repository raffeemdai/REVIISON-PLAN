# RAG Evaluation — Clean Study Notes


refer  :  https://www.youtube.com/watch?v=n4d0i3meSxU

> **Purpose:** Interview-ready and revision-friendly notes prepared from the English translation of the Telugu transcript. The structure is reorganized for learning; the concepts, examples, and emphasis remain based on the source transcript.

---

## 1. Why Do We Need RAG Evaluation?

A RAG chatbot can return an answer without returning a **correct** answer.

### Example: HR annual leave policy

- Actual policy: Employees receive **24 days** of paid annual leave.
- User asks: “How many annual leave days do employees get?”
- Chatbot answers: **34 days**.

Possible causes:

1. The embedding model may not represent the query or documents well.
2. The retriever may fetch the wrong chunks.
3. The correct chunks may be retrieved, but the LLM may generate an incorrect answer.
4. The required information may be missing from the knowledge base.

**Key point:** Evaluating only the final answer does not tell us where the failure occurred. We must evaluate retrieval, generation, and the end-to-end result.

---

## 2. Three Evaluation Checkpoints in a RAG Pipeline

A typical RAG flow is:

```text
User Question
     |
     v
Question Embedding
     |
     v
Vector Database / Search
     |
     v
Top-K Retrieved Chunks (Context)
     |
     v
LLM + Question + Context
     |
     v
Generated Answer
```

Evaluate the pipeline at three levels:

| Checkpoint | Main question | What to evaluate |
|---|---|---|
| **Retrieval quality** | Did we retrieve the right evidence? | Relevance, missing relevant chunks, ranking |
| **Generation quality** | Did the LLM use the evidence correctly? | Faithfulness, groundedness, answer relevance |
| **End-to-end quality** | Is the final answer correct and complete? | Answer correctness, completeness, expected answer comparison |

### Remember

- Retrieval can be good while generation is poor.
- The answer can sound relevant but still be factually wrong.
- A correct-looking answer can be produced from the wrong evidence.
- Each stage needs its own evaluation.

---

## 3. RAG Triad

The RAG Triad evaluates three relationships:

<pre>
             QUESTION
             /      \
            /        \
 Context Relevance  Answer Relevance
          /            \
       CONTEXT ------ ANSWER
             Faithfulness
</pre>

| Relationship | Metric / concept | What it checks |
|---|---|---|
| Question ↔ Context | **Context Relevance** | Is the retrieved context useful for the question? |
| Context ↔ Answer | **Faithfulness** | Are the answer's claims supported by the retrieved context? |
| Answer ↔ Question | **Answer Relevance** | Does the answer address what the user asked? |

### 3.1 Context Relevance

Checks whether the retriever fetches useful information for the user's question.

**Example**

- Question: “How many annual leave days does an employee get?”
- Relevant context: The HR policy section about annual leave.
- Irrelevant context: Maternity leave, health insurance, or office working rules.

A document can belong to the correct department and still be irrelevant to the specific question.

### 3.2 Faithfulness

Checks whether the generated answer is supported by the retrieved context.

**Example**

Retrieved policy says: “Employees receive 24 annual leave days.”

Generated answer says: “Employees receive 24 annual leave days plus 10 additional vacation days.”

The extra 10 days are not supported by the retrieved context. The answer is not fully faithful.

- **Hallucination:** The behavior or unsupported content we want to detect.
- **Faithfulness:** A measure of whether the answer stays grounded in retrieved evidence.

### 3.3 Answer Relevance

Checks whether the answer addresses the user's actual question.

An answer can be relevant to the question but factually incorrect.

**Example**

- Question: “How many annual leave days do employees receive?”
- Answer: “34 days.”

The answer is about annual leave, so it may be relevant. But if the policy says 24 days, it is not correct.

> **Interview distinction:** Answer Relevance is not the same as Answer Correctness.

### Limitation of the RAG Triad

Even when Context Relevance, Faithfulness, and Answer Relevance scores are high, the final answer may still be wrong—for example, if the retrieved document is outdated. Reference-based evaluation is needed as well.

---

## 4. Retrieval Evaluation Metrics

Retrieval evaluation checks whether the search component finds relevant chunks and ranks them usefully.

### What does K mean?

**K is the number of top results considered.**

- `K = 5` means the Top-5 retrieved chunks.
- `Hit@5`, `Recall@5`, and `Precision@5` are calculated using those five results.

Assume that there are **3 relevant chunks in the knowledge base** for a question, and the retriever returns 5 chunks.

### 4.1 Hit@K (Hit Rate)

**Question:** Did the retriever find at least one relevant chunk in the Top K?

For one query:

- `1` — at least one relevant chunk appears in the Top K.
- `0` — no relevant chunk appears in the Top K.

Across many questions, average the individual hit values.

**Example**

- 100 test questions
- 90 questions have at least one relevant result in the Top 5

`Hit@5 = 90 / 100 = 90%`

**What it tells us:** Whether retrieval found at least one useful result.

**Limitation:** It does not tell us whether all relevant chunks were retrieved.

### 4.2 Recall@K

**Question:** Out of all relevant chunks, how many did the retriever find in the Top K?

```text
Recall@K =
(Number of relevant chunks retrieved in Top K)
------------------------------------------------
(Total number of relevant chunks for the query)
```

**Example**

There are 3 relevant chunks in the knowledge base.

- Retrieved all 3: `Recall@5 = 3/3 = 100%`
- Retrieved 2: `Recall@5 = 2/3 ≈ 67%`

**Why it matters**

Recall is important when a question requires information from multiple documents. If an important clause or policy section is missed, the answer may be incomplete.

### 4.3 Precision@K

**Question:** Of the chunks retrieved in the Top K, how many are relevant?

```text
Precision@K =
(Number of relevant chunks retrieved in Top K)
------------------------------------------------
(Total number of chunks retrieved in Top K)
```

**Example**

- Retrieved chunks: 5
- Relevant chunks among them: 3

`Precision@5 = 3/5 = 60%`

The other 40% are irrelevant to the question.

**Why it matters**

Irrelevant chunks:
- Consume context-window tokens.
- Add noise to the prompt.
- Can distract or confuse the LLM.
- May reduce answer quality.

### 4.4 Mean Reciprocal Rank (MRR)

**Question:** How high is the **first relevant result** in the ranking?

For each query:

```text
Reciprocal Rank (RR) = 1 / rank of the first relevant result
```

Examples:

| Rank of first relevant chunk | Reciprocal rank |
|---:|---:|
| 1 | 1.00 |
| 2 | 0.50 |
| 4 | 0.25 |
| 8 | 0.125 |
| No relevant result in Top K | 0 |

Average the reciprocal ranks across all queries:

```text
MRR = Average of Reciprocal Rank across queries
```

**What it rewards:** Placing the first relevant chunk near the top.

**Limitation:** MRR considers only the first relevant result. It does not measure the ranking positions of all the other relevant chunks.

### 4.5 Mean Average Precision (MAP)

**Question:** How well are **all relevant results** ranked near the top?

For one query:

1. Find the positions where relevant chunks appear.
2. Calculate Precision at each of those relevant positions.
3. Average those precision values to get Average Precision (AP).

Then average AP across all queries to get MAP.

**Example**

Relevant chunks appear at ranks 1, 7, and 10:

| Relevant result rank | Precision at that rank |
|---:|---:|
| 1 | 1/1 = 1.00 |
| 7 | 2/7 ≈ 0.286 |
| 10 | 3/10 = 0.30 |

```text
AP = Average of the precision values at relevant ranks
MAP = Average AP across all queries
```

**Why MAP is useful**

It evaluates the ranking of multiple relevant results, rather than considering only the first relevant result as MRR does.

### 4.6 NDCG — Normalized Discounted Cumulative Gain

**Question:** Are the **most useful results** ranked highest?

Not every document has the same level of relevance. A chunk may be:

- Highly relevant — score 3
- Normally relevant — score 1
- Irrelevant — score 0

NDCG supports graded relevance. It rewards systems that place more useful chunks near the top and compares the actual ranking with an ideal ranking.

- A score closer to **1** indicates a better ranking.
- The ranking position matters: highly useful results should appear earlier.

### Retrieval Metrics — Quick Comparison

| Metric | Remember it as | Main focus |
|---|---|---|
| **Hit@K** | Did we find at least one? | Retrieval success |
| **Recall@K** | How many relevant chunks did we find? | Coverage |
| **Precision@K** | How many retrieved chunks are relevant? | Result quality |
| **MRR** | Where is the first relevant result? | First relevant rank |
| **MAP** | Where are all relevant results? | Ranking of all relevant results |
| **NDCG** | Are the most useful results at the top? | Graded relevance and ranking |

### Recall vs Precision — Do Not Confuse Them

| Recall | Precision |
|---|---|
| Starts with all relevant chunks | Starts with retrieved chunks |
| Measures how many relevant chunks were found | Measures how many retrieved chunks are relevant |
| Low recall means relevant information was missed | Low precision means too many irrelevant chunks were retrieved |
| Important for multi-document coverage | Important for reducing irrelevant context |

---

## 5. Generation Evaluation Metrics

Retrieval metrics alone are not enough. Even if the retriever finds all relevant chunks, the LLM may still generate an incorrect answer.

### 5.1 Faithfulness / Groundedness

Checks whether the generated answer is supported by the retrieved context.

A claim-level approach:

1. Break the answer into individual factual claims.
2. Check each claim against the retrieved context.
3. Count supported claims.
4. Divide supported claims by total claims.

**Example**

Retrieved context: Employees receive 24 annual leave days.

Generated answer:
- Claim 1: Employees receive 24 annual leave days. — Supported.
- Claim 2: Employees receive 10 additional vacation days. — Not supported.

```text
Faithfulness = Supported claims / Total claims
             = 1 / 2
             = 50%
```

Different evaluation frameworks may implement the calculation differently, but the central idea is to verify claims against evidence.

### 5.2 Answer Relevance

Checks whether the answer addresses the user's question.

A response may be on-topic but wrong. For example, “34 days” is related to a question about annual leave, but it is incorrect if the authoritative policy says 24 days.

### 5.3 Answer Correctness

Checks whether the generated answer matches a trusted expected answer.

**Example: Policy version mismatch**

- Older policy: 24 days.
- Latest policy: 28 days.
- Retriever fetches the old policy.
- LLM answers 24 days.

The answer may be faithful to the retrieved document, but it is wrong according to the latest authoritative policy.

**Key distinction**

- **Faithfulness:** Is the answer supported by the context that was retrieved?
- **Answer Correctness:** Does the answer match the trusted expected answer?

### 5.4 Completeness

Checks whether the answer includes the information needed to answer the question fully. The transcript identifies completeness as an end-to-end generation outcome to monitor, especially when multiple pieces of evidence are required.

---

## 6. RAG Triad vs Reference-Based Evaluation

The RAG Triad evaluates relationships among the question, retrieved context, and generated answer.

A golden dataset adds trusted reference information.

| Evaluation relationship | What it checks |
|---|---|
| Golden reference ↔ Retrieved context | Did retrieval fetch the expected supporting evidence? |
| Expected answer ↔ Generated answer | Does the answer agree with the expected answer? |
| Retrieved context ↔ Generated answer | Is the answer grounded in the retrieved evidence? |

**Why both are needed**

- The RAG Triad helps diagnose context relevance, faithfulness, and answer relevance.
- Reference-based evaluation checks the output against a trusted expected answer and, where available, expected evidence.
- A system can be faithful to an outdated document and still produce an incorrect answer.

The transcript presents this reference-based triangle as a useful mental model, not as a separate officially standardized RAG Triad.

---

## 7. Golden Dataset

A **golden dataset** is a collection of validated evaluation examples.

A test example can contain:

| Field | Meaning |
|---|---|
| User question | The question sent to the RAG application |
| Expected answer | The trusted answer the system should produce |
| Expected supporting evidence | Documents or chunks that should support the answer, when available |
| Question category | The type or category of the question |

### Include questions the system should not answer

A reliable RAG system must know when the knowledge base does not contain the required information.

Include examples where:
- The answer is absent from the documents.
- The question is ambiguous.
- The information is conflicting or date-sensitive.

The expected behavior may be to abstain rather than invent an answer.

### How to Create a Golden Dataset

1. **Collect trusted source documents.** Examples include HR policies, contracts, and onboarding guides.
2. **Generate candidate questions.** An LLM can help create realistic questions from the documents.
3. **Prepare expected answers.** An LLM may assist, but a human should create or verify the answers.
4. **Validate each example.** Check the question, answer, and supporting evidence.
5. **Cover different question types and difficulty levels.** Include factual, multi-document, calculation, ambiguous, date-sensitive, conflicting, and unanswerable questions.
6. **Version the dataset.** Record which golden dataset version was used for each evaluation.

**Important:** LLM-generated questions and answers are candidates, not automatically trusted ground truth. Human validation is necessary.

### Comparing Two RAG Pipelines

Example:

| Metric | Pipeline A | Pipeline B |
|---|---:|---:|
| Retrieval Recall | 90% | 95% |
| Answer Correctness | 80% | 70% |

Pipeline B has higher Recall, but lower Answer Correctness.

**Conclusion:** Higher Recall alone does not prove that a pipeline is better. Evaluate retrieval and generation together, considering the application's priorities.

---

## 8. LLM-as-a-Judge

**Definition:** Use a separate LLM to evaluate the output generated by a RAG application.

This is useful when a RAG system handles thousands of questions and manual evaluation of every response is impractical.

### Typical evaluation input

Provide the evaluator with:

1. User question
2. Retrieved context
3. Generated answer

Ask it to:
- Check whether factual claims are supported by the retrieved context.
- Identify unsupported claims.
- Evaluate Faithfulness.
- Evaluate Answer Relevance.
- Return structured scores and explanations.

The judge is a separate LLM instance from the one that generated the RAG answer.

### Limitations

LLM judges are not perfect:
- They can make evaluation mistakes.
- Results can be influenced by prompt wording.
- Results can vary with the selected model.
- They may show bias.

**Best practice from the transcript:** Use LLM-as-a-Judge to support evaluation, not to replace human review. Review important evaluation cases with people.

### Frameworks Mentioned

- **RAGAS**
- **DeepEval**
- **TruLens**

The transcript mentions these frameworks as tools for automating parts of RAG evaluation.

---

## 9. Production Monitoring

RAG evaluation should continue after deployment.

### 9.1 Retrieval Metrics

- Recall
- Precision
- Hit Rate
- MRR
- MAP
- NDCG

### 9.2 Generation Metrics

- Faithfulness
- Answer Relevance
- Answer Correctness
- Completeness

### 9.3 Operational Metrics

- P95 latency
- Token usage
- Number of incoming requests
- Cost
- Timeouts
- Errors

### 9.4 User Outcomes

- Are users receiving useful answers?
- Do users return and ask more questions?
- Are citations correct?
- Does the chatbot work consistently?

### Practical prioritization

The speaker advises against chasing 100% on every metric. That is not realistic.

The transcript suggests focusing first on:
1. Recall
2. Precision
3. Faithfulness

Then decide which metrics matter most for the specific application and tune the system accordingly.

---

## 10. End-to-End RAG Evaluation Workflow

Use this as a practical evaluation cycle based on the concepts in the transcript.

```text
1. Prepare a trusted golden dataset
                |
                v
2. Run test questions through the RAG pipeline
                |
                v
3. Capture retrieved chunks and generated answers
                |
                v
4. Evaluate retrieval quality
   Hit@K, Recall@K, Precision@K, MRR, MAP, NDCG
                |
                v
5. Evaluate generation quality
   Faithfulness, Groundedness, Answer Relevance
                |
                v
6. Evaluate end-to-end quality
   Answer Correctness, Completeness
                |
                v
7. Inspect failures and identify the weak stage
                |
                v
8. Improve the pipeline and run the same tests again
```

Run the same golden dataset against different pipeline versions to compare them consistently. Keep track of the dataset version used.

---

## 11. Interview-Ready Explanations

### Q1. Why is RAG evaluation important?

A RAG chatbot may return an answer even when it retrieves irrelevant documents or generates unsupported information. Evaluation helps identify whether the issue is in retrieval, generation, or the final answer. We therefore evaluate the full pipeline rather than checking only the final response.

### Q2. What is the RAG Triad?

The RAG Triad evaluates three relationships: Question–Context through Context Relevance, Context–Answer through Faithfulness, and Answer–Question through Answer Relevance. Together, they help diagnose whether retrieval found useful evidence, whether the LLM stayed grounded, and whether the answer addressed the question.

### Q3. What is the difference between Recall and Precision?

Recall measures how many of all relevant chunks were retrieved. Precision measures how many of the retrieved chunks are relevant. Recall is about coverage; Precision is about the quality of the retrieved set.

### Q4. What is the difference between MRR and MAP?

MRR measures the rank of the first relevant result. MAP considers the positions of all relevant results by averaging precision at each relevant position. MRR focuses on the first useful result; MAP evaluates the ranking of multiple useful results.

### Q5. What is NDCG?

NDCG evaluates ranking quality when relevance has different levels, such as highly relevant, partially relevant, and irrelevant. It rewards systems that place the most useful results near the top and compares the actual ranking with an ideal ranking.

### Q6. What is the difference between Faithfulness and Answer Correctness?

Faithfulness checks whether the answer is supported by the retrieved context. Answer Correctness checks whether it matches a trusted expected answer. An answer can be faithful to an outdated document but still be incorrect according to the latest policy.

### Q7. What is a golden dataset?

A golden dataset is a validated collection of test questions, expected answers, and—where available—expected supporting evidence. It provides a consistent reference for evaluating and comparing RAG pipeline versions. Important examples should be reviewed by humans.

### Q8. What is LLM-as-a-Judge?

It is an approach in which a separate LLM evaluates a RAG response using the question, retrieved context, and generated answer. It can score faithfulness and answer relevance and identify unsupported claims. Because the judge can make mistakes or show bias, important cases still need human review.

### Q9. What do you monitor in production?

I monitor retrieval metrics such as Recall, Precision, Hit Rate, MRR, MAP, and NDCG; generation metrics such as Faithfulness, Answer Relevance, Answer Correctness, and Completeness; operational metrics such as P95 latency, token usage, cost, timeouts, and errors; and user outcomes such as usefulness and citation quality.

---

## 12. Quick Revision Sheet

### The three evaluation levels

1. **Retrieval:** Did we find the right evidence?
2. **Generation:** Did the LLM use the evidence correctly?
3. **End-to-end:** Is the final answer correct and complete?

### The RAG Triad

- Question ↔ Context = **Context Relevance**
- Context ↔ Answer = **Faithfulness**
- Answer ↔ Question = **Answer Relevance**

### Retrieval metrics memory trick

- **Hit@K:** At least one?
- **Recall@K:** How many relevant ones found?
- **Precision@K:** How many retrieved ones are relevant?
- **MRR:** First relevant result's rank.
- **MAP:** Ranking of all relevant results.
- **NDCG:** Most useful results at the top?

### Do not mix these up

| Concept | Meaning |
|---|---|
| Context Relevance | Retrieved context matches the question |
| Faithfulness | Answer is supported by retrieved context |
| Answer Relevance | Answer addresses the question |
| Answer Correctness | Answer matches trusted ground truth |
| Completeness | Answer covers the required information |
| Golden dataset | Human-validated evaluation reference |
| LLM-as-a-Judge | LLM-assisted evaluation |

### Final mental model

> **A reliable RAG system must retrieve the right evidence, generate an answer grounded in that evidence, and produce an answer that matches trusted expectations.**

Evaluate continuously using a golden dataset. Do not rely on a single metric or chase 100% across every metric.

---

## Source Scope

These notes reorganize the translated transcript into a study format. The source discusses the concepts and examples above but does not provide implementation code, detailed RAGAS/DeepEval/TruLens setup instructions, or full mathematical derivations for every ranking metric. Those details have therefore not been added here.
