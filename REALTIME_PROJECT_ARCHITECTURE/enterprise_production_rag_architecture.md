# Complete Enterprise Production RAG Architecture -- Tools & Alternatives

> **Legend:** 🟢 **Core** = essential capability (the product can be
> replaced). 🔵 **Alternatives** = other tools with similar
> capabilities. 🟠 **Optional/advanced** = depends on scale, cloud and
> security requirements.

## 1. Complete production RAG architecture flow

The diagrams below use **Mermaid**, so they remain editable as text and
render visually in Markdown viewers that support Mermaid (including
GitHub).

``` mermaid
flowchart TB
    A["1. DATA SOURCES<br/>PDF • DOCX • PPT • HTML • SharePoint<br/>S3 • Azure Blob • Snowflake • SQL databases"]

    B["2. DOCUMENT INGESTION & EXTRACTION<br/><b>Primary: Docling</b><br/>Alternatives: Unstructured.io • LlamaParse • Apache Tika"]
    B2["OCR & TABLE EXTRACTION<br/>Azure Document Intelligence • AWS Textract<br/>Google Document AI • Tesseract"]

    C["3. DOCUMENT REGISTRY & STORAGE<br/><b>Primary: PostgreSQL</b><br/>Alternatives: Azure SQL • MySQL<br/>Original files: Azure Blob • AWS S3 • GCS"]

    D["4. BACKGROUND PROCESSING & TASK QUEUES<br/><b>Primary: Celery + Redis</b><br/>Alternatives: Celery + RabbitMQ • Dramatiq • RQ<br/>Event streaming: Kafka • Redpanda • Kinesis<br/>Workflow: Prefect • Airflow • Dagster"]

    E["5. CLEANING, CHUNKING & ENRICHMENT<br/><b>Primary: Docling HybridChunker</b><br/>Alternatives: LangChain Text Splitters • LlamaIndex<br/>Entity extraction: spaCy • GLiNER<br/>PII detection: Presidio • Azure AI Language"]

    F["6. EMBEDDING GENERATION<br/><b>Primary: OpenAI Embeddings</b><br/>Alternatives: Cohere Embed • Voyage AI • BGE<br/>E5 • Sentence Transformers"]

    G["7. VECTOR DATABASE & INDEXING<br/><b>Primary: Qdrant</b><br/>Alternatives: Pinecone • Weaviate • Milvus • pgvector • Azure AI Search<br/>Keyword index: Elasticsearch • OpenSearch<br/>Dense + Sparse + BM25"]

    A --> B --> B2 --> C --> D --> E --> F --> G

    G --> H

    subgraph R["RUNTIME QUERY PIPELINE"]
      direction TB
      H["8. API, AUTHENTICATION & ACCESS CONTROL<br/>FastAPI • Django • Flask<br/>Entra ID • OAuth2 • Keycloak<br/>RBAC • ABAC • Open Policy Agent"]
      I["9. INPUT SECURITY / LLM FIREWALL<br/>Lakera Guard • NVIDIA NeMo Guardrails<br/>Guardrails AI • Azure AI Content Safety"]
      J["10. ORCHESTRATION & WORKFLOW<br/><b>Primary: LangGraph</b><br/>Alternatives: LangChain • LlamaIndex • OpenAI Agents SDK"]
      K["11. SEMANTIC CACHE & PERFORMANCE<br/><b>Primary: Redis + RedisVL</b><br/>Alternatives: GPTCache • custom vector cache<br/>Exact • Semantic • Embedding • Retrieval cache"]
      L["12. RETRIEVAL & RERANKING<br/>Qdrant • Pinecone • Weaviate • Elasticsearch<br/><b>Primary reranker: Cohere Rerank</b><br/>Alternatives: BGE • Jina • Voyage Rerank<br/>Hybrid search • RRF • metadata filters • Top-K"]
      M["13. LLM GATEWAY & MODEL MANAGEMENT<br/><b>Primary: LiteLLM</b><br/>Alternatives: Portkey • Kong AI Gateway • Cloudflare AI Gateway"]
      N["14. LLM PROVIDERS<br/>GPT • Claude • Gemini • Llama • Mistral • Azure OpenAI"]
      O["15. OUTPUT FIREWALL & VALIDATION<br/>Lakera • NeMo Guardrails • Guardrails AI • Pydantic<br/>PII • unsafe output • schema • citation validation"]
      P["16. RESPONSE TO USER<br/>Answer • Sources • Citations • Feedback"]

      H --> I --> J --> K --> L --> M --> N --> O --> P
    end

    subgraph X["CROSS-CUTTING CAPABILITIES — SUPPORT MULTIPLE STAGES"]
      direction LR
      Q["17. OBSERVABILITY<br/>Langfuse • LangSmith • Phoenix<br/>OpenTelemetry • Prometheus • Grafana<br/>Datadog • Loki"]
      S["18. EVALUATION & QUALITY<br/>Ragas • DeepEval • TruLens<br/>Promptfoo • Evidently AI"]
      T["19. DEPLOYMENT & INFRASTRUCTURE<br/>Docker • Kubernetes • ECS<br/>GitHub Actions • Azure DevOps • Jenkins<br/>Terraform • Pulumi"]
    end

    Q -. traces, metrics and logs .-> H
    Q -. traces, metrics and logs .-> J
    Q -. traces, metrics and logs .-> M
    S -. evaluates retrieval and answers .-> L
    S -. evaluates model output .-> O
    T -. deploys and operates services .-> H
    T -. deploys and operates services .-> D

    classDef core fill:#e8f5e9,stroke:#2e7d32,color:#16351b,stroke-width:1.5px;
    classDef runtime fill:#fff3e0,stroke:#ef6c00,color:#4e2b00;
    classDef cross fill:#f3e8ff,stroke:#7e22ce,color:#35104f;
    class A,B,C,D,E,F,G,H,I,J,K,L,M,N,O,P core;
    class Q,S,T cross;
```

**How to read the architecture**

-   The upper section is the **offline ingestion/indexing pipeline**. It
    prepares documents for search.
-   The runtime section is the **online query pipeline**. It
    authenticates a user, checks security and cache, retrieves evidence,
    calls a model and validates the response.
-   Observability, evaluation and deployment are **cross-cutting
    capabilities**. They support multiple stages; they are not simply
    the final steps in a request.

## 2. Recommended tools and alternatives by layer

### 1. Data sources

**Examples:** PDF, DOCX, PPT, HTML, SharePoint, S3, Azure Blob,
Snowflake and SQL databases.

### 2. Document ingestion and extraction

  -----------------------------------------------------------------------
  Capability              Primary choice          Alternatives
  ----------------------- ----------------------- -----------------------
  Document parsing        Docling                 Unstructured.io /
                                                  LlamaParse / Apache
                                                  Tika

  OCR                     Azure Document          AWS Textract / Google
                          Intelligence            Document AI / Tesseract

  Table extraction        Docling                 Unstructured / Camelot
                                                  / Tabula

  HTML extraction         BeautifulSoup           Trafilatura /
                                                  Unstructured

  Image extraction        Docling                 Unstructured / PyMuPDF
  -----------------------------------------------------------------------

**Recommendation:** Learn Docling and Unstructured.io. They overlap, but
can also complement each other for different document types and
extraction requirements.

### 3. Document registry and storage

  -----------------------------------------------------------------------
  Capability              Primary choice          Alternatives
  ----------------------- ----------------------- -----------------------
  Document registry and   PostgreSQL              Azure SQL / MySQL
  metadata                                        

  Original document       Azure Blob              AWS S3 / Google Cloud
  storage                                         Storage / MinIO
  -----------------------------------------------------------------------

Keep original files in object storage, document metadata and permissions
in a relational database, and searchable chunks in the vector index. Do
not make the vector database the only source of truth.

### 4. Background processing and workflow

  Capability               Primary choice   Alternatives
  ------------------------ ---------------- -------------------------------------
  Background task queue    Celery           Dramatiq / RQ
  Message broker           Redis            RabbitMQ
  Event streaming          Kafka            Redpanda / AWS Kinesis
  Workflow orchestration   Prefect          Airflow / Dagster
  Queue autoscaling        KEDA             Kubernetes HPA / custom autoscaling

**Know the difference:**

-   **Celery** executes background tasks.
-   **Redis or RabbitMQ** can act as a Celery broker.
-   **Kafka** distributes event streams; it is not a direct replacement
    for every Celery use case.
-   **Airflow, Prefect and Dagster** orchestrate broader workflows and
    dependencies.

For a first implementation, Celery + Redis is a practical starting
point. Add Kafka when event-streaming requirements justify it.

### 5. Cleaning, chunking and enrichment

  -----------------------------------------------------------------------
  Capability              Primary choice          Alternatives
  ----------------------- ----------------------- -----------------------
  Structure-aware         Docling HybridChunker   Unstructured chunking
  chunking                                        

  Recursive chunking      LangChain               LlamaIndex

  Semantic chunking       LlamaIndex              LangChain / custom

  Parent-child chunking   LangChain               LlamaIndex

  Entity extraction       spaCy                   GLiNER / LLM extraction

  PII detection           Presidio                Azure AI Language
  -----------------------------------------------------------------------

Learn fixed-size, recursive, semantic, parent-child and table-aware
chunking, along with metadata enrichment, deduplication, document IDs
and content hashes.

### 6. Embedding generation

  Primary choice          Alternatives
  ----------------------- --------------------------
  OpenAI Embeddings       Cohere Embed / Voyage AI
  BGE                     E5 / GTE
  Sentence Transformers   BGE / E5

Store the embedding model name, version and vector dimension with the
index configuration. Changing embedding models generally requires
re-embedding and rebuilding or migrating the affected index.

### 7. Vector database and search

  Primary choice    Alternatives
  ----------------- ------------------------------
  Qdrant            Pinecone / Weaviate / Milvus
  Pinecone          Qdrant / Weaviate
  pgvector          Qdrant / Pinecone
  Elasticsearch     OpenSearch
  Azure AI Search   Elasticsearch / OpenSearch

Learn vector similarity, metadata filtering, dense and sparse retrieval,
BM25, hybrid search and index lifecycle management.

### 8. API, authentication and access control

  -----------------------------------------------------------------------
  Capability              Primary choice          Alternatives
  ----------------------- ----------------------- -----------------------
  API framework           FastAPI                 Django / Flask

  Identity provider       Microsoft Entra ID      Keycloak / other OAuth2
                                                  or OIDC providers

  Authorization policy    RBAC / ABAC             Open Policy Agent (OPA)
  -----------------------------------------------------------------------

Enforce authorization at retrieval time. A user must only retrieve
documents they are allowed to access.

### 9. Input security and LLM firewall

  -----------------------------------------------------------------------
  Capability              Primary choice          Alternatives
  ----------------------- ----------------------- -----------------------
  Prompt-injection        Lakera Guard            Other specialist AI
  detection                                       security solutions

  Conversational          NVIDIA NeMo Guardrails  Guardrails AI
  guardrails                                      

  Content safety          Azure AI Content Safety AWS Bedrock Guardrails

  PII detection           Presidio                AWS Comprehend / Azure
                                                  AI Language
  -----------------------------------------------------------------------

Protect against direct and indirect prompt injection, jailbreaks,
malicious document instructions, PII exposure and unauthorized tool
calls. Apply security checks to user input, retrieved content, model
output and tool execution.

### 10. Orchestration and workflow

  Primary choice   Alternatives
  ---------------- --------------------------------------------
  LangGraph        LangChain / LlamaIndex / OpenAI Agents SDK

Use LangGraph for stateful workflows, branching, retries, human approval
and tool execution. Keep the application and infrastructure interfaces
independent of the orchestration framework.

### 11. Semantic cache and performance

  Capability          Primary choice   Alternatives
  ------------------- ---------------- ---------------------------------
  Exact-match cache   Redis            Memcached
  Semantic cache      RedisVL          GPTCache / custom vector cache
  Embedding cache     Redis            PostgreSQL / local cache
  Retrieval cache     Redis            Application-level cache
  Session cache       Redis            Database-backed session storage

Useful Python packages:

-   `redis` --- Redis Python client.
-   `redisvl` --- Redis vector search and semantic caching.
-   `langchain-redis` --- LangChain integration.

**Production safety:** Scope cache entries by tenant and user
permissions. Check document freshness and invalidate affected entries
when source documents or access policies change. Never return a cached
response across unauthorized tenant or user boundaries.

### 12. Retrieval and reranking

  -----------------------------------------------------------------------
  Capability              Primary choice          Alternatives
  ----------------------- ----------------------- -----------------------
  Vector retrieval        Qdrant                  Pinecone / Weaviate

  Keyword retrieval       Elasticsearch BM25      OpenSearch

  Hybrid search           Qdrant                  Pinecone / Weaviate /
                                                  Azure AI Search

  Reranking               Cohere Rerank           BGE Reranker / Jina
                                                  Reranker / Voyage
                                                  Rerank

  Query rewriting         LangChain               LlamaIndex / custom LLM

  Reciprocal Rank Fusion  Search engine / custom  Elasticsearch /
                          Python                  OpenSearch

  Context compression     LangChain               LlamaIndex
  -----------------------------------------------------------------------

**Example retrieval sequence:**

1.  Qdrant retrieves candidate chunks using vector search.
2.  BM25 retrieves keyword matches.
3.  Reciprocal Rank Fusion merges the result lists.
4.  Cohere Rerank scores candidate chunks against the user's question.
5.  The application selects the best chunks and assembles context.

**Cohere alternatives:** Cohere Embed and Cohere Rerank are separate
products/capabilities. Embeddings create vectors; reranking scores and
reorders retrieved candidates. You can replace Cohere Rerank with BGE,
Jina or Voyage without replacing the entire retrieval pipeline, provided
you adapt the integration.

### 13. LLM gateway and model management

  Primary choice         Alternatives
  ---------------------- -----------------------
  LiteLLM                Portkey
  Kong AI Gateway        Cloudflare AI Gateway
  Azure API Management   Kong / custom gateway

Learn centralized model configuration, routing, provider switching,
retries, fallbacks, rate limits, budgets, token tracking and cost
management.

### 14. LLM providers

  Provider/model family     Examples
  ------------------------- -------------------------------------------
  OpenAI                    GPT models
  Anthropic                 Claude models
  Google                    Gemini models
  Open-source               Llama / Mistral
  Enterprise cloud access   Azure OpenAI / Amazon Bedrock / Vertex AI

Use a gateway or an internal model-provider interface to reduce
application-level vendor lock-in.

### 15. Output firewall and validation

  -----------------------------------------------------------------------
  Capability              Primary choice          Alternatives
  ----------------------- ----------------------- -----------------------
  Output guardrails       NeMo Guardrails         Guardrails AI

  Structured output       Pydantic                JSON Schema / custom
  validation                                      validation

  PII checks              Presidio                Cloud provider services

  Citation checks         Custom validation       Evaluation framework
                                                  support
  -----------------------------------------------------------------------

Validate structured responses, citations, sensitive information and
policy compliance before returning an answer.

### 16. Response to user

Return the answer with relevant source citations, document references
and appropriate user feedback controls.

### 17. Monitoring, observability and tracing

  Capability            Primary choice   Alternatives
  --------------------- ---------------- ------------------------------
  LLM tracing           Langfuse         LangSmith / Arize Phoenix
  Distributed tracing   OpenTelemetry    Vendor-specific tracing SDKs
  Metrics               Prometheus       Datadog
  Dashboards            Grafana          Datadog
  Log aggregation       Loki             ELK / Splunk
  Error tracking        Sentry           Datadog

Monitor API latency, retrieval latency, LLM latency, cache hit ratio,
token usage, cost, queue backlog, failures and security events.

Use a correlation/trace ID to follow a single request across FastAPI,
Redis, the vector database, LiteLLM and the model provider.

### 18. RAG evaluation and quality testing

  Capability                     Primary choice   Alternatives
  ------------------------------ ---------------- ---------------
  RAG evaluation                 Ragas            TruLens
  LLM testing                    DeepEval         Promptfoo
  Prompt/model comparison        Promptfoo        DeepEval
  Quality and drift monitoring   Evidently AI     Arize Phoenix
  Human feedback and review      Langfuse         LangSmith

Important Ragas metrics include faithfulness, answer relevancy, context
precision, context recall and noise sensitivity.

Run evaluation at three stages:

1.  **Offline:** Evaluate against a prepared dataset before deployment.
2.  **CI/CD:** Run regression tests when changing prompts, models,
    embeddings or retrieval settings.
3.  **Online:** Monitor real-user feedback and sampled production
    quality.

### 19. Deployment and infrastructure

  Capability                Primary choice    Alternatives
  ------------------------- ----------------- ---------------------------------------
  Containers                Docker            Podman
  Container orchestration   Kubernetes        ECS / Azure Container Apps
  CI/CD                     GitHub Actions    Azure DevOps / Jenkins
  Secrets                   Azure Key Vault   AWS Secrets Manager / HashiCorp Vault
  Infrastructure as code    Terraform         Pulumi / Bicep
  Autoscaling               KEDA              Kubernetes HPA

## 3. Two separate production pipelines

### A. Offline document ingestion and indexing pipeline

``` mermaid
flowchart TD
    A["Upload / SharePoint / S3 / Azure Blob"]
    B["FastAPI receives document"]
    C["Register document ID, version and status"]
    D["Queue background job"]
    E["Celery worker"]
    F["Docling / Unstructured extraction"]
    G["Clean, chunk and enrich metadata"]
    H["Generate embeddings"]
    I["Write chunks and vectors to Qdrant"]
    J["Update PostgreSQL registry"]
    K["Mark document indexed"]

    A --> B --> C --> D --> E --> F --> G --> H --> I --> J --> K
```

Example flow:

1.  A user uploads 1,000 PDFs.
2.  FastAPI receives the uploads.
3.  Document IDs and metadata are registered.
4.  Celery creates background jobs.
5.  Workers extract content using Docling or Unstructured.
6.  Chunks and embeddings are generated.
7.  Chunks are indexed in Qdrant.
8.  Document status is updated in PostgreSQL.

Build in retries, idempotency, duplicate prevention, failure handling,
document versioning and deletion workflows.

### B. Online user query and response pipeline

``` mermaid
flowchart TD
    A["User question"]
    B["FastAPI authentication and authorization"]
    C["Input security checks"]
    D["LangGraph orchestration"]
    E{"Authorized semantic cache hit?"}
    F["Return validated cached response"]
    G["Query rewrite and embedding"]
    H["Hybrid retrieval from Qdrant and BM25"]
    I["RRF and Cohere Rerank / alternatives"]
    J["Document permission and context validation"]
    K["LiteLLM gateway"]
    L["GPT / Claude / Gemini / Llama"]
    M["Output firewall and response validation"]
    N["Cache eligible response"]
    O["Return answer with citations"]

    A --> B --> C --> D --> E
    E -->|Yes| F --> O
    E -->|No| G --> H --> I --> J --> K --> L --> M --> N --> O
```

Observability traces the whole request. Ragas and other evaluation tools
assess quality through test sets and sampled production data.

## 4. Priority learning checklist

### Priority 1 --- Core production skills

-   [ ] Docling and Unstructured.io
-   [ ] Celery + Redis
-   [ ] PostgreSQL document registry
-   [ ] Qdrant or Pinecone
-   [ ] Embedding models and versioning
-   [ ] Hybrid retrieval and BM25
-   [ ] Cohere Rerank and at least one alternative
-   [ ] Redis semantic caching with RedisVL
-   [ ] LiteLLM gateway
-   [ ] Lakera Guard / NeMo Guardrails
-   [ ] LangGraph
-   [ ] Ragas
-   [ ] Langfuse + OpenTelemetry
-   [ ] FastAPI + Docker

### Priority 2 --- Advanced enterprise skills

-   [ ] Kafka / Redpanda
-   [ ] Kubernetes + KEDA
-   [ ] Airflow / Prefect
-   [ ] Arize Phoenix
-   [ ] Prometheus + Grafana
-   [ ] DeepEval / Promptfoo
-   [ ] RBAC / ABAC / OPA
-   [ ] Terraform
-   [ ] Model and vector-index migration

## 5. Suggested hands-on enterprise project stack

  Category              Selected tool
  --------------------- --------------------------
  Document extraction   Docling + Unstructured
  Task processing       Celery + Redis
  Document registry     PostgreSQL
  Object storage        Azure Blob
  Chunking              Docling HybridChunker
  Embeddings            OpenAI / BGE
  Vector DB             Qdrant
  Reranking             Cohere Rerank
  Semantic cache        RedisVL
  Workflow              LangGraph
  Gateway               LiteLLM
  Firewall              Lakera Guard
  PII                   Presidio
  Evaluation            Ragas + DeepEval
  Observability         Langfuse + OpenTelemetry
  Metrics               Prometheus + Grafana
  API                   FastAPI
  Deployment            Docker + Kubernetes
  CI/CD                 Azure DevOps

This is a practical learning/reference stack, not a mandatory
combination for every enterprise. Select tools based on existing cloud
standards, data residency, security, throughput, cost and operational
skills.

## 6. Avoiding vendor lock-in

Keep replaceable components behind internal interfaces. For example, the
reranker should be swappable without rewriting the retrieval workflow.

``` python
class Reranker:
    def rerank(self, query, documents):
        raise NotImplementedError


class CohereReranker(Reranker):
    ...


class BGEReranker(Reranker):
    ...


class JinaReranker(Reranker):
    ...
```

Select the implementation through configuration:

``` yaml
retrieval:
  vector_db: qdrant
  reranker:
    provider: cohere
    model: rerank-v4.0

llm:
  gateway: litellm
  provider: azure_openai
  model: production-model

cache:
  provider: redis
  semantic_cache: true
```

Apply the same design principle to embedding providers, vector
databases, LLM providers, document extraction engines and observability
platforms.

## 7. Production engineering topics not to skip

1.  Document updates, deletion and re-indexing.
2.  Failed Celery jobs, retries and dead-letter queues.
3.  Duplicate document prevention and idempotency.
4.  Vector database index migration.
5.  Embedding model upgrades.
6.  LLM model upgrades through centralized configuration.
7.  Semantic cache invalidation.
8.  Tenant-level data isolation.
9.  Document-level authorization.
10. Prompt injection and indirect prompt injection.
11. LLM fallback and circuit breakers.
12. Cost optimization and token budgeting.
13. RAG quality regression testing.
14. Distributed tracing and incident debugging.
15. High availability and autoscaling.

------------------------------------------------------------------------

## Final recommendation

Learn the primary stack deeply, then practise replacing:

-   Cohere Rerank → BGE / Jina / Voyage.
-   Qdrant → Pinecone.
-   LiteLLM → Portkey.
-   Langfuse → Arize Phoenix.
-   Docling → Unstructured.io.

For senior enterprise GenAI and Data Engineering roles, being able to
explain the trade-offs and implement a component swap is more valuable
than memorizing product names.
