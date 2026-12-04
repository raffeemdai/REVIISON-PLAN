---
title: "Vector Stores in LangChain: Store, Search, and Retrieve Information — Part 12"
author: Shubham Nagar
author_url: "https://medium.com/@shubhamnagar234"
published: 2026-09-27
source: Medium
source_url: "https://medium.com/@shubhamnagar234/vector-stores-in-langchain-store-search-and-retrieve-information-part-12-435e722dcb03"
reading_time: 20 min read
---

# Vector Stores in LangChain: Store, Search, and Retrieve Information — Part 12

> Learn how vector stores work, how they differ from vector databases, and how LangChain makes similarity search and document management easier.

In the previous part, we learned how **Text Splitters** break large documents into smaller, meaningful chunks.

But creating chunks is not the end of the process.

Once we have these chunks, we need a way to **store them in a form that allows us to efficiently find relevant information later**.

This leads us to an important question:

> **If our documents are converted into numerical vectors, where do we store those vectors, and how do we retrieve the most relevant ones?**
>
> **This is where Vector Stores come in.**

A vector store is a system designed to store data represented as **numerical vectors** and retrieve vectors that are most similar to a given query. It can also manage associated metadata and support operations such as adding, reading, updating, and deleting stored data.

Vector stores are particularly useful for applications such as:

- Semantic Search
- Retrieval-Augmented Generation (RAG)
- Recommendation Systems
- Image and Multimedia Search

In this part, we’ll first understand what a vector store is and how it fits into an AI application. Then we’ll compare a **Vector Store** with a **Vector Database** before working with **Chroma** and exploring similarity search, metadata filtering, and CRUD operations.

## Overview

- _What are Vector Stores?_
- _How Vector Stores work_
- _Vector Store vs. Vector Database_
- _Vector Stores in LangChain_
- _Chroma Vector Store_
- _Key Takeaways_
- _Conclusion_
- _What’s Next?_

## What are Vector Stores?

A **Vector Store** is a system designed to **store and retrieve data represented as numerical vectors**.

When text is converted into embeddings, each piece of text is represented as a vector in a high-dimensional numerical space. A vector store keeps these vectors along with their associated information so that they can later be searched and retrieved based on similarity.

At a high level:

```
Text / Document
       ↓
Embedding Model
       ↓
Numerical Vector
       ↓
Vector Store
       ↓
Store + Search + Manage
```

This makes vector stores especially useful when we want to find information based on **meaning**, rather than only matching exact words.

When a user asks a question, the query can also be represented as a vector. The vector store can then compare the query vector with stored vectors and return the most similar results.

```
User Query
    ↓
Embedding Model
    ↓
Query Vector
    ↓
Similarity Search
    ↓
Most Similar Vectors
    ↓
Relevant Documents
```

This retrieval capability is what makes vector stores especially useful in **semantic search and RAG systems**.

### Why Do We Need Vector Stores?

Imagine that we have thousands of document chunks.

Simply storing the text is not enough if we want to answer questions such as:

> **“Which players are known for bowling?”**

We want the system to find the documents that are **semantically related** to the query, rather than relying only on exact keyword matches.

A vector store helps provide this retrieval layer:

```
Thousands of Document Chunks
              ↓
        Embeddings
              ↓
        Vector Store
              ↓
       Similarity Search
              ↓
      Most Relevant Chunks
```

These retrieved chunks can then be passed to an LLM as context in applications such as RAG.

> **Vector stores provide the storage and retrieval layer that allows embedded documents to be searched based on similarity, making them an important component of semantic search and RAG applications.**

### Key Features of Vector Stores

A vector store generally provides several important capabilities.

### 1. Storage

The vector store retains the **vectors and their associated metadata**.

Depending on the implementation, this data can be stored:

- In memory (RAM) → useful for fast lookups and temporary workloads.
- On disk (Hard Disk) → useful when data needs to persist and support larger workloads.

Conceptually:

```
Documents
    ↓
Embeddings
    ↓
Vectors + Metadata
    ↓
Vector Store
```

### 2. Similarity Search

One of the most important capabilities of a vector store is **similarity search**.

When a user provides a query, the query can also be converted into a vector. The vector store then searches for vectors that are most similar to the query vector.

```
User Query
    ↓
Embedding Model
    ↓
Query Vector
    ↓
Similarity Search
    ↓
Most Similar Vectors
    ↓
Relevant Documents
```

This allows applications to retrieve information that is **semantically similar** to the query.

### 3. Indexing

Searching through a large number of high-dimensional vectors one by one can be expensive.

Vector stores therefore use **indexing techniques** that help make similarity searches faster.

For example, indexing can support **approximate nearest-neighbor (ANN)** lookups, allowing the system to efficiently find vectors that are close to the query vector without exhaustively comparing it with every stored vector.

The basic idea is:

```
Large Collection of Vectors
          ↓
       Indexing
          ↓
   Faster Search
          ↓
Similar / Relevant Vectors
```

### 4. CRUD Operations

Vector stores can also provide **CRUD operations** for managing stored data throughout its lifecycle.

CRUD stands for:

- Create → Add new vectors or documents.
- Read → Retrieve stored vectors or documents.
- Update → Modify existing entries.
- Delete → Remove outdated or unwanted entries.

This allows the vector store to act not only as a search system, but also as a place where vector data can be managed over time.

### Use Cases of Vector Stores

Vector stores are useful in several AI applications.

- Semantic Search → Find information based on meaning rather than exact keyword matches.
- Retrieval-Augmented Generation (RAG) → Retrieve relevant document chunks and provide them to an LLM as context.
- Recommender Systems → Find items that are similar to a user’s interests or previously selected items.
- Image/Multimedia Search → Search for visually or semantically similar images and other multimedia content.

The overall idea is:

```
                    Vector Store
                         │
        ┌────────────────┼────────────────┐
        ↓                ↓                ↓
 Semantic Search        RAG       Recommender Systems
                                          │
                                          ↓
                                  Image / Multimedia
                                      Search
```

> **A vector store provides the foundation for storing, searching, and managing vector representations of data. Its similarity search capability makes it especially useful for finding relevant information based on semantic meaning.**

## How Vector Stores Work

Now that we understand what a Vector Store is, let’s look at **how it actually works**.

The basic idea is straightforward:

> **Documents are converted into embeddings, stored as vectors, and later searched using the vector representation of a user’s query.**

A typical vector-store workflow looks like this:

```
Document
   ↓
Text Splitting
   ↓
Document Chunks
   ↓
Embedding Model
   ↓
Vector Embeddings
   ↓
Vector Store
```

When a user asks a question, the process works in the opposite direction:

```
User Query
   ↓
Embedding Model
   ↓
Query Vector
   ↓
Similarity Search
   ↓
Relevant Vectors
   ↓
Original Documents / Chunks
```

This creates two important stages: **storing the information** and **retrieving the information**.

### 1. Store the Documents

Suppose we have a collection of documents.

The first step is to divide large documents into smaller chunks using a text splitter, as we learned in Part 11.

```
Large Document
      ↓
Text Splitter
      ↓
Chunk 1
Chunk 2
Chunk 3
Chunk 4
```

Each chunk can then be passed to an **embedding model**.

### 2. Convert Chunks into Embeddings

An embedding model converts each text chunk into a numerical vector.

For example:

```
"Generative AI can create text and images."
                    ↓
             Embedding Model
                    ↓
        [0.21, -0.45, 0.78, ...]
```

The resulting vector represents the semantic information contained in the text.

The vector store can then store the vector together with the original content and metadata.

```
Vector Store
│
├── Vector
│   └── [0.21, -0.45, 0.78, ...]
│
├── Document
│   └── "Generative AI can create..."
│
└── Metadata
    └── source, author, timestamp, ...
```

### 3. Store the Vectors

The generated embeddings are stored inside the vector store.

If we have many document chunks, the vector store may contain many vectors:

```
Vector Store

Vector 1 → Document Chunk 1
Vector 2 → Document Chunk 2
Vector 3 → Document Chunk 3
Vector 4 → Document Chunk 4
        ...
Vector N → Document Chunk N
```

The vector store can also maintain metadata associated with each document, which can later be used for filtering.

### 4. Convert the User Query into a Vector

When a user asks a question, the query is passed through the **same embedding space** used for the stored documents.

For example:

```
User Query
    ↓
"What can Generative AI create?"
    ↓
Embedding Model
    ↓
Query Vector
```

The query is now represented numerically and can be compared with the vectors stored in the vector store.

### 5. Perform Similarity Search

The vector store compares the **query vector** with the stored vectors and identifies the vectors that are most similar.

Conceptually:

```
                Query Vector
                     ↓
              Similarity Search
                     ↓
        ┌────────────┼────────────┐
        ↓            ↓            ↓
     Vector 3      Vector 1      Vector 7
     Similar       Similar       Less Similar
```

The most similar vectors correspond to the document chunks that are most relevant to the user’s query.

This is the foundation of **semantic search**.

### 6. Retrieve the Relevant Documents

Once the most similar vectors are identified, the vector store returns their associated documents or chunks.

The complete retrieval process becomes:

```
User Query
    ↓
Embedding Model
    ↓
Query Vector
    ↓
Similarity Search
    ↓
Top Relevant Vectors
    ↓
Associated Documents
    ↓
Relevant Context
```

For a RAG application, this retrieved context can then be provided to an LLM to generate a grounded response.

### Complete Vector Store Workflow

We can now combine both the **storage** and **retrieval** sides:

```
              DOCUMENT INGESTION
                     │
                     ↓
              Original Documents
                     │
                     ↓
                Text Splitting
                     │
                     ↓
               Document Chunks
                     │
                     ↓
               Embedding Model
                     │
                     ↓
              Vector Embeddings
                     │
                     ↓
                Vector Store
                     │
                     │
                     │
              QUERY PROCESSING
                     │
                     ↓
                 User Query
                     │
                     ↓
               Embedding Model
                     │
                     ↓
                Query Vector
                     │
                     ↓
              Similarity Search
                     │
                     ↓
             Relevant Documents
                     │
                     ↓
               LLM / Application
```

This workflow is an important building block of RAG systems. The broader RAG pipeline described in the project materials follows the same progression: documents are loaded and split, chunks are converted into embeddings, embeddings are stored in a vector database, and a user’s query is embedded and used for semantic search to retrieve relevant chunks.

> **A Vector Store works by converting document chunks and user queries into vectors, storing the document vectors, and using similarity search to retrieve the chunks that are most relevant to the query.**

Next, we’ll look at **Vector Store vs. Vector Database** and understand what additional capabilities a full vector database provides.

## Vector Store vs. Vector Database

The terms **Vector Store** and **Vector Database** are often used interchangeably, but there is an important distinction between them.

Both can store and retrieve vector embeddings using similarity search. The main difference is the **level of database capabilities** they provide.

A Vector Store is generally focused on **vector storage and similarity search**, while a Vector Database provides those capabilities along with additional features needed for larger and more production-oriented systems.

Let’s understand the difference.

### Vector Store

A **Vector Store** typically refers to a lightweight library or service that focuses on storing **vector embeddings** and performing **similarity searches**.

Its primary responsibility is simple:

```
Store Vectors
     ↓
Search Similar Vectors
     ↓
Retrieve Relevant Data
```

For example, a Vector Store may contain:

```
Vector 1 → Document Chunk 1
Vector 2 → Document Chunk 2
Vector 3 → Document Chunk 3
Vector 4 → Document Chunk 4
```

When a query arrives, it can compare the query vector against these stored vectors and return the most similar ones.

A Vector Store may not provide many traditional database features such as transactions, advanced query languages, or role-based access control.

This makes Vector Stores particularly useful for:

- Prototyping
- Local development
- Small-scale applications
- Experimenting with semantic search and RAG

One example is **FAISS**, where developers can store vectors and perform similarity searches, while handling persistence and scaling separately.

![A Vector Store primarily focuses on storing vectors and retrieving similar vectors.](https://miro.medium.com/v2/1*p6wxnGCaVF47qX8VuwqWnQ.png)

_A Vector Store primarily focuses on storing vectors and retrieving similar vectors._

### Vector Database

A **Vector Database** is a full-fledged database system specifically designed to **store and query vector embeddings**.

It provides the core capabilities of a Vector Store while adding additional database-oriented features.

Conceptually:

```
Vector Database
       │
       ├── Vector Store
       │      ├── Storage
       │      └── Retrieval
       │
       └── Database Features
              ├── Distributed Architecture
              ├── Persistence
              ├── Metadata Handling
              ├── Backup & Restore
              ├── Concurrency
              └── Authentication / Authorization
```

These additional capabilities become important when the application needs to operate with **large datasets, multiple users, distributed infrastructure, and production workloads**.

Common examples include:

- Milvus
- Qdrant
- Weaviate
- Pinecone

![A Vector Database combines vector storage and retrieval with additional database capabilities such as persistence, scaling, metadata handling, and security.](https://miro.medium.com/v2/1*IcCVBVxPttdQpL-QYe1Kkg.png)

_A Vector Database combines vector storage and retrieval with additional database capabilities such as persistence, scaling, metadata handling, and security._

### What Does a Vector Database Add?

The easiest way to understand the difference is to look at the additional capabilities a Vector Database provides.

### 1. Distributed Architecture

A Vector Database can distribute data and workloads across multiple machines.

This makes it possible to scale horizontally as the amount of data and number of queries increase.

```
                Vector Database
                       │
          ┌────────────┼────────────┐
          ↓            ↓            ↓
       Node 1        Node 2        Node 3
       Vectors       Vectors       Vectors
```

This is particularly useful for production systems with large datasets.

### 2. Durability and Persistence

A production database needs to ensure that stored data survives beyond the lifetime of a single process.

Vector databases can provide capabilities such as:

- Persistent storage
- Replication
- Backup and restore

This makes them more suitable for systems where losing the stored embeddings is not acceptable.

### 3. Metadata Handling

Vectors are often associated with additional information called **metadata**.

For example:

```
Vector
   ↓
Document Chunk

Metadata:
- source = "machine_learning.pdf"
- page = 12
- author = "John"
- timestamp = "2026-09-12"
```

Vector databases can support metadata filtering alongside vector similarity search.

For example:

```
Find the most similar documents
        +
Only where source = "machine_learning.pdf"
```

This can make retrieval more precise.

### 4. Transactions and Consistency

Depending on the specific vector database, additional database guarantees may be available, including **ACID or near-ACID behavior**.

These capabilities become important when vector data is being updated by multiple operations or users.

### 5. Authentication and Authorization

Production systems often need to control **who can access the database and what they are allowed to do**.

Vector databases may therefore provide features for:

- Authentication
- Authorization
- Access control
- Security

### Vector Store vs. Vector Database: The Big Picture

The relationship can be understood like this:

```
Vector Store
     │
     ├── Store Embeddings
     └── Similarity Search

Vector Database
     │
     ├── Vector Store Capabilities
     │      ├── Store Embeddings
     │      └── Similarity Search
     │
     └── Additional Database Capabilities
            ├── Scaling
            ├── Persistence
            ├── Metadata
            ├── Backup / Restore
            ├── Security
            └── Distributed Architecture
```

So, a useful way to remember the relationship is:

> **A Vector Database is effectively a Vector Store with additional database features for scaling, durability, metadata management, security, and production workloads.**

Vector Stores are generally lightweight and focused on vector storage and similarity search, while Vector Databases add capabilities such as distributed architecture, persistence, metadata handling, security, and production-scale operation.

### When Should You Use Which?

A simple rule of thumb is:

**Use a Vector Store when:**

- You are prototyping an AI application.
- You are experimenting locally with embeddings and similarity search.
- Your dataset is relatively small.
- You do not need advanced database features.

**Use a Vector Database when:**

- You are building a production application.
- Your dataset is large.
- You need distributed scaling.
- You need persistence and backups.
- You need metadata filtering.
- You need authentication and access control.
- Multiple users or services need to access the system.

> **The core difference is not vector search itself. Both can provide vector storage and similarity search. The difference is the additional database infrastructure and operational capabilities provided by a Vector Database.**

Now that we understand the difference between a **Vector Store** and a **Vector Database**, let’s see how **LangChain provides a common interface for working with different vector stores**.

## Vector Stores in LangChain

LangChain provides integrations with multiple vector stores, so you don’t have to build a different retrieval workflow for every vector storage technology.

Some commonly supported options include:

- FAISS
- Pinecone
- Chroma
- Qdrant
- Weaviate

This gives you flexibility to choose a vector store based on your application’s **scale, features, and deployment requirements**.

### A Common Interface

One of the main advantages of using vector stores through LangChain is that many of them expose a similar interface.

For example, common operations include:

```
from_documents(...) or from_texts(...)
add_documents(...) or add_texts(...)
similarity_search(query, k=...)
```

These operations represent three common stages:

```
Create / Initialize
        ↓
from_documents(...)
or
from_texts(...)

        ↓

Add Data
        ↓
add_documents(...)
or
add_texts(...)

        ↓

Search
        ↓
similarity_search(query, k=...)
```

This common interface means that the overall application logic can remain similar even when the underlying vector store changes.

For example, you might initially experiment with **FAISS** locally and later move to a production-oriented vector database such as **Pinecone**. The exact initialization and configuration will differ, but the core operations — adding documents and performing similarity searches — follow the same general pattern.

### Metadata Handling

Vector stores can also associate **metadata** with documents.

For example:

```
Document Chunk
      ↓
Embedding
      +
Metadata
 ├── author
 ├── timestamp
 └── source
```

This metadata can later be used during retrieval, including filter-based retrieval where supported by the particular vector store.

So the overall idea is:

```
Documents
    ↓
Embeddings
    ↓
Vector Store
    ├── Store Vectors
    ├── Store Metadata
    └── Similarity Search
```

> **LangChain provides a common interface for working with different vector stores, making it easier to store embeddings, attach metadata, and perform similarity searches without completely changing the application’s retrieval logic.**

Next, we’ll look at a specific vector store implementation in LangChain: **Chroma Vector Store**.

## Chroma Vector Store

**Chroma** is a lightweight, open-source vector database that is especially friendly for **local development** and **small-to-medium-scale production applications**.

It can store document embeddings along with their metadata and provides operations for **adding, retrieving, searching, updating, and deleting documents**.

### Chroma Tenancy and Database Hierarchy

Chroma organizes stored data through a hierarchy of **tenants, databases, collections, and documents**.

At a high level, the relationship can be understood as:

```
Tenant
   ↓
Database
   ↓
Collection
   ↓
Documents
```

A **collection** is where related documents and their associated vector data are grouped together.

![Diagram showing a Chroma tenant containing multiple databases, each database containing collections, and each collection containing documents.](https://miro.medium.com/v2/1*_N4hHEWjmUWEQy2bSZFdbQ.png)

_Chroma’s tenancy and database hierarchy, showing how documents are organized within collections and databases._

In this section, we’ll use Chroma with LangChain to see how these operations work in practice.

### How Chroma Works with LangChain

The basic workflow looks like this:

```sql
Documents
    ↓
Embedding Model
    ↓
Vector Embeddings
    ↓
Chroma Vector Store
    ↓
┌───────────────┬─────────────────┐
│               │                 │
Storage     Similarity Search   Metadata
│               │                 │
↓               ↓                 ↓
Add          Retrieve         Filter
Update       Relevant Docs
Delete
```

Chroma stores the documents together with their embeddings and metadata, allowing us to search the stored information later.

### Example: Using Chroma with LangChain

In the project, we create several `Document` objects containing information about IPL players. Each document also has metadata describing the player's team.

```python
from langchain_google_genai import GoogleGenerativeAIEmbeddings
from langchain_chroma import Chroma
from langchain_core.documents import Document
from dotenv import load_dotenv

load_dotenv()

# Create LangChain documents for IPL players
doc1 = Document(
    page_content="Virat Kohli is one of the most successful and consistent batsmen in IPL history. Known for his aggressive batting style and fitness, he has led the Royal Challengers Bangalore in multiple seasons.",
    metadata={"team": "Royal Challengers Bangalore"}
)

doc2 = Document(
    page_content="Rohit Sharma is the most successful captain in IPL history, leading Mumbai Indians to five titles. He's known for his calm demeanor and ability to play big innings under pressure.",
    metadata={"team": "Mumbai Indians"}
)

doc3 = Document(
    page_content="MS Dhoni, famously known as Captain Cool, has led Chennai Super Kings to multiple IPL titles. His finishing skills, wicketkeeping, and leadership are legendary.",
    metadata={"team": "Chennai Super Kings"}
)

doc4 = Document(
    page_content="Jasprit Bumrah is considered one of the best fast bowlers in T20 cricket. Playing for Mumbai Indians, he is known for his yorkers and death-over expertise.",
    metadata={"team": "Mumbai Indians"}
)

doc5 = Document(
    page_content="Ravindra Jadeja is a dynamic all-rounder who contributes with both bat and ball. Representing Chennai Super Kings, his quick fielding and match-winning performances make him a key player.",
    metadata={"team": "Chennai Super Kings"}
)

docs = [doc1, doc2, doc3, doc4, doc5]

# Gemini Embeddings
embeddings = GoogleGenerativeAIEmbeddings(
    model="models/text-embedding-004"
)

# Chroma Vector Store
vector_store = Chroma(
    embedding_function=embeddings,
    persist_directory="my_chroma_db",
    collection_name="sample",
)

# Add Documents
vector_store.add_documents(docs)

# View Documents
print(vector_store.get(include=["documents", "metadatas"]))

# Similarity Search
results = vector_store.similarity_search(
    query="Who among these are a bowler?",
    k=2
)

print("\nSimilarity Search:")
for doc in results:
    print(doc.page_content)

# Similarity Search With Score
results = vector_store.similarity_search_with_score(
    query="Who among these are a bowler?",
    k=2
)

print("\nSimilarity Search With Score:")
for doc, score in results:
    print(score, doc.page_content)

# Metadata Filtering
results = vector_store.similarity_search_with_score(
    query="",
    filter={"team": "Chennai Super Kings"}
)

print("\nMetadata Filter:")
for doc, score in results:
    print(score, doc.page_content)

# Update Document
updated_doc1 = Document(
    page_content="Virat Kohli, the former captain of Royal Challengers Bangalore (RCB), is renowned for his aggressive leadership and consistent batting performances. He holds the record for the most runs in IPL history.",
    metadata={"team": "Royal Challengers Bangalore"}
)

# Replace with actual ID from vector_store.get()
vector_store.update_document(
    document_id="YOUR_DOCUMENT_ID",
    document=updated_doc1
)

# View Updated Documents
print(vector_store.get(include=["documents", "metadatas"]))

# Delete Document
vector_store.delete(ids=["YOUR_DOCUMENT_ID"])

# View Remaining Documents
print(vector_store.get(include=["documents", "metadatas"]))
```

The example follows the project’s Chroma implementation: documents are created with metadata, Gemini embeddings are configured, a persistent Chroma store is initialized, and then documents are added and queried.

### Understanding the Code

Let’s break the implementation into the important parts.

### 1. Create Documents

We first create LangChain `Document` objects:

```
doc1 = Document(
    page_content="Virat Kohli is one of the most successful and consistent batsmen in IPL history...",
    metadata={"team": "Royal Challengers Bangalore"}
)
```

Each document contains two important pieces of information:

- **page_content** → the actual text.
- **metadata** → additional information associated with that text.

In this example, the metadata contains the player’s team.

We then collect all five documents into a list:

```
docs = [doc1, doc2, doc3, doc4, doc5]
```

### 2. Initialize the Embedding Model

Next, we create the embedding model:

```
embeddings = GoogleGenerativeAIEmbeddings(
    model="models/text-embedding-004"
)
```

The embedding model converts the document text into numerical vectors that Chroma can store and search.

### 3. Create the Chroma Vector Store

Now we initialize Chroma:

```
vector_store = Chroma(
    embedding_function=embeddings,
    persist_directory="my_chroma_db",
    collection_name="sample",
)
```

Here:

- **embedding_function=embeddings** → tells Chroma which embedding model should be used to create vectors.
- **persist_directory="my_chroma_db"** → specifies the directory where the Chroma data is persisted.
- **collection_name="sample"** → defines the Chroma collection used to store the documents.

The important idea is that Chroma connects the **documents**, **embeddings**, and **storage** together.

### 4. Add Documents

The documents are added using:

```
vector_store.add_documents(docs)
```

Chroma processes the documents using the configured embedding function and stores the resulting information in the vector store.

Conceptually:

```
Documents
    ↓
Embedding Function
    ↓
Vectors
    +
Metadata
    ↓
Chroma
```

### Similarity Search

Once the documents are stored, we can search them based on meaning.

```
results = vector_store.similarity_search(
    query="Who among these are a bowler?",
    k=2
)
```

Here:

- **query** → the user's search question.
- **k=2** → asks Chroma to return the two most relevant results.

The query is converted into a vector and compared against the stored vectors.

```
Query
   ↓
Embedding Model
   ↓
Query Vector
   ↓
Chroma Similarity Search
   ↓
Top 2 Relevant Documents
```

The project then prints the retrieved document content:

```python
for doc in results:
    print(doc.page_content)
```

The exact ranking depends on the embeddings and vector-search implementation.

### Similarity Search with Score

Chroma can also return a similarity-search result together with its score:

```
results = vector_store.similarity_search_with_score(
    query="Who among these are a bowler?",
    k=2
)
```

We can then access both the document and its score:

```python
for doc, score in results:
    print(score, doc.page_content)
```

This allows us to inspect not only **which documents were retrieved**, but also the associated search score.

### Metadata Filtering

Vector stores can also use metadata during retrieval.

For example, we can filter the documents by team:

```
results = vector_store.similarity_search_with_score(
    query="",
    filter={"team": "Chennai Super Kings"}
)
```

The filter:

```
filter={"team": "Chennai Super Kings"}
```

restricts the results to documents whose metadata contains that team value.

The project then prints the matching documents:

```python
for doc, score in results:
    print(score, doc.page_content)
```

This demonstrates how **metadata filtering** can be combined with vector-store retrieval.

### Updating a Document

Chroma can also update an existing document.

First, we create the updated `Document`:

```
updated_doc1 = Document(
    page_content="Virat Kohli, the former captain of Royal Challengers Bangalore (RCB), is renowned for his aggressive leadership and consistent batting performances. He holds the record for the most runs in IPL history.",
    metadata={"team": "Royal Challengers Bangalore"}
)
```

Then we update the existing document:

```
vector_store.update_document(
    document_id="YOUR_DOCUMENT_ID",
    document=updated_doc1
)
```

The project notes that the placeholder should be replaced with the actual document ID obtained from the vector store.

### Deleting a Document

Finally, we can remove a document:

```
vector_store.delete(ids=["YOUR_DOCUMENT_ID"])
```

After deletion, we can check the remaining documents:

```python
print(vector_store.get(include=["documents", "metadatas"]))
```

This demonstrates the lifecycle of vector-store data:

```
Create
  ↓
Store
  ↓
Search
  ↓
Update
  ↓
Delete
```

The project implementation demonstrates this complete lifecycle using Chroma.

### Output

The program produces several types of output:

```
Stored Documents
        ↓
Similarity Search Results
        ↓
Similarity Search + Scores
        ↓
Metadata Filter Results
        ↓
Updated Documents
        ↓
Remaining Documents
```

For the similarity search:

```
Similarity Search:

<retrieved document 1>
<retrieved document 2>
```

For similarity search with scores:

```
Similarity Search With Score:

<score> <document 1>
<score> <document 2>
```

The exact score values and retrieval order depend on the embedding model and vector-search behavior.

### How the Code Executes

Let’s follow the complete execution step by step.

**1. Create the documents**

Five IPL player documents are created with their corresponding team metadata.

**2. Create embeddings**

The configured Gemini embedding model converts the document content into vector representations.

**3. Initialize Chroma**

Chroma creates or opens the `sample` collection using the configured persistent directory.

**4. Add documents**

```
vector_store.add_documents(docs)
```

The documents and their vector representations are stored.

**5. Perform similarity search**

```
vector_store.similarity_search(
    query="Who among these are a bowler?",
    k=2
)
```

The query is converted into a vector and compared with the stored vectors.

**6. Retrieve results with scores**

```
vector_store.similarity_search_with_score(...)
```

This returns the matching documents together with their search scores.

**7. Apply metadata filtering**

```
filter={"team": "Chennai Super Kings"}
```

Only documents matching the specified metadata are considered.

**8. Update a document**

The existing document is replaced with updated content.

**9. Delete a document**

The specified document ID is removed from the vector store.

### Complete Flow

The complete Chroma workflow can be represented as:

```sql
                  IPL Documents
                        ↓
                Document Objects
                        ↓
                Embedding Model
                        ↓
                 Vector Embeddings
                        ↓
                  Chroma Store
                        │
        ┌───────────────┼────────────────┐
        ↓               ↓                ↓
     Storage       Similarity Search   Metadata
        │               │                │
        ↓               ↓                ↓
      Add          Query Vector        Filter
      Update            ↓
      Delete       Relevant Docs
                        │
                        ↓
                  Retrieved Results
```

And the document lifecycle is:

```sql
Create Documents
       ↓
Add to Chroma
       ↓
Similarity Search
       ↓
Metadata Filtering
       ↓
Update Documents
       ↓
Delete Documents
```

> **Chroma provides a simple way to store documents with embeddings and metadata, perform similarity searches, filter results, and manage documents throughout their lifecycle.**

Next, we’ll look at another important vector store option and compare how its approach differs from Chroma.

## Key Takeaways

- Vector Stores are designed to store and retrieve data represented as numerical vectors, making them useful for semantic search and AI applications.
- Similarity Search allows us to find documents that are semantically similar to a user’s query.
- Vector Stores vs. Vector Databases differ mainly in their capabilities: vector databases add features such as persistence, scaling, metadata handling, security, and distributed architecture.
- LangChain provides integrations with multiple vector stores and a common interface for operations such as adding documents and performing similarity searches.
- Chroma is a lightweight, open-source vector database that is well suited for local development and small-to-medium-scale applications.
- Embeddings convert documents and queries into numerical vectors that can be stored and compared inside a vector store.
- Metadata can be stored alongside documents and used for filtering during retrieval.
- Common Vector Store Operations include creating, adding, searching, filtering, updating, and deleting documents.
- Vector Stores are an important building block of RAG systems, where relevant document chunks are retrieved and provided to an LLM as context.

> **Vector Stores connect embeddings with retrieval: they store vector representations of information and make it possible to efficiently find the most relevant content for a query.**

## Conclusion

Vector Stores are an important part of modern AI applications because they provide a way to **store, search, and retrieve information using vector representations**.

In this part, we started by understanding what a Vector Store is and how it works. We then looked at the difference between a lightweight **Vector Store** and a more production-oriented **Vector Database**.

With LangChain, we can work with different vector stores through a common interface. We explored **Chroma** as an example and saw how documents can be embedded, stored, searched, filtered using metadata, updated, and deleted.

The overall journey can be summarized as:

```
Documents
    ↓
Text Splitting
    ↓
Embeddings
    ↓
Vector Store
    ↓
Similarity Search
    ↓
Relevant Documents
    ↓
LLM / Application
```

This is also one of the core foundations of **Retrieval-Augmented Generation (RAG)**.

> **Vector Stores turn unstructured information into searchable vector representations, making it possible for AI applications to retrieve relevant information based on meaning rather than exact keyword matches.**

In the next part, we’ll build on this foundation and explore **Retrievers in LangChain**, focusing on how retrieved documents can be used to provide relevant context to an AI application.

### What’s Next?

In this part, we explored how **Vector Stores** allow us to store document embeddings and perform semantic search over our data. We also saw how a vector store can be converted into a **Retriever**, allowing us to fetch the most relevant documents for a user’s query.

But retrieving documents is not just about finding the most similar pieces of information.

Different applications may need **different retrieval strategies**. Sometimes we want information from an external source such as Wikipedia. Sometimes we want diverse results instead of highly similar ones. In other cases, a single query may not capture all possible ways the information is expressed, or retrieved documents may contain a lot of irrelevant content.

This is where **Retrievers in LangChain** come in.

In **Part 13**, we will explore **Retrievers in LangChain** and understand how retrievers fetch relevant documents in response to a user’s query. We’ll also see how different retrievers can use different data sources and search strategies.

We will cover:

- Wikipedia Retriever — Retrieve relevant articles and content from Wikipedia.
- Vector Store Retriever — Retrieve documents from vector stores using semantic similarity and embeddings.
- Maximum Marginal Relevance (MMR) — Retrieve relevant results while reducing redundancy and increasing diversity.
- Multi-Query Retriever — Use an LLM to generate multiple versions of a query and combine the retrieved results.
- Contextual Compression Retriever — Retrieve documents and then keep only the portions that are relevant to the user’s query.
- More Retrievers — Get an overview of retrievers such as BM25Retriever, ParentDocumentRetriever, TimeWeightedVectorRetriever, SelfQueryRetriever, EnsembleRetriever, and MultiVectorRetriever.

We’ll also understand an important idea:

> **A Vector Store gives us a place to search, while a Retriever defines how relevant documents are selected and returned.**

This will take us one step further in our RAG journey, where the pipeline moves from **loading documents → splitting them into chunks → creating embeddings → storing them in a vector store → retrieving relevant context** for an LLM.

> **Series:**Generative AI usingLangChain — Part 12 of 18

## Connect with me

**_Connect with me on_**[**_LinkedIn_**](https://www.linkedin.com/in/shubhamnagar234/)**_,_**[**_GitHub_**](https://github.com/shubhamnagar234)**_,_**[**_X (Twitter)_**](https://x.com/nagarshubham234)**_, or explore my_**[**_Portfolio_**](https://shubhamnagar234.vercel.app/)**_._**
