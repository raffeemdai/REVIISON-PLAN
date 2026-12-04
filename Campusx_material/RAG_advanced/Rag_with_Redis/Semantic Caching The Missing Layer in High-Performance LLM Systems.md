# (18) Semantic Caching: The Missing Layer in High-Performance LLM Systems | LinkedIn

[![Newsletter Logo](https://media.licdn.com/dms/image/v2/D4D12AQHILTA8Oz8K9Q/series-logo_image-shrink_100_100/series-logo_image-shrink_100_100/0/1693838663726?e=1798070400&v=beta&t=gH62IXslbvKYFSf4_IK3upA65jBtCDOnSuhmhQWY89Y)](/newsletters/future-of-technology-6980020639659122688/)

[

Future of Technology

](/newsletters/future-of-technology-6980020639659122688/)

2,178 subscribers

Subscribe

![](https://media.licdn.com/dms/image/v2/D5612AQGMGWufwa4OJQ/article-cover_image-shrink_720_1280/B56ZwiMAL4JYAI-/0/1770100107111?e=1798070400&v=beta&t=Ogte7lPNd7uZPRYOiMei_jJ5dkJuYF-mqxXsfMYRdus)

# Semantic Caching: The Missing Layer in High-Performance LLM Systems

[

![Vikas Sharma](https://media.licdn.com/dms/image/v2/D5603AQHlVPwtuGG16Q/profile-displayphoto-scale_100_100/B56aIdyybrKYAY-/0/1795796185199?e=1798070400&v=beta&t=KQl46TySGspB6CpkcRiQRJ-rsJRNHGM-IEosU3LLWJ0)

](/in/vikas-sharma005/)

[

## Vikas Sharma

](/in/vikas-sharma005/)

Artificial Intelligence Engineer at Biz4Group LLC

February 3, 2026

> _Why my LLM wasn’t slow because of the model — and how one architectural change made it feel instant_

My LLM wasn’t slow because the model was bad. It was slow because I was calling it far more often than I needed to.

In production, my AI application averaged **2+ seconds per response**. That might sound acceptable on paper, but in practice it was painful. Conversations felt sluggish, users hesitated between messages, and every additional second quietly inflated our API costs.

Like most teams, my first instinct was to optimize the obvious things:

-   Switch to a faster model
-   Tune prompts
-   Reduce token counts
-   Add streaming and retries

Those helped marginally — but none of them fundamentally changed the experience.

The real breakthrough came when I stopped asking:

> **“How do I make the LLM faster?”**

…and instead asked:

> **“How many of these LLM calls do I actually need to make?”**

### This Insight Didn’t Come From Theory

This shift didn’t happen in isolation. At [**Biz4Group**](https://www.biz4group.com/), we see this pattern repeatedly while building production AI systems for startups and enterprises — LLM latency is rarely a model problem. It’s almost always an architectural one.

Across conversational agents, internal copilots, and AI-powered customer support platforms, we found that teams were over-calling LLMs for intents the system had already seen. Introducing **semantic caching as a first-class architectural layer** consistently delivered the biggest performance gains — often more than model upgrades or prompt optimization combined.

That realization led me to **semantic caching with Redis and Google Gemini**, reducing average latency by **~6×** while also cutting down redundant LLM calls and cost.

This article walks through:

-   Why traditional caching fails for LLMs
-   How semantic caching works in practice
-   A production-ready Redis + Gemini architecture
-   Real latency numbers
-   Trade-offs you should understand before using it

---

### The Real Cost of LLM Latency

Every LLM request involves:

-   A network round-trip
-   Tokenization
-   Model inference
-   Response generation

Even “fast” models are still remote, probabilistic systems. In interactive products — chatbots, copilots, assistants — users feel that latency immediately.

What makes this worse is that users repeat themselves constantly:

-   Same question, slightly rephrased
-   Same intent, different wording
-   Same request across sessions

Without memory, your system happily recomputes answers it already knows.

---

### Why Traditional Caching Doesn’t Work for Natural Language

Classic caching relies on **exact string matching**.

That means these two prompts are treated as unrelated:

-   _“What’s the capital of France?”_
-   _“Tell me the capital city of France”_

Even though the intent is identical, the cache misses — and the LLM is called again.

This mismatch between natural language and key-value caching is where most LLM systems leak performance and money.

---

### Semantic Caching: Cache Meaning, Not Text

Semantic caching fixes this by operating at the **embedding level**.

Instead of caching raw prompts, we:

1.  Convert prompts into vector embeddings
2.  Store them in a vector-aware cache
3.  Use similarity search to detect intent overlap
4.  Reuse previous responses when the meaning matches

The system stops caring _how_ something is phrased and starts caring _what it means_.

---

### Low-Latency LLM Architecture with Redis and Gemini

To make this concrete, let’s look at how the system is structured end to end.

The diagram below shows how Redis acts as a **semantic memory layer** in front of the LLM, allowing most repeated or similar queries to bypass model inference entirely.

![Article content](https://media.licdn.com/dms/image/v2/D5612AQF4mIfUennsCQ/article-inline_image-shrink_1000_1488/B56ZwiMbkaJYAQ-/0/1770100214885?e=1798070400&v=beta&t=JIuehckfmwO_KR0kDrvJYItaDJMP_cBE9llcfYp24f4)
Low-latency LLM serving architecture using Redis semantic caching and Gemini, with latency estimates for key stages

### Architecture Walkthrough (How the System Actually Works)

Here’s the request flow step by step:

1.  **User Request → API Gateway** Authentication, rate limiting, and routing happen at the edge.
2.  **Application Service** The prompt is normalized and prepared for embedding.
3.  **Embedding Model (Gemini Embeddings)** The prompt is converted into a semantic vector (~30ms).
4.  **Redis Vector Store (Embeddings + Responses)**

This is the key insight: **most user queries never reach the LLM once the cache warms up.**

---

### Implementation: Semantic Caching with Redis and Gemini (Python)

### Generating Embeddings with Gemini

```
from google import genai
from google.genai import types

client = genai.Client(api_key=GOOGLE_API_KEY)

def embed_text(text: str):
    response = client.models.embed_content(
        model="gemini-embedding-001",
        contents=text,
        config=types.EmbedContentConfig(
            task_type="SEMANTIC_SIMILARITY"
        ),
    )
    return response.embeddings[0].values 
```

---

### Configuring Redis as a Semantic Cache

```
from redisvl.extensions.cache.llm import SemanticCache
from redisvl.utils.vectorize import CustomVectorizer

vectorizer = CustomVectorizer(embed_text)

cache = SemanticCache(
    name="llm_semantic_cache",
    redis_url="redis://localhost:6379",
    vectorizer=vectorizer,
    distance_threshold=0.1,
) 
```

The similarity threshold is critical — too aggressive and you risk false positives; too strict and you reduce hit rates.

---

### Cache-Aware LLM Request Flow

```
def get_llm_response(prompt: str):
    cached = cache.check(prompt=prompt)
    if cached:
        return cached[0]["response"]

    response = client.models.generate_content(
        model="gemini-2.5-flash",
        contents=prompt
    ).text

    cache.store(prompt=prompt, response=response)
    return response 
```

This single decision point eliminates a huge number of redundant LLM calls.

---

### What Almost Didn’t Work

My first version of this system wasn’t perfect.

Early issues included:

-   Overly aggressive cache hits returning slightly stale answers
-   Low hit rates due to conservative thresholds
-   Caching prompts tied to real-time data

---

### How This Shows Up in Real Client Systems at Biz4Group

At **[Biz4Group,](https://www.biz4group.com/)** we apply this semantic caching pattern in real production environments — not demos.

In client deployments, the biggest wins came from:

-   Identifying **low-variance intents** (FAQs, internal knowledge queries, workflow confirmations)
-   Layering semantic caching _before_ RAG and generation
-   Treating Redis not just as infrastructure, but as **AI memory**

Across multiple systems, semantic caching reduced:

-   End-to-end response latency by **4–7×**
-   Redundant LLM calls by **40–70%**
-   Monthly LLM spend without sacrificing response quality

The key lesson: performance breakthroughs don’t usually come from changing models — they come from changing **when** models are called.

---

### Real Results: Before vs After

**Scenario** **Average Latency**

Cold LLM call ~2.2 seconds

Semantic cache hit ~0.35–0.4 seconds

That’s a **~6× latency reduction**, plus fewer tokens and lower cost.

---

### When Semantic Caching Is the Wrong Tool

Semantic caching is powerful, but not universal.

Avoid or limit it when:

-   Answers change frequently (live data, prices)
-   Outputs must always be freshly generated
-   Prompts are highly creative or exploratory
-   Context changes drastically between requests

It works best when **intent repeats but phrasing varies** — which is surprisingly common.

---

### Why This Matters in Production

Semantic caching delivers compounding benefits:

-   Faster, more responsive user experiences
-   Lower LLM API costs
-   Built-in system memory
-   Better resilience during rate limits or outages

If you’re already using RAG, semantic caching is the **missing layer between retrieval and generation**.

At **Biz4Group**, this approach has become a default design principle: treat LLMs as an expensive reasoning layer — not a reflexive API call.

---

### Final Takeaway

If your LLM feels slow, the instinct is to blame the model.

In practice, the bigger problem is often architectural — calling the model when you don’t need to.

Semantic caching turns Redis into a **memory layer for your AI system**. It lets your application reuse understanding instead of recomputing it, delivering faster responses, lower costs, and better reliability — without changing the model.

Before upgrading your LLM, ask yourself:

> **How many of my LLM calls could I avoid entirely?**

The answer is usually bigger than you think.

<iframe title="article content embedded iframe" id="reader-article-content__chartbeat-iframe" class="reader-article-content__chartbeat-iframe"></iframe>

## Embedded Content

---