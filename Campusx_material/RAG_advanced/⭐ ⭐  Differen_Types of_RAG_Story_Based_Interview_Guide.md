# GenAI & RAG Architectures — Story-Based Interview Guide

> **Goal:** Explain seven important RAG patterns in simple English, connect each one to a real production problem, and confidently answer interview questions.
>
> **Interview principle:** Start with the business problem, tell the story, explain the workflow, then discuss trade-offs. Do not describe every pattern as a replacement for basic RAG.

---

## 0. The foundation: what problem does RAG solve?

Imagine a company has thousands of internal documents: policies, product manuals, tickets, contracts, architecture documents, and support articles.

An employee asks:

> “What is our refund policy for a product purchased more than 30 days ago?”

A general-purpose LLM may not know the company's latest policy. It may also invent an answer. RAG (Retrieval-Augmented Generation) addresses this by retrieving relevant company information and giving it to the LLM as context.

### Basic RAG workflow

```mermaid
flowchart TD
    A["User question"] --> B["Embed the question"]
    B --> C["Search vector database"]
    C --> D["Top relevant chunks"]
    D --> E["Build prompt with evidence"]
    E --> F["LLM generates answer"]
    F --> G["Answer with source references"]
```

### The two stages

| Stage | What happens | Main concern |
|---|---|---|
| Ingestion / indexing | Load, parse, chunk, embed, and store documents | Is the knowledge prepared correctly? |
| Query / retrieval | Understand question, retrieve evidence, generate answer | Did we retrieve the right evidence and answer faithfully? |

**Important vocabulary**

- **Chunk:** A manageable piece of a document stored and retrieved independently.
- **Embedding:** A numerical representation of meaning.
- **Vector database:** Stores embeddings and supports similarity search.
- **Retriever:** Finds candidate chunks for a query.
- **Reranker:** Reorders candidates using a more precise relevance model.
- **Grounding:** Making the answer depend on retrieved evidence.
- **Hallucination:** A plausible-sounding claim that is unsupported or incorrect.
- **RRF (Reciprocal Rank Fusion):** Combines ranked search results from multiple lists using their rank positions.

---

# 1. RAG Fusion

## The story

An employee asks:

> “How can I reduce Snowflake warehouse costs?”

The knowledge base contains documents that use different wording:

- Snowflake warehouse cost optimization
- Reduce compute spend
- Warehouse auto-suspend and auto-resume
- Query performance and resource monitoring

A normal retriever searches using the original question. It may miss useful documents because the wording in the question does not match the wording in the documents.

Imagine asking the same question in four different ways and searching with all four. You get several ranked result lists. RAG Fusion combines those lists so documents that consistently rank well rise to the top.

## Problem

A single query may not express every relevant angle of the user's information need. Semantic search helps, but one query can still miss useful terminology or subtopics.

## Solution

Generate multiple query variations, retrieve documents for each query, and combine the ranked lists with **Reciprocal Rank Fusion (RRF)**.

## How it works — step-by-step

1. Receive the original user question.
2. Ask an LLM to generate several alternative search queries.
3. Run retrieval independently for each generated query.
4. Receive a ranked list of documents for every query.
5. Apply RRF to combine the rankings.
6. Remove duplicate chunks/documents where appropriate.
7. Pass the highest-ranked evidence to the LLM.
8. Generate a grounded answer, ideally with citations.

### Workflow diagram

```mermaid
flowchart TD
    A["Original question"] --> B["LLM generates query variations"]
    B --> Q1["Query 1"]
    B --> Q2["Query 2"]
    B --> Q3["Query 3"]
    Q1 --> R1["Retriever 1"]
    Q2 --> R2["Retriever 2"]
    Q3 --> R3["Retriever 3"]
    R1 --> F["Merge ranked lists"]
    R2 --> F
    R3 --> F
    F --> RR["RRF ranking"]
    RR --> D["Deduplicate / select top evidence"]
    D --> L["LLM generates grounded answer"]
```

## Core concept: RRF

RRF rewards documents that appear near the top of multiple ranked lists.

A common formula is:

\[
RRF(d) = \sum_{r \in R} \frac{1}{k + rank_r(d)}
\]

- \(d\): a document or chunk.
- \(R\): the set of ranked result lists.
- \(rank_r(d)\): the rank of document \(d\) in list \(r\).
- \(k\): a smoothing constant, commonly set to 60.

**Simple example:** If a document ranks highly for several query variations, it accumulates a strong RRF score. A document appearing only once at a low rank is less likely to dominate.

RRF uses rank positions, not the raw similarity scores. This is useful when result lists come from different retrieval systems whose scores are not directly comparable.

## Purpose and use cases

- Enterprise knowledge-base search.
- Technical support and troubleshooting.
- Questions with synonyms, abbreviations, or multiple interpretations.
- Searching documentation written by different teams.
- Combining lexical/BM25 and vector search rankings.

## It is useful when

- A single query retrieves incomplete evidence.
- Users phrase the same concept in many ways.
- Recall is important and additional retrieval cost is acceptable.
- You want to combine different retrieval methods or query perspectives.

## When not to use

- The question is already precise and basic retrieval performs well.
- Latency or LLM-call cost must be extremely low.
- Query expansion repeatedly produces irrelevant or redundant queries.
- The knowledge base is too small for multiple searches to add value.

## Easy memory trick

**RAG Fusion = Ask in many ways → Search many times → Fuse rankings → Answer.**

Remember: **Rewrite → Retrieve → Merge → RRF → Answer.**

## Interview-ready summary

“RAG Fusion improves retrieval coverage by generating multiple query variations from the original question. It retrieves documents for each variation and combines the ranked lists using Reciprocal Rank Fusion. This helps surface relevant documents that a single query might miss. The trade-off is additional retrieval work and query-generation latency.”

## Interview questions and answers

**Q1. What is RAG Fusion?**

RAG Fusion is a retrieval technique that expands one user question into multiple search queries, retrieves results for each, and combines their rankings—commonly using RRF—before generation.

**Q2. Is RAG Fusion the same as RRF?**

No. RAG Fusion is the broader workflow: query expansion, multiple retrievals, and result fusion. RRF is one ranking algorithm that can be used inside that workflow.

**Q3. Why use RRF instead of averaging similarity scores?**

Different retrievers may produce scores on different scales. RRF combines rank positions, so it does not require raw scores to be calibrated to the same scale.

**Q4. What is the main disadvantage?**

More generated queries mean more retrieval operations, which can increase latency and cost. Poor query variations can also introduce noise.

**Q5. Can RAG Fusion combine BM25 and vector search?**

Yes. It can fuse rankings from different query variations and/or different retrieval methods, such as BM25 and dense vector search.

---

# 2. HyDE — Hypothetical Document Embeddings

## The story

A user asks:

> “Why does a database connection pool become exhausted?”

The user writes a short question. The best document in the knowledge base may be a detailed incident report:

> “Connection exhaustion occurs when application threads acquire connections faster than they are released. Long-running transactions and missing timeout configuration can prevent connections from returning to the pool…”

The question and the answer document use different language and have different levels of detail. Directly embedding the short question may not land close enough to the detailed explanation.

HyDE asks an LLM to draft a **hypothetical answer/document**. The system embeds that generated text and searches for real documents similar to it.

## Problem

A short query may be semantically far from the detailed documents that contain the answer. Direct query-to-document similarity may therefore retrieve weak results.

## Solution

Generate a hypothetical document that represents what a useful answer might look like. Embed that hypothetical text and use its embedding to retrieve real source documents.

**Critical point:** The hypothetical document is a search aid, not trusted evidence. The final answer must be grounded in actual retrieved documents.

## How it works — step-by-step

1. Receive the user's question.
2. Send the question to an LLM with an instruction to draft a plausible answer or explanatory passage.
3. Embed the hypothetical passage.
4. Search the vector database using that embedding.
5. Retrieve actual documents from the knowledge base.
6. Optionally rerank the retrieved documents.
7. Give the real retrieved evidence—not the hypothetical text—to the answer-generation LLM.
8. Generate a grounded response.

### Workflow diagram

```mermaid
flowchart TD
    A["User question"] --> B["LLM creates hypothetical answer / document"]
    B --> C["Embed hypothetical text"]
    C --> D["Vector database search"]
    D --> E["Retrieve real source chunks"]
    E --> F["Optional reranking"]
    F --> G["LLM receives real evidence"]
    G --> H["Grounded answer"]
```

## Core concepts explained simply

- **Hypothetical document:** A generated passage that describes what a relevant answer might contain.
- **Query embedding:** A vector representing the original question.
- **HyDE embedding:** A vector representing the hypothetical answer/document.
- **Ground-truth evidence:** The real source documents retrieved from the knowledge base.

HyDE changes the text being embedded for retrieval. It does not replace the knowledge base and does not make the generated hypothetical passage factual.

## Purpose and use cases

- Short questions that need detailed technical explanations.
- Domain-specific search where documents use formal terminology.
- Research and knowledge discovery.
- Queries where user wording differs significantly from document wording.

## It is useful when

- Direct vector search has poor recall.
- Questions are short or underspecified but the likely answer format is clear.
- You have a strong LLM and can tolerate an extra generation step.
- You can validate results against real source documents.

## When not to use

- Exact identifiers, error codes, names, or numeric values must be searched precisely.
- The hypothetical passage may introduce assumptions that misdirect retrieval.
- Low latency or low token cost is essential.
- The domain is high-stakes and generated assumptions could bias retrieval.

## Easy memory trick

**HyDE = Imagine the answer first, then search for real evidence.**

Question → Hypothetical document → Embedding → Real documents → Grounded answer.

## Interview-ready summary

“HyDE improves dense retrieval by asking an LLM to generate a hypothetical answer or document from the user's question. We embed that generated passage and use it to search the vector database. The retrieved real documents are then used as evidence for the final answer. The hypothetical text is only a retrieval representation; it must not be treated as factual evidence.”

## Interview questions and answers

**Q1. What does HyDE stand for?**

Hypothetical Document Embeddings.

**Q2. Why does HyDE help retrieval?**

It can bridge the language gap between a short user question and longer, more descriptive documents by embedding a hypothetical passage closer in style and semantic content to the target documents.

**Q3. Does HyDE use the hypothetical answer as the final answer?**

No. It uses the hypothetical text to form a search embedding. The final response should be based on retrieved source documents.

**Q4. Is HyDE always better than normal vector search?**

No. It adds an LLM call and may introduce incorrect assumptions. It should be evaluated against baseline retrieval on representative queries.

**Q5. How is HyDE different from RAG Fusion?**

RAG Fusion generates multiple query variations and fuses multiple ranked lists. HyDE generates a hypothetical passage and embeds it to improve the retrieval query representation.

---

# 3. Corrective RAG (CRAG)

<img width="2530" height="932" alt="image" src="https://github.com/user-attachments/assets/5e576605-1f43-4ed7-9bd4-c730b260be9b" />
<img width="1495" height="775" alt="Screenshot 2026-12-06 222558" src="https://github.com/user-attachments/assets/cb4eea00-0b4f-4734-b660-f9e49ac85525" />
<img width="1535" height="720" alt="Screenshot 2026-12-06 222914" src="https://github.com/user-attachments/assets/2b490e27-31bd-434b-be08-1d827cb6e6b0" />

## The story

An employee asks:

> “What is the latest parental-leave policy for employees in Georgia?”

The retriever returns three documents:

- A current HR policy.
- An old policy from two years ago.
- A general benefits FAQ that does not answer the location-specific question.

A basic RAG system may pass all three documents to the LLM. The LLM might mix old and current information.

Corrective RAG introduces a retrieval-quality check. It asks: **Are these retrieved documents good enough to answer the question?** If not, the system takes corrective action.

## Problem

Retrieval is not always reliable. It may return irrelevant, outdated, incomplete, or weakly related documents. A generator can still produce a confident answer from poor context.

## Solution

Evaluate retrieved evidence before generation. Depending on the quality, keep useful evidence, refine retrieval, search an external source if permitted, or abstain when evidence is insufficient.

## How it works — step-by-step

1. Receive the user's question.
2. Retrieve candidate documents from the knowledge base.
3. Evaluate each document's relevance to the question.
4. Classify evidence quality—for example, relevant, ambiguous, or irrelevant.
5. If evidence is useful, proceed with the supported content.
6. If evidence is weak, reformulate the query or retrieve again.
7. If configured and authorized, use a trusted external search source.
8. Generate an answer using validated evidence.
9. If sufficient evidence is still unavailable, say so rather than inventing an answer.

### Workflow diagram

```mermaid
flowchart TD
    A["User question"] --> B["Retrieve candidate documents"]
    B --> C["Evaluate retrieval quality"]
    C --> D{"Evidence sufficient?"}
    D -->|"Yes"| E["Use relevant evidence"]
    D -->|"Partly / unclear"| F["Refine query and retrieve again"]
    D -->|"No"| G["Authorized external search or alternate source"]
    F --> C
    G --> H["Evaluate new evidence"]
    H --> I{"Enough reliable evidence?"}
    I -->|"Yes"| E
    I -->|"No"| J["Abstain / ask for clarification"]
    E --> K["Generate grounded answer"]
```

## Core concepts explained simply

- **Retrieval evaluator:** Checks whether retrieved content is relevant to the question.
- **Corrective action:** A decision to keep, refine, or replace weak evidence.
- **Fallback retrieval:** Another search path used when the first retrieval is poor.
- **Abstention:** The system says it cannot answer reliably with available evidence.

A practical implementation may use an LLM-based grader, a cross-encoder, rules, metadata filters, or a combination. The exact evaluator and fallback strategy are design choices.

## Purpose and use cases

- Enterprise policy and compliance assistants.
- Customer support with changing product information.
- Technical troubleshooting.
- Knowledge bases containing old and duplicate documents.
- Systems where unsupported answers create business risk.

## It is useful when

- Retrieval quality varies significantly.
- Incorrect answers are costly.
- Documents may be stale or contradictory.
- A trusted fallback source is available.
- You need an explicit low-confidence or no-answer path.

## When not to use

- A small, clean knowledge base already has consistently high retrieval quality.
- The additional evaluation and retry latency is unacceptable.
- No trustworthy fallback source exists.
- The evaluator has not been validated and may reject good evidence or accept bad evidence.

## Easy memory trick

**CRAG = Check retrieval → Correct retrieval → Create a grounded answer.**

Think of a teacher checking the quality of the research material before allowing a student to write the final answer.

## Interview-ready summary

“Corrective RAG adds a retrieval evaluation and correction stage. After retrieving documents, the system checks their relevance. If evidence is good, it proceeds to generation. If it is weak or incomplete, it can refine the query, retrieve again, or use an authorized external source. If reliable evidence remains unavailable, it should abstain. This reduces the risk of generating answers from poor retrieval.”

## Interview questions and answers

**Q1. What is Corrective RAG?**

CRAG is a RAG approach that evaluates retrieved documents and takes corrective action when retrieval quality is insufficient.

**Q2. What happens when retrieved documents are irrelevant?**

The system can reformulate the query, retry retrieval, use another authorized source, or abstain if it cannot obtain reliable evidence.

**Q3. Does CRAG always search the web?**

No. External search is an optional fallback. It must be explicitly configured, trusted, and appropriate for the application.

**Q4. How can retrieval quality be evaluated?**

Using an LLM relevance grader, cross-encoder, similarity thresholds, metadata/business rules, or a hybrid of these. The evaluator should be tested on labeled examples.

**Q5. How is CRAG different from basic RAG?**

Basic RAG usually passes retrieved context directly to generation. CRAG inserts a quality assessment and correction path before the final answer.

---

# 4. Self-RAG

## The story

A user asks:

> “Who won the 1998 FIFA World Cup?”

This is a stable fact that a capable LLM may already know. Retrieval may not be necessary.

Now the user asks:

> “What is our company's current travel reimbursement limit?”

This requires current company-specific evidence. Retrieval is necessary.

A fixed RAG pipeline retrieves for every question. Self-RAG introduces a more selective approach: the model learns to decide when retrieval is needed and to assess whether retrieved evidence supports its response.

## Problem

Always retrieving can add latency, cost, and irrelevant context. But answering without retrieval can be unsafe when the question needs current or private knowledge. Even after retrieval, the model may use irrelevant evidence or make unsupported claims.

## Solution

Self-RAG uses reflection signals to guide retrieval and generation. In the original research approach, special reflection tokens help the model decide whether to retrieve, assess retrieved passages, and critique generated content.

## How it works — conceptual step-by-step

1. Receive the user question.
2. Decide whether external or knowledge-base retrieval is needed.
3. If retrieval is needed, retrieve relevant passages.
4. Evaluate whether passages are relevant.
5. Generate a response conditioned on useful evidence.
6. Assess whether the generated claims are supported by the evidence.
7. Revise, retrieve more, or avoid unsupported claims when needed.

### Workflow diagram

```mermaid
flowchart TD
    A["User question"] --> B["Decide: retrieval needed?"]
    B -->|"No"| C["Generate from model knowledge"]
    B -->|"Yes"| D["Retrieve passages"]
    D --> E["Assess passage relevance"]
    E --> F["Generate using useful evidence"]
    F --> G["Critique: is answer supported?"]
    G --> H{"Adequate and supported?"}
    H -->|"Yes"| I["Return answer"]
    H -->|"No"| J["Retrieve more / revise / abstain"]
    J --> E
```

## Core concepts explained simply

The original Self-RAG work uses reflection tokens/signals for decisions such as:

- **Retrieve:** Should the model retrieve external evidence?
- **ISREL:** Is the retrieved passage relevant?
- **ISSUP:** Is the generated claim supported by the passage?
- **ISUSE:** Is the response useful to the user?

These names are useful for understanding the research. In a production application, similar checks may be implemented with classifiers, LLM graders, workflow logic, or other evaluation components; not every system literally uses the original special tokens.

## Purpose and use cases

- Assistants handling both general and company-specific questions.
- Applications where unnecessary retrieval is expensive.
- Knowledge assistants that need evidence-aware generation.
- Systems that need to assess relevance, support, and usefulness.

## It is useful when

- Some questions can be answered without retrieval while others require current/private information.
- You need more control over evidence use.
- You can evaluate the quality of retrieval decisions and answer critiques.
- The application can tolerate additional reasoning steps.

## When not to use

- A simple fixed retrieval pipeline is sufficient.
- Strictly predictable low latency is required.
- You cannot validate the model's self-assessment.
- The model's confidence or critique is being treated as proof of factual correctness.

## Easy memory trick

**Self-RAG = The model checks itself.**

Remember: **Retrieve? Relevant? Supported? Useful?**

## Interview-ready summary

“Self-RAG makes retrieval and generation more adaptive. The model decides whether retrieval is needed, evaluates the relevance of retrieved passages, and critiques whether its generated claims are supported and useful. The original research uses reflection tokens to represent these decisions. It aims to reduce unnecessary retrieval and improve grounded responses, but self-evaluation must itself be validated.”

## Interview questions and answers

**Q1. What is Self-RAG?**

Self-RAG is an approach that enables a model to decide when to retrieve evidence and to reflect on retrieved relevance and the quality/support of its generated response.

**Q2. Does Self-RAG retrieve for every question?**

No. A key idea is selective retrieval: retrieve when external evidence is needed.

**Q3. What are the reflection signals in Self-RAG?**

The original paper describes signals for retrieval decisions, passage relevance, support for generated claims, and response usefulness. Common labels include Retrieve, ISREL, ISSUP, and ISUSE.

**Q4. How is Self-RAG different from CRAG?**

CRAG focuses on evaluating and correcting retrieval quality. Self-RAG additionally emphasizes deciding whether retrieval is needed and reflecting on the generated response's support and usefulness.

**Q5. Can an LLM reliably judge its own answer?**

Not automatically. Self-critique can make errors too. Use evaluations, source checks, deterministic rules where possible, and human review for high-impact cases.

---

# 5. Agentic RAG

## The story

A business analyst asks:

> “Why did customer churn increase last quarter, and which customer segments were most affected?”

This is not a simple document lookup. The system may need to:

- Search business definitions and churn policies.
- Query a warehouse for quarterly churn metrics.
- Retrieve customer research or support-ticket themes.
- Compare segments.
- Check whether the results are consistent.
- Summarize findings with evidence.

A fixed RAG chain follows the same predefined steps every time. Agentic RAG gives an AI agent the ability to plan the work, choose tools, inspect results, and decide what to do next.

## Problem

Complex questions require multiple steps, multiple data sources, and conditional decisions. A fixed retrieve-then-generate chain may not know which tool to call or whether more investigation is necessary.

## Solution

Use an agent that reasons over the task, selects from permitted tools, executes steps, observes results, and iterates until it has enough evidence to respond.

## How it works — step-by-step

1. Receive a complex user request.
2. Interpret the goal and create a plan.
3. Select an appropriate tool: vector search, SQL, API, graph query, or web search.
4. Execute the tool call.
5. Inspect the result.
6. Decide whether the result answers the current subtask.
7. If needed, call another tool or refine the search.
8. Combine verified findings.
9. Generate a final answer with evidence and limitations.

### Workflow diagram

```mermaid
flowchart TD
    A["User task"] --> B["Agent understands and plans"]
    B --> C["Choose tool"]
    C --> D["Execute: vector search / SQL / API / graph"]
    D --> E["Observe tool result"]
    E --> F{"Enough evidence?"}
    F -->|"No"| G["Refine plan or call another tool"]
    G --> C
    F -->|"Yes"| H["Synthesize findings"]
    H --> I["Final answer with evidence"]
```

## Core concepts explained simply

- **Agent:** An LLM-driven controller that chooses actions toward a goal.
- **Tool:** A capability the agent can call, such as search, SQL, an API, or a calculator.
- **Planning:** Breaking a complex request into smaller tasks.
- **Observation:** The result returned by a tool.
- **Iteration:** Repeating actions based on observations.
- **Orchestration:** Managing tool calls, state, branching, retries, and stopping conditions.
- **Guardrails:** Rules limiting what the agent can access or do.

### Agentic RAG versus traditional RAG

| Traditional RAG | Agentic RAG |
|---|---|
| Usually follows a fixed pipeline | Can choose and sequence actions |
| Commonly retrieves from a defined retriever | Can choose among multiple tools and sources |
| Often one retrieval pass | Can retrieve, inspect, and retry |
| Simpler to test and operate | More flexible, but harder to test |
| More predictable latency | Latency and cost can vary |

## Purpose and use cases

- Enterprise research assistants.
- Multi-source question answering.
- Data analysis using SQL plus document retrieval.
- IT operations and incident investigation.
- Customer support requiring policy lookup and API actions.
- Workflows that need conditional steps.

## It is useful when

- A task needs multiple tools or data sources.
- The next action depends on previous results.
- The user asks for investigation, comparison, or multi-step analysis.
- You can constrain tools, permissions, budgets, and stopping conditions.

## When not to use

- A simple FAQ or single-document question is enough.
- The workflow is deterministic and a normal chain is easier to maintain.
- Tool access cannot be safely restricted.
- Unbounded loops, unpredictable cost, or variable latency are unacceptable.
- The system cannot reliably validate tool outputs.

## Production guardrails

- Give each tool the minimum required permissions.
- Validate and parameterize SQL; use read-only access where possible.
- Require approval for consequential write actions.
- Set maximum steps, timeouts, token budgets, and retry limits.
- Log plans, tool calls, results, and final evidence.
- Treat retrieved documents and tool outputs as untrusted data, not instructions.
- Protect against prompt injection in retrieved content.

## Easy memory trick

**Agentic RAG = Plan → Act → Observe → Decide → Repeat → Answer.**

Think of a research analyst who can use a library, database, and calculator instead of asking one search box to do everything.

## Interview-ready summary

“Agentic RAG uses an LLM-driven agent to plan and execute a multi-step retrieval workflow. It can select tools such as vector search, SQL, APIs, or graph queries, inspect the results, and iterate when more evidence is needed. It is useful for complex investigations, but it requires strict permissions, budgets, observability, and stopping conditions.”

## Interview questions and answers

**Q1. What is Agentic RAG?**

Agentic RAG combines retrieval-augmented generation with an agent that can plan, select tools, execute actions, inspect results, and iterate.

**Q2. How is Agentic RAG different from normal RAG?**

Normal RAG usually follows a predefined retrieve-and-generate path. Agentic RAG can make decisions about which source or tool to use and what action to take next.

**Q3. Is LangGraph required for Agentic RAG?**

No. LangGraph is one framework for implementing stateful, branching, multi-step agent workflows. Similar systems can be built with other orchestration frameworks or custom code.

**Q4. What are the risks of Agentic RAG?**

Excessive tool calls, high latency/cost, looping, unsafe tool use, prompt injection, incorrect intermediate reasoning, and difficult debugging.

**Q5. How do you make Agentic RAG production-ready?**

Use least-privilege tool access, input/output validation, approval for sensitive actions, step and cost limits, observability, retries, evaluations, and clear failure paths.

---

# 6. GraphRAG

## The story

A user asks:

> “Which applications could be affected if the Customer Profile service goes down?”

A vector database may retrieve documents mentioning “Customer Profile” and “application dependencies.” But the answer requires understanding relationships:

- Customer Profile is called by the Order Service.
- Order Service is used by the Checkout application.
- Checkout depends on the Identity service.
- Several downstream applications depend on Checkout.

This is a relationship question, not just a text similarity question. GraphRAG represents entities and their relationships so the system can follow connections.

## Problem

Vector retrieval is good at finding semantically similar text, but it may not reliably answer questions that require traversing multiple relationships across documents.

## Solution

Extract entities and relationships from source content, store them in a knowledge graph, and retrieve relevant nodes and paths at question time. The graph evidence can then be passed to an LLM.

## How it works — ingestion

1. Load source documents.
2. Extract entities such as people, systems, products, teams, and concepts.
3. Extract relationships between entities.
4. Normalize entity names and resolve duplicates where possible.
5. Create graph nodes and edges.
6. Store source references and provenance.
7. Optionally create community summaries for broader, graph-level questions.

## How it works — query time

1. Receive the user's question.
2. Identify important entities and the relationship being asked about.
3. Find matching graph nodes.
4. Traverse relevant edges or run a graph query.
5. Retrieve connected nodes, paths, and supporting source passages.
6. Provide this evidence to the LLM.
7. Generate an answer that explains the relationships and cites supporting sources.

### Example knowledge graph

```mermaid
flowchart LR
    CP["Customer Profile"] -->|"called by"| OS["Order Service"]
    OS -->|"used by"| CO["Checkout App"]
    ID["Identity Service"] -->|"dependency of"| CO
    CO -->|"supports"| WEB["Customer Web Portal"]
    CO -->|"supports"| MOB["Mobile App"]
```

### GraphRAG workflow

```mermaid
flowchart TD
    A["Documents"] --> B["Entity and relationship extraction"]
    B --> C["Entity resolution"]
    C --> D["Knowledge graph"]
    D --> E["User question"]
    E --> F["Entity linking / graph query"]
    F --> G["Relevant nodes, edges, paths"]
    G --> H["Supporting source passages"]
    H --> I["LLM synthesizes answer"]
```

## Core concepts explained simply

- **Node:** An entity, such as a customer, application, product, or team.
- **Edge:** A relationship between two nodes.
- **Property:** Extra information attached to a node or edge.
- **Knowledge graph:** A network of entities and relationships.
- **Traversal:** Following edges to discover connected entities.
- **Entity resolution:** Recognizing that different names or references refer to the same entity.
- **Provenance:** Tracking which source supports a graph fact.

### Vector RAG versus GraphRAG

| Vector RAG | GraphRAG |
|---|---|
| Finds semantically similar chunks | Finds entities and connected relationships |
| Strong for passage-level similarity | Strong for relationship and multi-hop questions |
| Stores embeddings and metadata | Stores nodes, edges, and properties; may also store embeddings |
| Often returns chunks | Can return paths, subgraphs, and source passages |
| May miss indirect connections | Can explicitly traverse indirect connections |

**Important:** GraphRAG does not have to replace vector search. A hybrid system can use vector search to find relevant passages and graph traversal to understand relationships.

## Purpose and use cases

- IT service and application dependency analysis.
- Fraud and risk investigation.
- Customer/product relationship analysis.
- Biomedical and scientific knowledge discovery.
- Enterprise knowledge with many connected entities.
- Multi-hop questions such as “Who owns the system that depends on this service?”

## It is useful when

- Questions require following relationships across multiple facts.
- Entity connections are central to the answer.
- You need explainable paths between entities.
- The graph can be built and maintained with acceptable quality.

## When not to use

- The question is simple semantic lookup.
- Documents contain few meaningful relationships.
- Entity extraction and resolution are too noisy.
- Graph construction and maintenance cost more than the value it adds.
- The graph is stale or lacks source provenance.

## Easy memory trick

**GraphRAG = Find entities → Follow relationships → Retrieve evidence → Explain connections.**

Think: Vector RAG finds similar paragraphs; GraphRAG follows the connections between things.

## Interview-ready summary

“GraphRAG uses a knowledge graph to represent entities and their relationships. During ingestion, entities and edges are extracted and stored. At query time, the system identifies relevant entities, traverses relationships, and retrieves supporting evidence. It is especially useful for multi-hop and relationship-heavy questions. It can also be combined with vector retrieval.”

## Interview questions and answers

**Q1. What is GraphRAG?**

GraphRAG combines retrieval and generation with graph-structured knowledge. It retrieves entities, relationships, and supporting evidence to answer questions that may require multi-hop reasoning.

**Q2. Why is a graph useful when we already have a vector database?**

A vector database retrieves semantically similar chunks. A graph explicitly represents connections, making it easier to query relationships and traverse multiple hops.

**Q3. What are nodes and edges?**

Nodes represent entities. Edges represent relationships between those entities. For example, an application node may have a “depends on” edge to a service node.

**Q4. Does GraphRAG eliminate vector databases?**

No. Hybrid GraphRAG can combine vector similarity search, graph traversal, and source-document retrieval.

**Q5. What is a major challenge in GraphRAG?**

Accurate entity extraction, entity resolution, relationship quality, graph updates, and source provenance. Incorrect edges can produce incorrect conclusions.

---

# 7. Multimodal RAG

## The story

An engineer uploads a 100-page equipment manual and asks:

> “Which component is shown in the warning diagram, and what does the table say about its operating temperature?”

The answer is not contained in ordinary text alone. The PDF includes:

- Text paragraphs.
- A diagram.
- A table.
- A scanned page.
- A chart.

A text-only RAG pipeline may extract paragraphs but lose the visual information or table structure. Multimodal RAG is designed to retrieve and reason over different content types.

## Problem

Real enterprise knowledge is not text-only. Important information may be embedded in images, charts, screenshots, scanned PDFs, audio, or video. Text extraction alone can lose layout, visual meaning, and relationships between elements.

## Solution

Ingest multiple modalities, preserve links between extracted content and its source, create suitable representations for retrieval, and use a model capable of understanding the retrieved modalities.

## How it works — step-by-step

### Ingestion pipeline

1. Load PDFs, images, documents, audio, or video.
2. Parse text and document structure.
3. Extract tables, images, charts, and page information.
4. Apply OCR when pages contain scanned text.
5. Create text descriptions, captions, or structured representations for visual content when appropriate.
6. Create embeddings using suitable text or multimodal embedding models.
7. Store embeddings and metadata in the retrieval system.
8. Store original files and large media assets in object storage when appropriate.
9. Preserve source IDs, page numbers, image IDs, timestamps, and links between chunks and assets.

### Query pipeline

1. Receive a text question, image, audio, or other supported input.
2. Identify the relevant modality or modalities.
3. Embed or otherwise process the query.
4. Retrieve relevant text chunks, images, tables, or media references.
5. Load the original media assets when needed.
6. Send the relevant evidence to a multimodal LLM.
7. Generate an answer with page, image, timestamp, or source references.

### Architecture diagram

```mermaid
flowchart TD
    A["PDF / Image / Audio / Video"] --> B["Document and media parsing"]
    B --> C["Text, tables, images, OCR, timestamps"]
    C --> D["Chunking and metadata"]
    D --> E["Text / multimodal embeddings"]
    E --> F["Vector or multimodal retrieval index"]
    C --> S["Object storage for original media"]
    U["User question or media"] --> Q["Query processing"]
    Q --> R["Retrieve relevant chunks and media references"]
    F --> R
    R --> L["Load source assets when needed"]
    S --> L
    L --> M["Multimodal LLM"]
    M --> O["Grounded answer with source references"]
```

## Core concepts explained simply

### 1. OCR

Optical Character Recognition converts text inside scanned pages or images into machine-readable text.

**Example:** A scanned invoice image contains a vendor name and total amount. OCR extracts those characters so they can be indexed and searched.

OCR does not, by itself, understand the complete visual meaning of an image.

### 2. Image captioning / visual descriptions

A vision model can describe an image in text.

**Example:** “A line diagram showing a pressure valve connected to a pipe.”

The description can be embedded as text, but it may omit details. Keep the original image available when the final question needs visual inspection.

### 3. Text embeddings

Represent text chunks as vectors for semantic search.

### 4. Image embeddings

Represent images as vectors so visually or semantically related images can be retrieved, depending on the embedding model and training.

### 5. Joint multimodal embeddings

Some models map different modalities, such as text and images, into a shared embedding space. This can support text-to-image or image-to-text retrieval when the model supports those tasks.

### 6. Late interaction / separate indexes

A system may maintain separate indexes for text, images, tables, or other modalities and combine their results at query time. This can provide more control than forcing every asset into one representation.

### 7. Metadata and provenance

Store useful fields such as:

- `document_id`
- `page_number`
- `chunk_id`
- `image_id`
- `table_id`
- `timestamp`
- `source_uri`
- `modality`
- `parent_document_id`

Metadata connects retrieved evidence back to the original source.

## Two common multimodal design patterns

### Pattern A — Convert media into text, then use text RAG

```mermaid
flowchart LR
    A["Image / chart / scanned page"] --> B["OCR / vision description"]
    B --> C["Text representation"]
    C --> D["Text embedding"]
    D --> E["Vector database"]
    E --> F["Retrieve text"]
    F --> G["LLM answer"]
```

**Advantages:** Simple to index and search; works with text-oriented retrieval infrastructure.

**Limitations:** Visual details may be lost during conversion. The text description may omit colors, spatial layout, or subtle relationships.

### Pattern B — Retrieve original visual assets using multimodal representations

```mermaid
flowchart LR
    A["Image"] --> B["Image embedding"]
    B --> C["Vector database"]
    Q["Text or image query"] --> D["Compatible query embedding"]
    D --> C
    C --> E["Retrieve image reference"]
    E --> F["Load original image"]
    F --> G["Vision-capable LLM"]
    G --> H["Answer"]
```

**Advantages:** Can preserve visual evidence for the answer-generation model.

**Limitations:** Requires compatible embedding and query capabilities, media storage, and a model that can inspect the retrieved assets.

## CLIP and newer multimodal embedding models

**CLIP** is a model family trained to associate images and text in a shared representation space. It supports image-text similarity and can be useful for text-to-image retrieval.

A newer multimodal embedding model may support more modalities or tasks, but capabilities vary by model and version. Do not assume every embedding model supports every modality or that all models share compatible vector spaces.

**Critical production rule:** Do not compare embeddings from unrelated models in the same vector space unless the models are explicitly designed and configured to be compatible. Use the same compatible embedding model and preprocessing for indexing and query embedding.

## Example: Docling + LangChain + Vector DB + S3

A production-style document ingestion design can use:

- **Docling:** Parse complex PDFs and preserve document structure, tables, and image references.
- **LangChain:** Orchestrate loaders, chunking, embedding, and retrieval components.
- **Embedding model:** Create vectors for supported text or multimodal representations.
- **Vector database:** Store embeddings and searchable metadata.
- **S3 / object storage:** Store original PDFs and extracted image assets.
- **Multimodal LLM:** Inspect retrieved visual assets and synthesize answers.

```mermaid
flowchart TD
    A["PDF in S3"] --> B["Docling parser"]
    B --> C["Structured text / tables / image references"]
    C --> D["LangChain chunking and orchestration"]
    D --> E["Embedding model"]
    E --> F["Vector database + metadata"]
    C --> G["Extracted images / original files"]
    G --> H["S3 object storage"]
    U["User question"] --> I["Retriever"]
    F --> I
    I --> J["Chunks + S3 asset references"]
    H --> K["Load relevant visual assets"]
    J --> L["Multimodal LLM"]
    K --> L
    L --> M["Answer with source and page references"]
```

## Purpose and use cases

- PDF manuals with diagrams and tables.
- Insurance claims and invoice processing.
- Medical or scientific research documents (with appropriate domain safeguards).
- Manufacturing inspection and maintenance.
- Financial reports containing charts.
- Screenshots, scanned forms, and technical drawings.
- Video knowledge assistants using sampled frames and timestamps.

## It is useful when

- Important evidence exists outside plain text.
- Users ask questions about diagrams, charts, screenshots, or tables.
- Visual layout or spatial relationships matter.
- You need to connect answers to original media assets.

## When not to use

- The knowledge base is entirely text and text RAG meets requirements.
- Visual information adds no value.
- Storage, processing, and model costs are not justified.
- The embedding model does not support the required modality or retrieval direction.
- OCR or visual extraction quality is too poor for the task.

## Easy memory trick

**Multimodal RAG = Ingest every useful format → Represent → Retrieve → Load original evidence → Understand → Answer.**

Remember: **Text + Images + Tables + Charts + Audio/Video → Retrieval → Multimodal LLM.**

## Interview-ready summary

“Multimodal RAG extends RAG beyond plain text. During ingestion, we parse documents, extract text, tables, images, and scanned content, apply OCR or vision processing where needed, create compatible embeddings, and store metadata and source references. At query time, we retrieve relevant chunks and media assets, load the original evidence, and pass it to a multimodal LLM. The key challenge is preserving modality-specific information and source traceability.”

## Interview questions and answers

**Q1. What is Multimodal RAG?**

It is a RAG architecture that can retrieve and use multiple content types, such as text, images, tables, charts, audio, or video, rather than relying only on text chunks.

**Q2. What is the role of OCR?**

OCR extracts machine-readable text from scanned pages or images. It helps index text that is not already digitally available, but it does not fully understand visual content.

**Q3. What is the difference between CLIP and a text-only embedding model?**

CLIP aligns image and text representations in a shared space for image-text similarity tasks. A text-only embedding model is designed for text representations and should not be assumed to support image retrieval.

**Q4. Should we store images inside the vector database?**

Usually, store image embeddings and metadata in the vector index and keep original images in object storage such as S3. Store a stable asset reference so the application can load the original image when required. Some databases support other storage patterns, but separating large media assets is common.

**Q5. Why preserve page numbers and image IDs?**

They provide traceability. The application can show where evidence came from and retrieve the exact original page or image for verification.

**Q6. Can we use one embedding model for text and images?**

Only if that model explicitly supports the required modalities and retrieval tasks. A shared multimodal embedding space can support cross-modal retrieval, but model compatibility and preprocessing must be respected.

---

# 8. Compare all seven approaches

| Approach | Main problem it addresses | Key mechanism | Main trade-off |
|---|---|---|---|
| RAG Fusion | One query misses relevant evidence | Query variations + RRF | More retrieval calls |
| HyDE | Query wording differs from document wording | Hypothetical passage embedding | Extra LLM call; generated assumptions |
| Corrective RAG | Retrieved evidence is poor | Evaluate and correct retrieval | More checks and retries |
| Self-RAG | Retrieval is not always needed; evidence must be assessed | Selective retrieval and reflection | Self-evaluation may be unreliable |
| Agentic RAG | Complex tasks need multiple tools and decisions | Plan, tool-use, observe, iterate | Cost, latency, safety, complexity |
| GraphRAG | Answers require entity relationships and multiple hops | Knowledge graph traversal | Graph construction and maintenance |
| Multimodal RAG | Evidence is not only text | Modality-aware parsing, embeddings, retrieval, and vision/audio models | Storage, processing, and model complexity |

## Quick selection guide

| If the user asks… | Consider… |
|---|---|
| “Search this question in different ways so we don't miss documents.” | RAG Fusion |
| “The question is short, but relevant documents are detailed.” | HyDE |
| “Check whether retrieved documents are actually relevant.” | Corrective RAG |
| “Do we need retrieval for this question, and is the answer supported?” | Self-RAG |
| “Investigate this across documents, SQL, APIs, and other tools.” | Agentic RAG |
| “Which systems, people, or products are connected to this entity?” | GraphRAG |
| “What does this diagram, chart, image, or scanned page show?” | Multimodal RAG |

---

# 9. How these patterns can work together

These approaches are not mutually exclusive. A production architecture can combine them where each solves a specific problem.

### Example enterprise architecture

An employee asks:

> “Which applications are at risk because of the database migration, and what do the architecture diagrams say about their dependencies?”

Possible design:

1. **Agentic RAG** plans the investigation and chooses sources.
2. **RAG Fusion** expands the search across different terminology.
3. **HyDE** can improve retrieval for short or abstract questions.
4. **GraphRAG** traverses application and database dependencies.
5. **Multimodal RAG** retrieves architecture diagrams and their visual details.
6. **Corrective RAG** checks whether retrieved evidence is relevant and sufficient.
7. **Self-RAG-style checks** assess whether retrieval is needed and whether claims are supported.

```mermaid
flowchart TD
    U["Complex enterprise question"] --> A["Agent plans investigation"]
    A --> RF["RAG Fusion / HyDE retrieval"]
    RF --> G["Graph relationship lookup"]
    G --> M["Multimodal asset retrieval"]
    M --> C["Corrective evidence check"]
    C --> D{"Evidence sufficient?"}
    D -->|"No"| A
    D -->|"Yes"| S["Support / usefulness checks"]
    S --> O["Grounded answer with citations"]
```

**Interview caution:** Do not add all seven patterns to every application. Start with a measured baseline. Add a pattern only when an observed failure or business requirement justifies its extra complexity.

---

# 10. Common interview comparison questions

## Q1. RAG Fusion vs HyDE — what is the difference?

RAG Fusion changes the search strategy by generating multiple query variations and combining their result rankings. HyDE changes the representation used for retrieval by embedding a hypothetical answer/document. Both aim to improve retrieval, but they do it differently.

## Q2. Corrective RAG vs Self-RAG?

Corrective RAG focuses on evaluating retrieved evidence and correcting poor retrieval. Self-RAG includes selective retrieval decisions and reflection on relevance, support, and usefulness of the generated response.

## Q3. Agentic RAG vs Self-RAG?

Self-RAG focuses on retrieval decisions and self-reflection about evidence and responses. Agentic RAG focuses on planning and executing multi-step tasks using tools. An agentic workflow can include Self-RAG-style evaluation.

## Q4. GraphRAG vs Vector RAG?

Vector RAG finds semantically similar passages. GraphRAG uses entities and relationships to answer connection and multi-hop questions. They can be combined.

## Q5. Multimodal RAG vs GraphRAG?

Multimodal RAG handles different data types such as images, tables, and audio. GraphRAG handles relationships among entities. A system can be both multimodal and graph-based.

## Q6. Which RAG approach is best?

There is no universally best approach. Choose based on the failure mode:
- Missing relevant passages → improve retrieval with Fusion or HyDE.
- Poor retrieved evidence → Corrective RAG.
- Unnecessary retrieval or weak evidence reflection → Self-RAG concepts.
- Multi-step tool-driven investigation → Agentic RAG.
- Relationship-heavy questions → GraphRAG.
- Visual or non-text evidence → Multimodal RAG.

## Q7. How would you evaluate these systems?

Evaluate the retrieval and generation stages separately, then evaluate the complete user task.

**Retrieval measures**
- Recall@K: Are relevant documents present in the top K?
- Precision@K: How many of the top K results are relevant?
- MRR: How highly ranked is the first relevant result?
- nDCG@K: Does the ranking place highly relevant results near the top?

**Generation measures**
- Faithfulness / groundedness: Are claims supported by the evidence?
- Answer relevance: Does the answer address the question?
- Correctness: Is the answer factually correct?
- Citation accuracy: Do citations support the claims they are attached to?

**System measures**
- Latency, token usage, retrieval calls, tool-call count, cost, failure rate, and user/task success.

Use a representative test set with expected answers and relevant source documents. Do not rely only on an LLM judge; combine automated metrics with human review for important use cases.

---

# 11. A strong 90-second interview answer

“If I am designing an enterprise RAG application, I first establish a reliable baseline: document ingestion, chunking, embeddings, vector or hybrid retrieval, reranking where needed, and grounded generation with citations.

Then I select advanced patterns based on the problem. If a single search query misses relevant documents, I consider RAG Fusion. If the user's short wording is far from the language in the documents, I evaluate HyDE. If retrieved evidence is poor, I add Corrective RAG. If some questions do not need retrieval and I want evidence-aware generation, I consider Self-RAG-style reflection.

For complex investigations across SQL, APIs, and documents, I use Agentic RAG with controlled tools and clear limits. If the question depends on relationships between entities, I consider GraphRAG. If important information is in diagrams, images, tables, or scanned PDFs, I use Multimodal RAG.

I would not select a complex architecture just because it is popular. I would measure retrieval quality, answer faithfulness, latency, cost, and task success, then add only the components that improve the actual use case.”

---

# 12. Final revision sheet

## One-line definitions

- **RAG Fusion:** Multiple query variations; retrieve multiple lists; combine with RRF.
- **HyDE:** Generate a hypothetical passage; embed it; retrieve real evidence.
- **Corrective RAG:** Grade retrieval; correct weak evidence; abstain if necessary.
- **Self-RAG:** Decide whether to retrieve; assess relevance, support, and usefulness.
- **Agentic RAG:** Plan, use tools, observe results, and iterate.
- **GraphRAG:** Find entities and traverse relationships to answer multi-hop questions.
- **Multimodal RAG:** Retrieve and reason over text plus visual or other media.

## Seven memory hooks

| Pattern | Memory hook |
|---|---|
| RAG Fusion | Many queries, fused rankings |
| HyDE | Imagine the document, then search |
| Corrective RAG | Check and correct retrieval |
| Self-RAG | The model checks itself |
| Agentic RAG | Plan, act, observe, repeat |
| GraphRAG | Follow the relationships |
| Multimodal RAG | Retrieve beyond text |

## Explain the difference in one sentence

- **Fusion** improves the breadth of search.
- **HyDE** improves the search representation.
- **Corrective** improves the quality of retrieved evidence.
- **Self-RAG** makes retrieval and evidence reflection selective.
- **Agentic** makes the overall workflow adaptive and tool-driven.
- **Graph** makes relationships searchable.
- **Multimodal** makes non-text evidence searchable and usable.

## Interview checklist

Before saying an architecture is production-ready, be prepared to discuss:

- [ ] What specific failure does this pattern solve?
- [ ] What is the baseline it improves?
- [ ] What are its latency and token-cost implications?
- [ ] How do you evaluate retrieval quality?
- [ ] How do you verify answer faithfulness?
- [ ] What happens when evidence is missing or contradictory?
- [ ] How do you preserve source citations and provenance?
- [ ] How do you secure tools and retrieved content?
- [ ] What monitoring and fallback paths exist?

---

## Further reading — original research and technical references

Use these to validate the concepts and explore implementation details:

1. **RAG Fusion / Reciprocal Rank Fusion:** Cormack, Clarke & Büttcher, *Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods* (2009). https://plg.uwaterloo.ca/~gvcormac/cormacksigir09-rrf.pdf
2. **HyDE:** Gao et al., *Precise Zero-Shot Dense Retrieval without Relevance Labels* (2022). https://arxiv.org/abs/2212.10496
3. **Corrective RAG:** Yan et al., *Corrective Retrieval Augmented Generation* (2024). https://arxiv.org/abs/2401.15884
4. **Self-RAG:** Asai et al., *Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection* (2023/2024). https://arxiv.org/abs/2310.11511
5. **GraphRAG:** Microsoft Research, *From Local to Global: A Graph RAG Approach to Query-Focused Summarization*. https://arxiv.org/abs/2404.16130
6. **CLIP:** Radford et al., *Learning Transferable Visual Models From Natural Language Supervision*. https://arxiv.org/abs/2103.00020

**Note:** “Agentic RAG” is a broad architectural pattern rather than one single canonical algorithm. Implementations differ in planning, tool selection, state management, and orchestration.

---

*Prepared as an interview study guide. Validate framework APIs, model capabilities, and provider-specific implementation details against the versions used in your project.*
