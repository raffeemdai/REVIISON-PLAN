---
title: "Retrieval-Augmented Generation (RAG): A Beginner’s Guide — Part 14"
author: Shubham Nagar
author_url: "https://medium.com/@shubhamnagar234"
published: 2026-09-29
source: Medium
source_url: "https://medium.com/@shubhamnagar234/retrieval-augmented-generation-rag-a-beginners-guide-part-14-c61ec8ea73a5"
reading_time: 13 min read
---

# Retrieval-Augmented Generation (RAG): A Beginner’s Guide — Part 14

> A beginner-friendly guide to RAG, why it is necessary, in-context learning, indexing, retrieval, augmentation, and generation.

In the previous parts, we explored the building blocks required to work with external knowledge in LangChain.

We learned how to:

- Load information using Document Loaders
- Split large documents using Text Splitters
- Convert text into numerical representations using Embeddings
- Store and search embeddings using Vector Stores
- Retrieve relevant information using Retrievers

But how do we bring all these components together to answer a user’s question?

Imagine a user asks:

> **“What is the refund policy for this company?”**

The answer may exist inside a company’s internal documents, but the LLM may not have access to that information through its pretrained knowledge.

Instead of retraining the model, we can retrieve the relevant information and provide it to the LLM as context.

This is the idea behind **Retrieval-Augmented Generation (RAG)**.

> **RAG combines information retrieval with language generation: the system retrieves relevant documents from a knowledge base and uses them as context to generate a grounded response.**

In this part, we’ll understand what RAG is, why it is necessary, and how its four major stages — **Indexing, Retrieval, Augmentation, and Generation** — work together to produce a final response.

## Overview

- _What is RAG?_
- _Why RAG is Necessary?_
- _Fine-tuning_
- _Components of RAG_
- _In-Context Learning_
- _Emergent Property_
- _Context_
- _Understanding RAG / How RAG Works?_
- _Indexing_
- _Retrieval_
- _Augmentation_
- _Generation_
- _Retrieval-Augmented Generation (RAG) Complete Flow_
- _Key Takeaways_
- _Conclusion_
- _What’s Next?_

## What is RAG?

**Retrieval-Augmented Generation (RAG)** is a technique that combines **information retrieval with language generation**.

Instead of relying only on the knowledge stored in a model’s parameters, RAG first retrieves relevant information from an external knowledge base and then provides that information to the model as context for generating a response.

![Retrieval-Augmented Generation (RAG) combines retrieved information with an LLM to generate a grounded response.](https://miro.medium.com/v2/1*53JIFSFs6gMEVTnt52CsmA.png)

_Retrieval-Augmented Generation (RAG) combines retrieved information with an LLM to generate a grounded response._

**RAG can be thought of as giving an LLM additional information at the time of answering a question.**

For example, suppose we have a collection of company documents containing its policies. When a user asks:

```
"What is the company's refund policy?"
```

A RAG system can:

```
User Query
    ↓
Retrieve Relevant Documents
    ↓
Provide Documents as Context
    ↓
LLM
    ↓
Grounded Response
```

This allows the model to generate an answer using information retrieved from the knowledge base.

### Benefits of Using RAG

RAG provides several important benefits:

- Up-to-date information — Information can be retrieved from an external knowledge source instead of relying only on the model’s pretrained knowledge.
- Better privacy — Applications can work with their own knowledge bases and private documents.
- No limit of document size — Large collections of documents can be stored externally and relevant information can be retrieved when needed rather than providing everything to the LLM at once.

> **RAG makes a language model more useful by giving it additional information at the time a question is asked, allowing it to generate responses using retrieved context.**

## Why RAG is Necessary?

Standard LLMs are powerful because they contain a large amount of **parametric knowledge** learned during training. However, they still face some important limitations.

![Diagram showing an LLM using parametric knowledge and highlighting three limitations: private data, outdated information, and hallucinations.](https://miro.medium.com/v2/1*U8HCSyMM0NXF--zpwtQyQw.png)

_Key limitations of standard LLMs that motivate the need for Retrieval-Augmented Generation (RAG)._

### 1. Private Data

An LLM cannot answer questions about **private or proprietary information** that was not included in its training data.

For example, an organization’s internal documents, company policies, or private knowledge base may not be part of the model’s training data.

### 2. Outdated Information

LLMs have a **knowledge cutoff date**. This means their pretrained knowledge may not include recent events or newly created information.

For example, a model may not know about an event that happened after its training data was collected.

### 3. Hallucinations

LLMs can sometimes generate **confident but factually incorrect information**.

When the model does not have reliable information for a question, it may still produce an answer that sounds plausible.

These limitations create the need for a mechanism that can provide the LLM with **relevant external information at query time**.

This is where **RAG** becomes useful: instead of depending only on the model’s parametric knowledge, we can retrieve relevant information from an external knowledge source and provide it as context.

## Fine-tuning

One possible solution to these limitations is **fine-tuning** the model.

Fine-tuning involves taking a **pre-trained LLM** and training it further on a specific dataset so that it becomes better suited for a particular domain or task.

![Diagram showing a pre-trained LLM going through fine-tuning, with approaches including supervised tuning, continued pre-training, and RLHF.](https://miro.medium.com/v2/1*RW5o0WOQ6Izd9dBK1AqJAw.png)

_Fine-tuning adapts a pre-trained LLM to a specific domain or task through additional training._

However, fine-tuning has some limitations:

- High Cost: Training a model requires significant computational resources.
- Complexity: Preparing training data and managing the fine-tuning process can be complex.
- Keeping Information Updated: When new information becomes available, the model may need to be fine-tuned again.

Because of these limitations, fine-tuning is not always the best approach for providing a model with frequently changing or private information.

**RAG provides a cheaper and more flexible alternative** by retrieving relevant information when the user asks a question, without requiring the model itself to be retrained.

## Components of RAG

RAG combines several components to bring external knowledge into an LLM before generating a response.

The main components are:

- Document Loaders — Load information from sources such as PDFs, text files, web pages, and CSVs.
- Text Splitters — Break large documents into smaller, manageable chunks.
- Vector Databases — Store the vector embeddings of document chunks so they can be searched efficiently.
- Retrievers — Find the most relevant documents or chunks based on the user’s query.

![Diagram showing RAG connected to four components: Document Loaders, Text Splitters, Vector Databases, and Retrievers.](https://miro.medium.com/v2/1*adm_9DhGCWM7Iq3PSgZwxQ.png)

_The four main components used to prepare and retrieve external knowledge in a RAG pipeline._

Together, these components prepare external information and make the relevant context available to the LLM for generating a response.

> **Document Loaders bring the data in, Text Splitters break it into chunks, Vector Databases store it, and Retrievers find the relevant information.**

## In-Context Learning

**In-Context Learning** is a core capability of Large Language Models (LLMs) where the model learns to perform a task by seeing examples directly in the prompt, **without updating its weights**.

For example, we can provide a few examples of text and their sentiment:

- “I love this phone. It’s so smooth.” → Positive
- “This app crashes a lot.” → Negative
- “The camera is amazing!” → Positive

Then, when we provide a new example such as:

> **“I hate the battery life.”**

the model can infer the expected sentiment from the examples provided in the prompt.

![Diagram showing examples of sentiment classification, named entity recognition, and step-by-step math problems used as demonstrations for an LLM.](https://miro.medium.com/v2/1*d2X_cEkJ9i0Ldm3RDT6BGg.png)

_In-Context Learning: the model uses examples provided in the prompt to infer how to solve a task._

> **In-Context Learning allows an LLM to adapt its behavior from examples in the prompt without changing the model’s weights.**

## Emergent Property

An **emergent property** is a behaviour or ability that suddenly appears in a system when it reaches a certain scale or complexity, even though it was not explicitly programmed or expected from its individual components.

In the context of **Large Language Models**, some capabilities can emerge as models become larger and are trained on more data.

> **Emergent properties are capabilities that appear as a system reaches a certain level of scale or complexity.**

## Context

In RAG, the model is not limited to the examples provided in a prompt. Instead, it retrieves **background information, facts, documents, product manuals, and other relevant information** and injects them into the prompt.

This retrieved information becomes the **context** that helps augment the model’s knowledge when answering the user’s question.

The prompt can be structured like this:

```
"""You are a helpful assistant.
Answer the question ONLY from the provided context.
If the context is insufficient, just say you don't know.

{context}
Question: {question}
"""
```

Here:

- **{context}** contains the relevant information retrieved from the knowledge base.
- **{question}** contains the user's original question.
- The LLM uses both to generate the final response.

![Diagram showing a prompt template containing instructions, retrieved context, and a user question.](https://miro.medium.com/v2/1*R4oFgINiigu8YZZ2Xmwidw.png)

_The retrieved context and user question are combined to create the prompt sent to the LLM._

## Understanding RAG: How RAG Works

RAG operates through a **four-step pipeline**:

1. Indexing — Prepare and store the information so it can be retrieved efficiently.
2. Retrieval — Find relevant information based on the user’s query.
3. Augmentation — Combine the retrieved information with the user’s query in a prompt.
4. Generation — Pass the augmented prompt to the LLM to generate the final response.

![Diagram showing a RAG pipeline with query and context entering a prompt, followed by an LLM generating a response, with four stages: indexing, retrieval, augmentation, and generation.](https://miro.medium.com/v2/1*Rik7Dhor1xoOwrES0s4qOA.png)

_The four-step pipeline of Retrieval-Augmented Generation: Indexing, Retrieval, Augmentation, and Generation._

We’ll look at each of these four steps separately in the following sections.

## Indexing

**Indexing** is the process of preparing your knowledge base so that it can be efficiently searched at query time.

In simple terms, indexing involves:

**Loading source documents → Splitting them into manageable chunks → Converting them into vector embeddings → Storing them in a vector database**

This step consists of four sub-steps. Let’s start with the first one.

### 1. Document Ingestion

**Document Ingestion** is the process of loading your source knowledge into memory so it can be processed by the RAG pipeline.

Your knowledge base can contain different types of information, such as:

- PDF reports
- Word documents
- YouTube transcripts
- Blog pages
- GitHub repositories
- Internal wikis
- SQL records
- Scraped webpages

LangChain provides different **Document Loaders** for loading these sources, such as:

- PyPDFLoader
- YouTubeLoader
- WebBaseLoader
- GitLoader
- and others

![Diagram showing a web source being passed through a document loader to produce a document for the RAG pipeline.](https://miro.medium.com/v2/1*Exel5XVkrc0hoB67o4chRA.png)

_Document ingestion loads source information into the RAG pipeline using document loaders._

Once the documents are loaded, they can move to the next indexing step: **splitting the documents into smaller chunks**.

### 2. Text Chunking

**Text Chunking** is the process of breaking large documents into smaller, semantically meaningful chunks.

Why do we need to chunk documents?

- Context Limits: LLMs have context limits, so very large documents cannot always be processed as a single piece of text.
- Better Semantic Search: Smaller, focused chunks can improve the quality of semantic search and retrieval.

LangChain provides several tools for text chunking, including:

- RecursiveCharacterTextSplitter
- MarkdownHeaderTextSplitter
- SemanticChunker

![Diagram showing a web document loaded by a document loader and then divided into multiple smaller text chunks by a text splitter.](https://miro.medium.com/v2/1*TduAEgc53puvLNh5tdPadg.png)

_Text chunking breaks a loaded document into smaller chunks using a text splitter._

These smaller chunks can then be converted into **vector embeddings** and stored in a vector database as part of the next indexing step.

### 3. Embedding Generation

**Embedding Generation** is the process of converting each text chunk into a **dense vector (embedding)** that captures its meaning.

Why do we need embeddings?

- Semantic Similarity: Similar ideas are represented close to each other in vector space.
- Semantic Search: Embeddings allow us to perform fast, fuzzy searches based on meaning rather than exact keyword matches.

LangChain supports different embedding models, including:

- OpenAIEmbeddings
- SentenceTransformerEmbeddings
- InstructorEmbeddings
- And others

![Diagram showing document ingestion and text chunking followed by an embedding model that converts each text chunk into vector embeddings.](https://miro.medium.com/v2/1*CF0AQp5dQH408c5beG-rwA.png)

_Each text chunk is converted into a vector embedding using an embedding model._

These generated embeddings are then stored in a **vector database**, which is the final step of the indexing process.

### 4. Storage in a Vector Store

The final step of indexing is **storing the generated embeddings** in a vector database.

Along with each vector, we also store the **original chunk text and its metadata**. This allows the system to later retrieve the relevant chunks when a user submits a query.

**Vector Database Options:**

- Local: FAISS, Chroma
- Cloud: Pinecone, Weaviate, Milvus, Qdrant

![Diagram showing documents being loaded, split into chunks, converted into embeddings, and stored in a vector store.](https://miro.medium.com/v2/1*KS3eFrwBkbRNKznIDeKh5A.png)

_Text chunks are converted into embeddings and stored in a vector store along with their associated information._

With this step, the **Indexing** stage is complete. The knowledge base is now prepared for efficient retrieval at query time.

## Retrieval

**Retrieval** is the real-time process of finding the most relevant information from the pre-built index created during the **Indexing** stage, based on the user’s question.

In simple words, when a user asks a query, the system performs a **semantic search** and retrieves the most relevant chunks from the vector database.

![Diagram showing a user query going to a retriever, which performs semantic search over a vector store and returns the most relevant document chunks as context.](https://miro.medium.com/v2/1*tr-DcFq5kJjkvWNqAPjZKw.png)

_The retrieval stage uses the user’s query to find the most relevant chunks from the vector store._

It’s like asking:

> **“From all the knowledge I have, which 3–5 chunks are most helpful to answer this query?”**

The retrieved chunks will then be used in the next stage of the RAG pipeline: **Augmentation**.

## Augmentation

**Augmentation** refers to the step where the retrieved documents (chunks of relevant context) are combined with the user’s query to form a new, enriched prompt for the LLM.

In simple words, the retrieved chunks are combined with the user’s query to create a **context-rich prompt**.

![Diagram showing retrieved relevant chunks combined with a user query to create a prompt that is sent to an LLM.](https://miro.medium.com/v2/1*OkHgRbz_K5MOm2mGmFlX9g.png)

_Augmentation combines the retrieved context with the user’s query to build the final prompt for the LLM._

The basic idea is:

```
Retrieved Context + User Query
              ↓
        Enriched Prompt
              ↓
             LLM
```

The enriched prompt provides the LLM with the relevant information it needs to generate a grounded response.

Next, this prompt is passed to the **Generation** stage, where the LLM produces the final response.

## Generation

**Generation** is the final step where a Large Language Model (LLM) uses the user’s query and the retrieved and augmented context to generate a response.

In simple words, the LLM uses the **augmented prompt** to generate a grounded, accurate response.

![Diagram showing a user query and retrieved context being combined into a prompt, which is sent to an LLM to generate the final response.](https://miro.medium.com/v2/1*RqnY2uTGK7hO_sgZQsGfMA.png)

_Generation uses the user’s query and retrieved context to produce the final response through the LLM._

The overall flow is:

```
Query + Retrieved Context
          ↓
     Augmented Prompt
          ↓
         LLM
          ↓
       Response
```

> **This completes the four-step RAG pipeline: Indexing → Retrieval → Augmentation → Generation.**

## Retrieval Augmented Generation (RAG) Complete Flow

Now that we have seen the four individual steps of RAG, let’s put everything together into one complete flow.

The complete **RAG pipeline** can be understood as:

```
Document
   ↓
Document Loader
   ↓
Text Splitter
   ↓
Chunks
   ↓
Embedding Model
   ↓
Embeddings
   ↓
Vector Store
   ↓
        ┌───────────────┐
Query → │   Retriever   │
        └───────┬───────┘
                ↓
      Most Relevant Chunks
                ↓
        Query + Context
                ↓
             Prompt
                ↓
              LLM
                ↓
            Response
```

The first part of the pipeline — **Indexing** — prepares the knowledge base by loading documents, splitting them into chunks, generating embeddings, and storing them in a vector store.

At query time, **Retrieval** finds the most relevant chunks. These chunks are then combined with the user’s query during **Augmentation**, creating the context-rich prompt that is passed to the LLM for **Generation**.

![Complete Retrieval-Augmented Generation (RAG) flow from document indexing to the final LLM response.](https://miro.medium.com/v2/1*pJx-GLrBqpKZMsfvDEGcpA.png)

_Complete Retrieval-Augmented Generation (RAG) flow from document indexing to the final LLM response._

## Key Takeaways

- RAG combines retrieval with generation — instead of relying only on the LLM’s learned knowledge, it provides relevant external context at query time.
- Fine-tuning is not always the best solution — it can be expensive, complex, and difficult to update when the underlying knowledge changes.
- In-Context Learning uses examples in the prompt — the model can adapt to a task without updating its weights.
- Context augments the model’s knowledge — relevant documents, facts, manuals, or other information can be injected into the prompt before generation.
- RAG follows a four-step pipeline — Indexing → Retrieval → Augmentation → Generation.
- Indexing prepares the knowledge base — documents are ingested, chunked, converted into embeddings, and stored in a vector store.
- Retrieval finds relevant information — the user’s query is used to retrieve the most relevant chunks from the indexed knowledge.
- Augmentation combines context with the query — the retrieved chunks are added to the user’s question to create a context-rich prompt.
- Generation produces the final answer — the LLM uses the augmented prompt to generate a response grounded in the retrieved information.
- By providing the model with specific context at query time, RAG minimizes hallucinations and allows models to work with private or up-to-date information without the need for constant, expensive retraining.

> **RAG makes LLM applications more useful by connecting the model to private, domain-specific, and up-to-date information without requiring constant retraining.**

## Conclusion

In this part, we explored **Retrieval-Augmented Generation (RAG)** and how it helps LLMs work with information beyond their built-in knowledge.

We started by understanding why RAG is necessary, especially for **private data, up-to-date information, and reducing hallucinations**. We also briefly looked at **fine-tuning** and **in-context learning** as related concepts.

Then, we broke RAG into its four main stages:

> **Indexing → Retrieval → Augmentation → Generation**

Indexing prepares the knowledge base by loading documents, splitting them into chunks, generating embeddings, and storing them in a vector store. Retrieval then finds the most relevant chunks for a user’s query. These chunks are combined with the query during augmentation, and finally, the LLM uses this enriched context to generate the response.

> **RAG connects an LLM with external knowledge, allowing it to generate responses based on relevant information available at query time.**

With this foundation, we can now move toward implementing a complete RAG pipeline using LangChain.

### What’s Next?

In this part, we explored **Retrieval-Augmented Generation (RAG)** and understood how it allows an LLM to work with external knowledge by retrieving relevant information at query time.

We started by understanding why RAG is necessary and then broke the complete RAG pipeline into four stages:

**Indexing → Retrieval → Augmentation → Generation**

We also saw how documents are loaded, split into chunks, converted into embeddings, stored in a vector store, retrieved based on a user query, and finally provided as context to the LLM.

But understanding the RAG architecture is only the beginning.

In **Part 15**, we will build a complete **RAG system in LangChain** by creating a **YouTube RAG Chatbot**. The project will take a YouTube URL, extract its transcript, process it through the RAG pipeline, and generate answers based on the video content.

We will bring together the concepts we have learned so far:

- Document Ingestion — Extract the transcript from a YouTube video.
- Text Splitting — Divide the transcript into manageable chunks.
- Embedding Generation — Convert the chunks into embeddings.
- Vector Store — Store the embeddings using FAISS.
- Retrieval — Retrieve the most relevant chunks for a question.
- Augmentation — Combine the retrieved context with the user’s question.
- Generation — Use an LLM to generate the final answer.

We will also turn this pipeline into a simple **Streamlit interface** where users can enter a YouTube URL and ask questions about the video.

This will take us from **understanding RAG conceptually to building a working RAG application with LangChain**.

> **Series:**Generative AI usingLangChain — Part 14 of 18

## Connect with me

**_Connect with me on_**[**_LinkedIn_**](https://www.linkedin.com/in/shubhamnagar234/)**_,_**[**_GitHub_**](https://github.com/shubhamnagar234)**_,_**[**_X (Twitter)_**](https://x.com/nagarshubham234)**_, or explore my_**[**_Portfolio_**](https://shubhamnagar234.vercel.app/)**_._**
