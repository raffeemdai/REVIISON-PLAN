---
title: "Building a RAG System in LangChain: YouTube RAG Chatbot — Part 15"
author: Shubham Nagar
author_url: "https://medium.com/@shubhamnagar234"
published: 2026-09-30
source: Medium
source_url: "https://medium.com/@shubhamnagar234/building-a-rag-system-in-langchain-youtube-rag-chatbot-part-15-e64d0fbddb60"
reading_time: 19 min read
---

# Building a RAG System in LangChain: YouTube RAG Chatbot — Part 15

> A practical guide to building a complete Retrieval-Augmented Generation (RAG) system in LangChain using YouTube transcripts, FAISS, embeddings, and an LLM.

In the previous part, we explored **Retrieval-Augmented Generation (RAG)** and understood its complete pipeline:

> **Indexing → Retrieval → Augmentation → Generation**

We saw how documents are loaded, split into chunks, converted into embeddings, stored in a vector store, retrieved based on a query, and finally provided as context to an LLM.

But understanding the RAG pipeline conceptually is not enough.

> **How do we actually build a working RAG application using LangChain?**

In this part, we will build a **YouTube RAG Chatbot** that allows users to provide a YouTube video URL and ask questions about its content.

The application will:

- Extract the YouTube transcript
- Split the transcript into smaller chunks
- Generate embeddings
- Store the chunks in a FAISS vector store
- Retrieve the most relevant chunks for a question
- Combine the retrieved context with the question
- Use an LLM to generate the final answer

We will also build a simple **Streamlit interface** for interacting with the application.

By the end of this part, we will have a complete RAG pipeline implemented in LangChain.

## Overview

- _YouTube RAG Chatbot_
- _RAG Complete Flow_
- _Project Setup_
- _YouTube Transcript Extraction_
- _Text Splitting_
- _Embedding Generation_
- _Vector Store_
- _Retrieval_
- _Augmentation_
- _Building the Final RAG Chain_
- _Streamlit Application_
- _Complete RAG Flow_
- _Key Takeaways_
- _Conclusion_
- _What’s Next?_

## YouTube RAG Chatbot

Now that we understand the complete RAG pipeline, let’s apply it to a practical example: a **YouTube RAG Chatbot**.

The idea is simple:

> **Give the application a YouTube video URL, extract its transcript, and ask questions about the video.**

The transcript becomes our knowledge source, which is then processed through the RAG pipeline.

The overall flow is:

```
YouTube Video
      ↓
   Transcript
      ↓
 Text Splitting
      ↓
 Embeddings
      ↓
  FAISS Vector Store
      ↓
    Retrieval
      ↓
 Relevant Context + Question
      ↓
      Prompt
      ↓
       LLM
      ↓
    Answer
```

![High-level flow of a YouTube RAG chatbot, from transcript extraction to generating an answer with an LLM.](https://miro.medium.com/v2/1*58aFmtxGp7xyPn-uEhuHZg.png)

_High-level flow of a YouTube RAG chatbot, from transcript extraction to generating an answer with an LLM._

In our implementation, the RAG pipeline processes the transcript, creates chunks and embeddings, stores them in **FAISS**, retrieves relevant chunks for the user’s question, and passes the resulting context to the LLM.

The application will provide a simple interface where the user enters a **YouTube URL** and a **question**, and the system returns an answer based on the video’s transcript.

Now let’s start building the system step by step.

## RAG Complete Flow

Before building the application, let’s connect all the individual steps we learned about in the previous part into one complete **RAG workflow**.

The complete flow can be summarized as:

```
Source Document
      ↓
Document Loader
      ↓
Text Splitter
      ↓
Document Chunks
      ↓
Embedding Model
      ↓
Vector Store
      ↓
      ───────────────
        User Query
             ↓
         Retriever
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

The first part of the pipeline prepares the knowledge base. The documents are loaded, split into chunks, converted into embeddings, and stored in a vector store.

When the user asks a question, the **Retriever** searches the vector store and returns the most relevant chunks. These chunks are then combined with the user’s question to create the final prompt for the LLM.

This is the complete RAG flow that we will implement in our YouTube RAG chatbot. The project also includes this complete RAG flow before introducing the YouTube chatbot.

![Diagram showing documents passing through a document loader, text splitter, embedding model, and vector store, followed by query retrieval, context augmentation, prompt creation, LLM processing, and response generation.](https://miro.medium.com/v2/1*pJx-GLrBqpKZMsfvDEGcpA.png)

_Complete RAG pipeline showing document processing, retrieval, context augmentation, and LLM generation._

## Project Setup

Now that we understand the complete RAG flow, let’s start building a practical **YouTube RAG Chatbot using LangChain**.

The goal of this project is to take a YouTube video’s transcript, process it through the RAG pipeline, and use the resulting context to answer questions about the video.

Our project will follow the same overall architecture we just learned:

```
YouTube Video
      ↓
Transcript
      ↓
Text Splitting
      ↓
Embeddings
      ↓
Vector Store
      ↓
Retriever
      ↓
Relevant Context
      ↓
Prompt
      ↓
LLM
      ↓
Answer
```

### What We Will Build

Instead of sending the entire transcript to the LLM, we will:

- Load the YouTube transcript.
- Split the transcript into smaller chunks.
- Generate embeddings for those chunks.
- Store the embeddings in a vector store.
- Retrieve the most relevant chunks for a user’s question.
- Augment the question with the retrieved context.
- Generate an answer using an LLM.

This gives us a practical implementation of the four-stage RAG pipeline: **Indexing → Retrieval → Augmentation → Generation**.

Before writing the actual RAG pipeline, we first need to prepare the project environment and install the required dependencies.

## YouTube Transcript Extraction

The first step in building our YouTube RAG chatbot is to obtain the **transcript of the YouTube video**.

The transcript will become the **source document** for our RAG pipeline. Once we have it, we can split it into smaller chunks, generate embeddings, and store those chunks for retrieval.

The basic flow is:

```
YouTube Video
      ↓
YouTube Transcript
      ↓
Document
      ↓
Text Splitting
      ↓
Embeddings
      ↓
Vector Store
```

In this project, the **YouTube transcript** acts as the knowledge source that will later be used to answer questions about the video.

Once the transcript is available, the next step is to **split it into smaller chunks** so that it can be processed effectively by the embedding model.

## Text Splitting

After extracting the YouTube transcript, the next step is to **split the transcript into smaller chunks**.

A YouTube transcript can contain a large amount of text. Instead of passing the entire transcript to the embedding model and later to the LLM, we divide it into smaller, manageable pieces.

```
YouTube Transcript
        ↓
   Text Splitter
        ↓
   ┌──────┬──────┬──────┐
   ↓      ↓      ↓      ↓
 Chunk 1 Chunk 2 Chunk 3 ...
```

This is the **Text Chunking** stage of the RAG indexing pipeline. Smaller chunks can be embedded individually and later retrieved based on their semantic relevance to a user’s question.

For our RAG system, we can use a LangChain text splitter such as:

```python
from langchain_text_splitters import RecursiveCharacterTextSplitter

text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000,
    chunk_overlap=200,
)

chunks = text_splitter.split_documents(docs)
```

Here:

- **chunk_size** controls the approximate size of each chunk.
- **chunk_overlap** keeps some content from the previous chunk in the next chunk, helping preserve context between chunks.
- **split_documents()** applies the splitter to our loaded Document objects.

The resulting chunks are then ready for the next stage: **Embedding Generation**.

## Embedding Generation

Once the YouTube transcript has been split into smaller chunks, the next step is to **convert those chunks into embeddings**.

An embedding is a numerical representation of text that captures its semantic meaning. These vectors allow our RAG system to compare the meaning of a user’s question with the meaning of the stored transcript chunks.

The flow is:

```
Document Chunks
      ↓
Embedding Model
      ↓
Numerical Vectors
      ↓
Vector Store
```

For example, two chunks discussing similar concepts can produce vectors that are close to each other in the embedding space. This makes it possible to perform **semantic search** later during the retrieval stage.

In our implementation, we use Google’s embedding model:

```python
from langchain_google_genai import GoogleGenerativeAIEmbeddings

# Initialize Gemini Embedding Model
embedding_model = GoogleGenerativeAIEmbeddings(
    model="models/text-embedding-001"
)
```

The embedding model will be used to convert each document chunk into a vector representation.

Later, when a user asks a question, the same embedding model can convert that question into a vector. The retriever can then compare the query vector with the stored chunk vectors and find the most relevant chunks.

```
Transcript Chunks
      ↓
Embedding Model
      ↓
Chunk Vectors
      ↓
FAISS Vector Store

User Question
      ↓
Embedding Model
      ↓
Query Vector
      ↓
Similarity Search
      ↓
Relevant Chunks
```

This is an important step because the RAG system does not retrieve information by simply matching exact words. Instead, embeddings allow it to perform **semantic similarity-based retrieval**.

Once the chunks have been converted into embeddings, we need somewhere to **store those vectors and search them efficiently**.

That brings us to the next step: **Vector Store**.

## Vector Store

After generating embeddings for our transcript chunks, we need a place to **store those vectors** so that we can efficiently search them later.

This is where a **Vector Store** comes in.

A vector store stores the embedding vectors along with the corresponding document content and allows us to perform similarity searches. In our YouTube RAG chatbot, we use **FAISS** as the vector store.

The flow now becomes:

```
YouTube Transcript
        ↓
   Text Splitting
        ↓
   Document Chunks
        ↓
  Embedding Model
        ↓
   Embedding Vectors
        ↓
   FAISS Vector Store
```

### Creating the FAISS Vector Store

In our implementation, we create the FAISS vector store directly from the document chunks and the embedding model:

```python
from langchain_community.vectorstores import FAISS
from langchain_google_genai import GoogleGenerativeAIEmbeddings

# Initialize the embedding model
embedding_model = GoogleGenerativeAIEmbeddings(
    model="models/text-embedding-001"
)

# Create the FAISS vector store
vector_store = FAISS.from_documents(
    chunks,
    embedding_model
)
```

Here, `FAISS.from_documents()` takes our document chunks and embedding model, generates embeddings for the chunks, and creates a searchable FAISS vector store.

Once the vector store has been created, we can turn it into a **Retriever**:

```
retriever = vector_store.as_retriever(
    search_type="similarity",
    search_kwargs={"k": 4}
)
```

In our implementation, `k=4` means the retriever will return the **four most relevant chunks** for a user's question.

So the indexing portion of our RAG system is now:

```
Transcript
    ↓
Text Splitter
    ↓
Chunks
    ↓
Embedding Model
    ↓
Vectors
    ↓
FAISS Vector Store
    ↓
Retriever
```

The important point is that **FAISS is used during the indexing stage to store and search the embeddings**. Later, when a user asks a question, the retriever will use this vector store to find the chunks that are most relevant to that question.

Now that our transcript chunks are **embedded and stored in FAISS**, the indexing side of our RAG pipeline is ready.

The next step is to see how the system **retrieves the most relevant chunks when a user asks a question**.

That brings us to **Retrieval**.

## Retrieval

After storing our transcript chunks in the **FAISS vector store**, the next step is **Retrieval**.

Retrieval is the stage where our system takes the user’s question and finds the **most relevant chunks** from the vector store.

For example, suppose the user asks:

> **“What are the main points discussed in the video?”**

We don’t want to send the entire transcript to the LLM. Instead, the retriever searches the stored embeddings and returns only the chunks that are most relevant to the question.

The flow is:

```
User Question
      ↓
Query Embedding
      ↓
FAISS Vector Store
      ↓
Similarity Search
      ↓
Top 4 Relevant Chunks
```

### Creating the Retriever

In our implementation, we convert the FAISS vector store into a LangChain retriever:

```
retriever = vector_store.as_retriever(
    search_type="similarity",
    search_kwargs={"k": 4}
)
```

Here:

- **as_retriever()** converts the vector store into a retriever interface.
- **search_type="similarity"** tells the retriever to use similarity search.
- **k=4** specifies that the four most relevant chunks should be returned.

When the user asks a question, we can invoke the retriever:

```python
query = "What are the main points discussed in the video?"

results = retriever.invoke(query)

for i, doc in enumerate(results, start=1):
    print(f"\n--- Result {i} ---")
    print(doc.page_content)
```

### Understanding the Retrieval Process

The important part is that the user’s question is also represented in the **same embedding space** as our stored transcript chunks.

Conceptually:

```
Transcript Chunk 1 ──→ Vector 1
Transcript Chunk 2 ──→ Vector 2
Transcript Chunk 3 ──→ Vector 3
Transcript Chunk 4 ──→ Vector 4
             ...
                    ↓
              FAISS Index
                    ↑
                    │
              User Question
                    ↓
              Query Vector
                    ↓
           Similarity Search
                    ↓
        Most Relevant Chunks
```

FAISS compares the query representation with the stored vectors and returns the chunks that are most similar to the query.

The retrieved documents will then become the **context** that we provide to the LLM.

### Complete Retrieval Flow

At this point, our pipeline looks like this:

```
YouTube Video
      ↓
Transcript
      ↓
Text Splitting
      ↓
Document Chunks
      ↓
Embedding Generation
      ↓
FAISS Vector Store
      ↓
 User Question
      ↓
  Retriever
      ↓
 Relevant Chunks
```

This completes the **Retrieval** stage.

However, retrieving documents alone is not enough. We now need to combine the **retrieved context with the user’s question** and provide that information to the LLM.

That is the **Augmentation** stage.

## Augmentation

After retrieving the most relevant chunks from the FAISS vector store, we now have the information that can help answer the user’s question.

But there is still one important step.

We need to **combine the retrieved context with the user’s original question** and provide both to the LLM.

This process is called **Augmentation**.

In other words, instead of asking the LLM to answer only from its existing knowledge, we give it additional context retrieved from the YouTube transcript.

The flow is:

```
User Question
      ↓
   Retriever
      ↓
Relevant Chunks
      ↓
   ┌───────────────┐
   │   Question    │
   │       +       │
   │    Context    │
   └───────────────┘
          ↓
        Prompt
          ↓
         LLM
```

### Creating the Prompt

In our implementation, we use a `PromptTemplate` to combine the retrieved context with the user's question:

```python
from langchain_core.prompts import PromptTemplate

prompt = PromptTemplate(
    template="""
      You are a helpful assistant.
      Answer ONLY from the provided transcript context.
      If the context is insufficient, just say you don't know.

      {context}
      Question: {question}
    """,
    input_variables=["context", "question"],
)
```

The prompt contains two important variables:

- **{context}** — the relevant chunks retrieved from the YouTube transcript.
- **{question}** — the original question asked by the user.

When the RAG chain runs, these placeholders are replaced with the actual retrieved context and user question.

For example, conceptually, the final prompt could look like:

```
You are a helpful assistant.
Answer ONLY from the provided transcript context.
If the context is insufficient, just say you don't know.

[Retrieved transcript chunk 1]

[Retrieved transcript chunk 2]

[Retrieved transcript chunk 3]

[Retrieved transcript chunk 4]

Question: What are the main points discussed in the video?
```

The important idea here is that **the retrieved transcript content becomes additional context for the LLM**.

This helps keep the answer grounded in the specific YouTube video rather than relying only on the model’s general knowledge.

### Connecting Context and Question

Our implementation uses `RunnableParallel` to prepare both values for the prompt:

```python
from langchain_core.runnables import (
    RunnableParallel,
    RunnablePassthrough,
    RunnableLambda,
)

parallel_chain = RunnableParallel(
    {
        "context": retriever | RunnableLambda(format_docs),
        "question": RunnablePassthrough(),
    }
)
```

Here:

- **retriever** retrieves the relevant documents.
- **RunnableLambda(format_docs)** converts those documents into a single formatted text string.
- **RunnablePassthrough()** passes the original question forward unchanged.
- **RunnableParallel** prepares both context and question so they can be passed into the prompt.

Conceptually:

```
                    User Question
                         │
             ┌───────────┴───────────┐
             ↓                       ↓
         Retriever             Passthrough
             ↓                       ↓
     Retrieved Documents       Original Question
             ↓                       │
       format_docs()               │
             ↓                       │
          Context ────────────────┐ │
                                  ↓ ↓
                              PromptTemplate
                                  ↓
                                 LLM
```

### Complete Augmentation Flow

At this point, our RAG pipeline has progressed to:

```
YouTube Video
      ↓
Transcript
      ↓
Text Splitting
      ↓
Document Chunks
      ↓
Embedding Generation
      ↓
FAISS Vector Store
      ↓
User Question
      ↓
Retrieval
      ↓
Relevant Chunks
      ↓
Context + Question
      ↓
Prompt
```

The prompt now contains the **question and the relevant transcript context**.

The final step is to send this augmented prompt to the **LLM**, which will generate the answer.

That brings us to **Generation**.

## Generation

After the retrieved transcript chunks have been combined with the user’s question during the **Augmentation** stage, the final step of our RAG pipeline is **Generation**.

This is where the **LLM generates the final answer** using the question and the retrieved transcript context.

The flow is:

```
Relevant Context
       +
User Question
       ↓
     Prompt
       ↓
      LLM
       ↓
  Final Answer
```

In our implementation, we use **Gemini 2.5 Flash** as the LLM:

```python
from langchain_google_genai import ChatGoogleGenerativeAI

# Initialize Gemini LLM
llm = ChatGoogleGenerativeAI(
    model="gemini-2.5-flash",
    temperature=0.2
)
```

The `temperature` is set to `0.2`, which keeps the responses relatively focused and consistent.

## Building the Final RAG Chain

Now we can connect all the components we have built so far into a single LangChain pipeline:

```python
from langchain_core.output_parsers import StrOutputParser

parser = StrOutputParser()

main_chain = parallel_chain | prompt | llm | parser
```

Let’s break this chain down:

- **parallel_chain** — retrieves the relevant transcript context and passes through the user's question.
- **prompt** — combines the context and question into the prompt.
- **llm** — generates the answer using the augmented prompt.
- **StrOutputParser()** — extracts the LLM response as a string.

Finally, we execute the complete chain:

```python
answer = main_chain.invoke(question)

print(answer)
```

The important part is that the LLM is instructed to answer **only from the provided transcript context**:

```
You are a helpful assistant.
Answer ONLY from the provided transcript context.
If the context is insufficient, just say you don't know.

{context}

Question: {question}
```

This helps keep the generated answer grounded in the retrieved content.

### How the Complete Chain Executes

When a user asks a question, the complete process looks like this:

```
User Question
      ↓
    Retriever
      ↓
Relevant Transcript Chunks
      ↓
   format_docs()
      ↓
Context + Question
      ↓
 PromptTemplate
      ↓
    Gemini LLM
      ↓
 StrOutputParser
      ↓
  Final Answer
```

So far, we have implemented the complete RAG logic:

```
YouTube Video
      ↓
Transcript Extraction
      ↓
Text Splitting
      ↓
Embedding Generation
      ↓
FAISS Vector Store
      ↓
Retrieval
      ↓
Augmentation
      ↓
Generation
      ↓
Final Answer
```

At this point, the **core RAG pipeline is complete**. We can extract knowledge from a YouTube video, retrieve the relevant parts, and use an LLM to generate an answer grounded in that content.

However, users still need a convenient way to interact with this pipeline.

In the next section, we’ll build the **Streamlit Application** that provides a simple interface for entering a YouTube URL and asking questions about the video.

## Streamlit Application

So far, we have built the complete RAG pipeline:

```
YouTube Video
      ↓
Transcript Extraction
      ↓
Text Splitting
      ↓
Embedding Generation
      ↓
FAISS Vector Store
      ↓
Retrieval
      ↓
Augmentation
      ↓
Generation
      ↓
Final Answer
```

The RAG pipeline works behind the scenes, but we still need a way for users to interact with it.

For this, we use **Streamlit** to create a simple web interface where users can:

- Enter a YouTube URL
- Ask a question about the video
- Generate an answer using our RAG pipeline

### Building the Streamlit Interface

Our `app.py` connects the user interface with the transcript extraction and RAG pipeline:

```python
import streamlit as st
from dotenv import load_dotenv

load_dotenv()

from src.transcript import get_transcript
from src.rag_pipeline import generate_rag_answer

st.set_page_config(
    page_title="YouTube RAG System",
    page_icon="🎥"
)

st.title("🎥 YouTube Video Q&A")
st.markdown("Ask questions about any YouTube video using RAG.")

url = st.text_input("Paste YouTube URL")
question = st.text_input(
    "Ask a question (e.g., 'Can you summarize the video?')"
)

if st.button("Generate Answer"):
    if url and question:
        with st.spinner("Fetching Transcript..."):
            transcript = get_transcript(url)

        if transcript == "No captions available for this video.":
            st.error(transcript)
        else:
            with st.spinner(
                "Processing Documents & Generating Answer..."
            ):
                answer = generate_rag_answer(
                    transcript,
                    question
                )

            st.success("Done")
            st.markdown(answer)
    else:
        st.warning(
            "Please provide both a YouTube URL and a question."
        )
```

### Understanding the Code

Let’s break down what happens in the application.

**1. Import the required modules**

```python
import streamlit as st
from dotenv import load_dotenv

from src.transcript import get_transcript
from src.rag_pipeline import generate_rag_answer
```

We import Streamlit for the UI and our two project functions:

- **get_transcript()** — extracts the YouTube transcript.
- **generate_rag_answer()** — runs the RAG pipeline and generates the answer.

**2. Configure the page**

```
st.set_page_config(
    page_title="YouTube RAG System",
    page_icon="🎥"
)
```

This sets the browser page title and icon.

**3. Create the application interface**

```
st.title("🎥 YouTube Video Q&A")
st.markdown("Ask questions about any YouTube video using RAG.")

url = st.text_input("Paste YouTube URL")
question = st.text_input(
    "Ask a question (e.g., 'Can you summarize the video?')"
)
```

The application provides two input fields:

```
YouTube URL
    +
User Question
```

**4. Generate the answer**

When the user clicks **Generate Answer**, the application first checks whether both inputs were provided.

```
if st.button("Generate Answer"):
    if url and question:
```

If both values are available, the application extracts the transcript:

```
with st.spinner("Fetching Transcript..."):
    transcript = get_transcript(url)
```

It then checks whether captions are available:

```
if transcript == "No captions available for this video.":
    st.error(transcript)
```

If the transcript is available, it passes the transcript and question to the RAG pipeline:

```
answer = generate_rag_answer(
    transcript,
    question
)
```

Finally, the generated answer is displayed:

```
st.success("Done")
st.markdown(answer)
```

If either the URL or question is missing, the application displays a warning instead.

### How the Application Executes

The complete interaction looks like this:

```
User
  │
  ├── YouTube URL
  │
  └── Question
        ↓
  Streamlit Application
        ↓
  get_transcript()
        ↓
  YouTube Transcript
        ↓
  generate_rag_answer()
        ↓
  ┌─────────────────────┐
  │   Text Splitting    │
  │         ↓           │
  │   Embeddings        │
  │         ↓           │
  │   FAISS             │
  │         ↓           │
  │   Retrieval         │
  │         ↓           │
  │   Augmentation      │
  │         ↓           │
  │   LLM Generation    │
  └─────────────────────┘
        ↓
   Generated Answer
        ↓
    Streamlit UI
```

### Complete Application Flow

We have now connected all the pieces together:

```
                    User
                     ↓
             YouTube URL + Question
                     ↓
              Streamlit Application
                     ↓
             Transcript Extraction
                     ↓
               Text Splitting
                     ↓
             Embedding Generation
                     ↓
              FAISS Vector Store
                     ↓
                 Retrieval
                     ↓
               Augmentation
                     ↓
                LLM Generation
                     ↓
                Final Answer
                     ↓
              Streamlit Interface
```

Our **YouTube RAG chatbot is now a complete working application**: the user provides a YouTube video and a question, the system retrieves relevant information from the transcript, and the LLM generates an answer based on that retrieved context.

The next step is to bring everything together and visualize the **complete RAG flow** of our application.

## Complete RAG Flow

We have now built each individual stage of our YouTube RAG chatbot.

We started with a **YouTube video**, extracted its transcript, split the transcript into smaller chunks, generated embeddings, and stored those embeddings in FAISS. When the user asks a question, the system retrieves the most relevant chunks, combines them with the question, and sends the augmented prompt to the LLM for generation.

The complete flow looks like this:

```
                         YouTube Video
                              ↓
                    Transcript Extraction
                              ↓
                        Text Splitting
                              ↓
                      Document Chunks
                              ↓
                     Embedding Model
                              ↓
                      FAISS Vector Store
                              ↓
                         User Query
                              ↓
                          Retriever
                              ↓
                   Relevant Transcript Chunks
                              ↓
                    Context + User Query
                              ↓
                         Prompt Template
                              ↓
                       Gemini 2.5 Flash
                              ↓
                     Generated Answer
                              ↓
                       Streamlit UI
```

### Understanding the Complete Flow

The complete application can be divided into two major phases: **Indexing** and **Querying**.

### 1. Indexing Phase

Before a user asks a question, the YouTube transcript needs to be prepared for retrieval.

```
YouTube Video
      ↓
Transcript
      ↓
Text Splitting
      ↓
Chunks
      ↓
Embeddings
      ↓
FAISS Vector Store
```

During this phase:

- Transcript Extraction obtains the video’s textual content.
- Text Splitting divides the transcript into smaller chunks.
- Embedding Generation converts each chunk into a numerical vector.
- FAISS stores those vectors so they can later be searched.

This creates the knowledge base that our RAG system will use.

### 2. Querying Phase

When the user asks a question, the system uses the indexed transcript to find the relevant information.

```
User Question
      ↓
    Retriever
      ↓
Relevant Chunks
      ↓
Context + Question
      ↓
Prompt
      ↓
     LLM
      ↓
Final Answer
```

The retriever searches the FAISS vector store and returns the most relevant transcript chunks.

Those chunks are then combined with the original question and passed to the LLM as context.

### Complete YouTube RAG Architecture

Putting both phases together:

```
                    ┌─────────────────────┐
                    │    YouTube Video    │
                    └──────────┬──────────┘
                               ↓
                    ┌─────────────────────┐
                    │ Transcript Extraction│
                    └──────────┬──────────┘
                               ↓
                    ┌─────────────────────┐
                    │   Text Splitting    │
                    └──────────┬──────────┘
                               ↓
                    ┌─────────────────────┐
                    │ Embedding Generation│
                    └──────────┬──────────┘
                               ↓
                    ┌─────────────────────┐
                    │   FAISS Vector Store│
                    └──────────┬──────────┘
                               │
                    ───── Indexing Complete ─────
                               │
                               ↓
                        User Question
                               ↓
                    ┌─────────────────────┐
                    │      Retriever      │
                    └──────────┬──────────┘
                               ↓
                    Relevant Transcript
                         Chunks
                               ↓
                    ┌─────────────────────┐
                    │ Context + Question  │
                    └──────────┬──────────┘
                               ↓
                    ┌─────────────────────┐
                    │   Prompt Template   │
                    └──────────┬──────────┘
                               ↓
                    ┌─────────────────────┐
                    │    Gemini 2.5 Flash │
                    └──────────┬──────────┘
                               ↓
                       Generated Answer
                               ↓
                    ┌─────────────────────┐
                    │   Streamlit UI      │
                    └─────────────────────┘
```

### The Complete RAG Pipeline

Our implementation now follows the four fundamental stages of RAG:

```
              INDEXING
                 ↓
     Document Ingestion
                 ↓
          Text Chunking
                 ↓
       Embedding Generation
                 ↓
          Vector Store
                 │
                 │
                 ▼
             RETRIEVAL
                 ↓
           User Query
                 ↓
            Retriever
                 ↓
        Relevant Chunks
                 │
                 ▼
           AUGMENTATION
                 ↓
       Context + Question
                 ↓
            Prompt
                 │
                 ▼
            GENERATION
                 ↓
               LLM
                 ↓
          Final Answer
```

This is the core idea behind our application: **retrieve relevant information from the video’s transcript and provide that information to the LLM before generating the answer**.

With this, we have moved from understanding RAG conceptually to building a complete **YouTube RAG chatbot using LangChain, FAISS, embeddings, Gemini, and Streamlit**.

## Key Takeaways

In this part, we built a complete **YouTube RAG chatbot** using LangChain. Starting with a YouTube video, we transformed its transcript into searchable knowledge and used that knowledge to generate answers grounded in the video’s content.

Here are the key concepts we covered:

- YouTube Transcript Extraction — Extracted the transcript from a YouTube video and used it as the source content for our RAG pipeline.
- Text Splitting — Divided the transcript into smaller chunks using RecursiveCharacterTextSplitter so the content could be processed efficiently.
- Embedding Generation — Converted the document chunks into numerical vector representations using an embedding model.
- Vector Store — Used FAISS to store the embeddings and make semantic similarity search possible.
- Retrieval — Converted the FAISS vector store into a retriever and retrieved the most relevant transcript chunks for a user’s question.
- Augmentation — Combined the retrieved transcript context with the user’s question using a PromptTemplate.
- Generation — Used Gemini 2.5 Flash to generate an answer based on the retrieved context.
- LangChain RAG Chain — Connected retrieval, prompt construction, LLM generation, and output parsing into a single runnable chain.
- Streamlit Application — Built a simple interface where users can enter a YouTube URL, ask a question, and receive the generated answer.

The complete architecture can be summarized as:

```
YouTube Video
      ↓
Transcript Extraction
      ↓
Text Splitting
      ↓
Embeddings
      ↓
FAISS Vector Store
      ↓
Retriever
      ↓
Relevant Context
      ↓
Context + Question
      ↓
Prompt
      ↓
LLM
      ↓
Final Answer
      ↓
Streamlit UI
```

> **A RAG system connects an LLM to external knowledge by retrieving relevant information and providing it as context before generating an answer.**

This project also shows how the concepts we explored throughout the previous parts — **Document Loaders, Text Splitters, Embeddings, Vector Stores, Retrievers, Runnables, Prompts, and LLMs** — can come together to build a practical AI application.

## Conclusion

In this part, we moved from the **conceptual understanding of RAG** to building a complete **YouTube RAG chatbot using LangChain**.

We started by extracting the transcript from a YouTube video and then prepared that content for retrieval by splitting it into smaller chunks. Each chunk was converted into an embedding and stored in a **FAISS vector store**.

When a user asks a question, the system retrieves the most relevant transcript chunks and combines them with the original question. This augmented context is then passed to **Gemini 2.5 Flash**, which generates the final answer.

The complete journey can be summarized as:

```
YouTube Video
      ↓
Transcript Extraction
      ↓
Text Splitting
      ↓
Embedding Generation
      ↓
FAISS Vector Store
      ↓
Retrieval
      ↓
Augmentation
      ↓
LLM Generation
      ↓
Final Answer
```

We also connected this pipeline to a **Streamlit interface**, turning the individual LangChain components into a practical application where users can ask questions about YouTube videos.

The important lesson is that RAG is not a single component. It is a pipeline where **document processing, embeddings, vector stores, retrieval, prompts, and LLMs work together** to provide answers grounded in external information.

> **A practical RAG system connects an LLM with external knowledge by indexing information, retrieving relevant context, and using that context to generate a grounded response.**

With this project, we have now gone from understanding individual LangChain components to seeing how they can be combined to build a real-world AI application.

### What’s Next?

In this part, we moved from the **concept of RAG** to building a complete **YouTube RAG chatbot** using LangChain. We extracted a YouTube transcript, split it into smaller chunks, generated embeddings, stored them in FAISS, retrieved relevant information, augmented the prompt with that context, and used an LLM to generate the final answer.

We also connected the complete pipeline to a **Streamlit application**, allowing users to enter a YouTube URL and ask questions about its content.

But RAG is only one type of application we can build with LangChain.

So far, our system has mainly worked with **retrieving information and generating answers**. What if we want an LLM to do more than generate text?

For example, what if an LLM needs to:

- Search the web for current information
- Perform calculations
- Execute commands
- Call an API
- Interact with a database
- Execute application-specific business logic

An LLM by itself cannot reliably perform these external actions. This is where **Tools** come in.

In **Part 16**, we will explore **Tools in LangChain** and understand how tools allow an LLM-powered system to interact with external capabilities.

We will cover:

- What is a Tool? — Understand what tools are and why LLMs need them to interact with external systems.
- Built-in Tools — Explore tools that LangChain already provides, such as web search and shell tools.
- Custom Tools — Learn how to create tools for your own APIs, business logic, databases, or applications.
- Creating Tools with **@tool** — Turn a Python function into a LangChain tool using the @tool decorator.
- Structured Tools — Create tools with structured inputs using Pydantic schemas.
- BaseTool — Understand the underlying base class used to define custom tools.
- Toolkits — Learn how multiple related tools can be grouped together into a reusable toolkit.
- Tools and Agents — Understand how tools fit into the broader agent ecosystem, where an LLM can reason about which actions to take and use external tools to accomplish a goal.

The overall idea can be summarized as:

```
        LLM
         ↓
   Reasoning & Decision
         ↓
       Tools
         ↓
  External Actions
         ↓
      Result
         ↓
        LLM
```

This will take us from **RAG-based information retrieval** toward **tool-using AI systems**, which form an important foundation for building more capable **AI agents** with LangChain.

> **Series**: Generative AI using LangChain — Part 15 of 18

## Connect with me

**_Connect with me on_**[**_LinkedIn_**](https://www.linkedin.com/in/shubhamnagar234/)**_,_**[**_GitHub_**](https://github.com/shubhamnagar234)**_,_**[**_X (Twitter)_**](https://x.com/nagarshubham234)**_, or explore my_**[**_Portfolio_**](https://shubhamnagar234.vercel.app/)**_._**
