---
title: "LangChain Models: LLMs, Chat Models, and Embeddings — Part 3"
author: Shubham Nagar
author_url: "https://medium.com/@shubhamnagar234"
published: 2026-09-18
source: Medium
source_url: "https://medium.com/@shubhamnagar234/langchain-models-llms-chat-models-and-embeddings-part-3-81ee1ab11ac3"
reading_time: 22 min read
---

# LangChain Models: LLMs, Chat Models, and Embeddings — Part 3

> A beginner-friendly guide to language models, chat models, open-source models, temperature, and embedding models in LangChain.

Models are at the heart of any AI application.

Whether you’re generating text, building a chatbot, answering questions, or performing semantic search, you need a model to process the information and produce the required output.

In LangChain, the **Model component** provides a uniform interface for interacting with different language models, chat models, and embedding models. This abstraction makes it easier to build applications that work with AI-generated text, text embeddings, similarity search, and Retrieval-Augmented Generation (RAG).

> _Imagine building an AI application and needing to work with different model providers._
>
> _One model generates text. Another is optimized for conversations. Another converts text into vectors for semantic search._
>
> _Each model can have its own interface and configuration._
>
> **_LangChain’s Model component provides a common way to work with these different types of models._**

## Overview

- _What are Models?_
- _Plan of Action_
- _Language Models_
- _Large Language Models (LLMs)_
- _Chat Models_
- _Difference Between LLMs and Chat Models_
- _Code Setup_
- _Temperature_
- _Open-Source Models_
- _Open-Source Models vs Closed-Source Models_
- _Some Famous Open-Source Models_
- _Where to Find Open-Source Models?_
- _Ways to use Open-Source Models_
- _Disadvantages of using Open-Source Models_
- _Embedding Models_
- _Key Takeaways_
- _Conclusion_
- _What’s Next_

## What are Models?

The **Model Component** in LangChain is a crucial part of the framework, designed to facilitate interaction with different **language models** and **embedding models**.

It abstracts the complexity of working directly with different LLMs, chat models, and embedding models by providing a **uniform interface** to communicate with them.

This makes it easier to build applications that rely on:

- AI-generated text
- Text embeddings for similarity search
- Retrieval-Augmented Generation (RAG)

![LangChain’s Model component provides a uniform interface for interacting with language models and embedding models.](https://miro.medium.com/v2/1*DOHaxUG8pAUjIJ2NgvsbJw.png)

_LangChain’s Model component provides a uniform interface for interacting with language models and embedding models._

> **The Model component abstracts the differences between language and embedding models, making them easier to use within LangChain applications.**

## Plan of Action

In this part, we’ll explore the different types of models used in LangChain and understand how they fit together.

We’ll start with **Language Models**, then look at the difference between **LLMs and Chat Models**. After that, we’ll explore **Temperature**, **Open-Source Models**, and finally **Embedding Models**.

![Diagram showing AI Models divided into Language Models and Embedding Models, with Language Models further divided into LLMs and Chat Models.](https://miro.medium.com/v2/1*omLKzjOBXIOObEdpYLmY0A.png)

_The roadmap for exploring AI models in LangChain, from language models and chat models to embedding models._

> **We’ll move from understanding language models to exploring their different types, configurations, open-source alternatives, and embedding models.**

## Language Models

Language Models are **AI systems designed to process, generate, and understand natural language text**.

In LangChain, Language Models can be broadly discussed in two categories:

- Large Language Models (LLMs) — General-purpose models used for raw text generation.
- Chat Models — Language models specialized for conversational tasks.

![Language Models can be used for text generation and conversational AI through LLMs and Chat Models.](https://miro.medium.com/v2/1*73rXuAY3U_PyBXRWKNlJDQ.png)

_Language Models can be used for text generation and conversational AI through LLMs and Chat Models._

### Language Models — Example

The following example shows the basic flow of a Language Model: **text is provided as input, the model processes it, and text is generated as output**.

For example, when we ask a Language Model a simple question, it takes the text prompt and generates a text response.

![Diagram showing a Language Model receiving the text question “What is the capital of India?” and generating the text response “Delhi is the capital of India.”](https://miro.medium.com/v2/1*1qsSg_iJj6vKCORtMA-e7g.png)

_A simple example of a Language Model taking text as input and generating text as output._

## Large Language Models (LLMs)

**Large Language Models (LLMs)** are general-purpose language models used primarily for **raw text generation**.

They take **plain text as input** and return **plain text as output**. This makes them useful for tasks such as:

- Text Generation
- Text Summarization
- Translation
- Question Answering
- Code Generation

Traditionally, LLMs were the primary way of interacting with language models. However, with the rise of conversational AI, **Chat Models** have become more commonly used for applications that require structured, multi-turn interactions.

In LangChain, LLMs provide a simple interface where you can pass a string prompt and receive generated text in return.

For example, an LLM can receive:

```
What is the capital of India?
```

and return:

```
The capital of India is New Delhi.
```

The important point is that the interaction is based on **plain text input and plain text output**, unlike Chat Models, which work with structured messages.

### Using LLMs with LangChain

Now that we understand how an LLM works, let’s see how we can use different LLM providers with LangChain.

In this project, we’ll look at five implementations:

1. OpenAI
2. Anthropic
3. Google
4. Hugging Face — API
5. Hugging Face — Local

Then we go into the five code examples.

The basic workflow remains similar across these implementations:

```
Prompt → LLM → Generated Text
```

Let’s look at each one.

### 1. Using OpenAI

We can use LangChain’s `OpenAI` class to interact with an OpenAI language model.

```python
from langchain_openai import OpenAI
from dotenv import load_dotenv

load_dotenv()

llm = OpenAI(model="gpt-4o-mini")

result = llm.invoke("What is the capital of India?")

print(result)
```

Here, we create an `OpenAI` LLM using the `gpt-4o-mini` model and then use `invoke()` to send a text prompt to the model.

The model receives:

```
What is the capital of India?
```

and returns the generated text as a string.

### 2. Using Anthropic

We can also interact with Anthropic models through LangChain.

```python
from langchain_anthropic import AnthropicLLM
from dotenv import load_dotenv

load_dotenv()

llm = AnthropicLLM(model="claude-sonnet-4.5")

result = llm.invoke("What is the capital of India?")

print(result)
```

Here, `AnthropicLLM` is initialized with the `claude-sonnet-4.5` model. The same `invoke()` pattern is then used to send the prompt and receive the generated response.

Notice that the overall interaction is still:

```
String Prompt → LLM → String Output
```

Only the model provider and model configuration have changed.

### 3. Using Google

LangChain also provides an interface for Google’s generative AI models.

```python
from langchain_google_genai import GoogleGenerativeAI
from dotenv import load_dotenv

load_dotenv()

llm = GoogleGenerativeAI(model="gemini-2.5-flash")

result = llm.invoke("What is the capital of India?")

print(result)
```

In this example, we create a `GoogleGenerativeAI` model using `gemini-2.5-flash` and invoke it with the same text prompt.

This demonstrates an important idea: **the application code remains very similar even when the underlying model provider changes.**

### 4. Using Hugging Face — API

LangChain can also work with models hosted through Hugging Face.

In this example, we use `HuggingFaceEndpoint` with the TinyLlama model:

```python
from langchain_huggingface import HuggingFaceEndpoint
from dotenv import load_dotenv

load_dotenv()

llm = HuggingFaceEndpoint(
    repo_id="TinyLlama/TinyLlama-1.1B-Chat-v1.0",
    task="text-generation"
)

result = llm.invoke("What is the capital of India?")

print(result)
```

Here, `HuggingFaceEndpoint` connects to the Hugging Face-hosted model, and the model is configured for the `text-generation` task.

The important distinction is that the model is being accessed through an **API endpoint**, rather than running directly on your machine.

### 5. Using Hugging Face — Local

Finally, we can run a Hugging Face model **locally** using `HuggingFacePipeline`.

```python
from langchain_huggingface import HuggingFacePipeline
import os

os.environ["HF_HOME"] = "F:/huggingface_cache"

llm = HuggingFacePipeline.from_model_id(
    model_id="TinyLlama/TinyLlama-1.1B-Chat-v1.0",
    task="text-generation",
    pipeline_kwargs={"temperature": 0.5, "max_new_tokens": 100},
)

result = llm.invoke("What is the capital of India?")

print(result)
```

In this implementation, the model is loaded locally through `HuggingFacePipeline`. The code also configures a local Hugging Face cache and sets generation parameters such as `temperature` and `max_new_tokens`.

This gives us another way to use an LLM without calling a hosted model endpoint.

### What Did We Learn?

We used five different LLM implementations, but the basic interaction remained almost identical:

```
                 ┌── OpenAI
                 ├── Anthropic
Prompt → LLM ────┼── Google
                 ├── Hugging Face API
                 └── Hugging Face Local
                         ↓
                  Generated Text
```

This is one of the useful abstractions provided by LangChain: **different model providers can be accessed through similar model interfaces.**

> **The model provider can change, but the basic LangChain interaction — create the model, invoke it with a prompt, and receive the generated text — remains consistent.**
>
> **LLMs are general-purpose language models that take plain text as input and generate plain text as output.**

## Chat Models

**Chat Models** are language models specialized for **conversational tasks**.

Unlike traditional LLMs, which work with plain text input and output, Chat Models work with a **sequence of messages** as input and return **chat messages** as output.

These messages can represent different roles in a conversation, such as:

- System — Defines the behavior or instructions for the model.
- User — Contains the user’s message or request.
- Assistant — Represents the model’s response.

For example, instead of simply sending:

```
What is the capital of India?
```

a Chat Model can work with a structured conversation such as:

```
System: You are a helpful assistant.

User: What is the capital of India?
```

and return a structured assistant message:

```
Assistant: The capital of India is New Delhi.
```

This structure makes Chat Models well suited for **multi-turn conversations, chatbots, virtual assistants, customer support systems, and other conversational AI applications**.

Chat Models are generally newer than traditional LLMs and are now more commonly used for conversational applications.

### Using Chat Models with LangChain

Now that we understand how Chat Models work, let’s see how we can use them with LangChain.

In this project, we’ll work with five different Chat Model implementations:

- OpenAI
- Anthropic
- Google
- Hugging Face — API
- Hugging Face — Local

Although the underlying providers are different, the basic interaction remains similar: we create a Chat Model, pass a message to it using `invoke()`, and receive a response.

### 1. Using OpenAI Chat Models

We can use LangChain’s `ChatOpenAI` class to interact with OpenAI's chat models.

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

load_dotenv()

model = ChatOpenAI(model="gpt-4o-mini")

result = model.invoke("What is the capital of India?")

print(result)
print(result.content)
```

Here, we initialize `ChatOpenAI` with the `gpt-4o-mini` model and use `invoke()` to send our message.

Unlike the traditional LLM interface, the result from a Chat Model is a **message object**. We can access the generated text using `result.content`.

The same file also demonstrates that parameters such as `temperature` and `max_completion_tokens` can be configured when creating the model.

### 2. Using Anthropic Chat Models

We can also use Anthropic’s Chat Models through LangChain.

```python
from langchain_anthropic import ChatAnthropic
from dotenv import load_dotenv

load_dotenv()

model = ChatAnthropic(model='claude-4-5-sonnet')

result = model.invoke('What is the capital of India')

print(result.content)
```

Here, `ChatAnthropic` is initialized with the `claude-4-5-sonnet` model. We then invoke the model with our message and access the response using `.content`.

### 3. Using Google Chat Models

LangChain also provides `ChatGoogleGenerativeAI` for working with Google's chat models.

```python
from langchain_google_genai import ChatGoogleGenerativeAI
from dotenv import load_dotenv

load_dotenv()

model = ChatGoogleGenerativeAI(model="gemini-2.5-flash")

result = model.invoke("What is the capital of India")

print(result.content)
```

In this example, we use Google’s `gemini-2.5-flash` model and invoke it with a text message. The generated response is then accessed through `.content`.

### 4. Using Hugging Face — API

We can also use a Hugging Face-hosted model through an API endpoint.

```python
from langchain_huggingface import ChatHuggingFace, HuggingFaceEndpoint
from dotenv import load_dotenv

load_dotenv()

llm = HuggingFaceEndpoint(
    repo_id="TinyLlama/TinyLlama-1.1B-Chat-v1.0",
    task="text-generation"
)

model = ChatHuggingFace(llm=llm)

result = model.invoke("What is the capital of India")

print(result.content)
```

Here, `HuggingFaceEndpoint` connects to the TinyLlama model through a hosted endpoint. We then wrap that LLM with `ChatHuggingFace` to use it as a Chat Model.

The important part is:

```
HuggingFaceEndpoint
        ↓
ChatHuggingFace
        ↓
Chat Model
```

### 5. Using Hugging Face — Local

Finally, we can run a Hugging Face model locally using `HuggingFacePipeline`.

```python
from langchain_huggingface import ChatHuggingFace, HuggingFacePipeline
import os

os.environ["HF_HOME"] = "F:/huggingface_cache"

llm = HuggingFacePipeline.from_model_id(
    model_id="TinyLlama/TinyLlama-1.1B-Chat-v1.0",
    task="text-generation",
    pipeline_kwargs=dict(temperature=0.5, max_new_tokens=100),
)

model = ChatHuggingFace(llm=llm)

result = model.invoke("What is the capital of India")

print(result.content)
```

In this implementation, the TinyLlama model is loaded locally through `HuggingFacePipeline`. We then wrap it with `ChatHuggingFace` to interact with it as a Chat Model.

The code also configures the Hugging Face cache location and generation parameters such as `temperature` and `max_new_tokens`.

### What Did We Learn?

We used five different Chat Model implementations:

```
                    ┌── OpenAI
                    ├── Anthropic
                    ├── Google
Message ── Chat ────┼── Hugging Face API
 Model              └── Hugging Face Local
                              ↓
                       Chat Response
```

The provider changes, but the basic LangChain interaction remains familiar:

```
result = model.invoke("Your message")
```

and the generated response can be accessed through:

```
result.content
```

This makes it easier to switch between different model providers while keeping the application structure relatively consistent.

> **Chat Models provide a consistent way to work with conversational models from different providers through LangChain.**
>
> **Chat Models are designed for conversational AI by working with structured messages rather than simple text strings.**

## Difference Between LLMs and Chat Models

LLMs and Chat Models are both used to work with language, but they differ in **purpose, training, context handling, input format, and output style**.

The key differences are summarized below:

### **1. Purpose**

- LLMs: Designed for free-form text generation.
- Chat Models: Optimized for multi-turn conversations.

### 2. Training Data

- LLMs: Trained on general text corpora such as books, articles, and web data.
- Chat Models: Fine-tuned on chat datasets and instruction-following conversations.

### 3. Memory & Context

- LLMs: Do not have built-in conversation memory.
- Chat Models: Maintain structured conversation context.

### 4. Role Awareness

- LLMs: Do not understand structured system, user, and assistant roles.
- Chat Models: Understand system, user, and assistant roles.

### 5. Example Models

- LLMs: GPT-3, Llama-2, Mistral-7B, OPT-1.3B
- Chat Models: GPT-4, GPT-3.5-Turbo, Claude, Gemini, Llama-2-Chat

### 6. Use Cases

- LLMs: Text generation, summarization, translation, and code generation.
- Chat Models: Chatbots, AI assistants, customer support, and conversational AI.

### 7. Input Format

- LLMs: Plain text input.
- Chat Models: Structured messages such as system, user, and assistant.

### 8. Output Style

- LLMs: Generic text completion.
- Chat Models: Context-aware conversational responses.

### The Key Difference

The simplest way to understand the difference is:

```
LLM
Plain Text → Model → Text Completion
```

while:

```
Chat Model
Structured Messages → Model → Conversational Response
```

This difference in input format and conversation handling is what makes **Chat Models better suited for conversational applications**, while traditional LLMs are suited to more general text-generation tasks.

> **LLMs focus on general text generation, while Chat Models are optimized for structured, multi-turn conversations.**

## Code Setup

Before working with LLMs and Chat Models, let’s set up a clean Python environment for our LangChain experiments.

We’ll create a separate project folder, set up a virtual environment, install the required packages, and verify that LangChain is installed correctly.

### 1. Create a Project Folder

Create a new folder for this part of the series and open it in **VS Code**.

### 2. Create a Virtual Environment

Create a new Python virtual environment:

```
python -m venv venv
```

You can also use `uv`:

```
uv venv
```

### 3. Activate the Virtual Environment

On Windows:

```
venv\Scripts\activate
```

Once activated, install the required packages from your `requirements.txt` file:

```
pip install -r requirements.txt
```

### 4. Verify LangChain Installation

Finally, verify that LangChain has been installed correctly before moving forward.

> **A virtual environment keeps the dependencies for our LangChain experiments isolated from the rest of our Python projects.**

## Temperature

**Temperature** is a parameter that controls the **randomness of a language model’s output**.

It affects how **creative or deterministic** the model’s response will be.

- Lower temperature (0.0–0.3): Produces more deterministic and predictable responses.
- Higher temperature (0.7–1.5): Produces more random and creative responses.

For example, the same prompt can produce different types of responses depending on the temperature:

```
Low Temperature
→ More predictable
→ Better suited for factual answers

High Temperature
→ More varied
→ Better suited for creative tasks
```

### Recommended Temperature by Use Case

Since Medium doesn’t handle the README table well, we can present it as follows:

**Factual answers:** `0.0 – 0.3`

- Math, coding, facts

**Balanced responses:** `0.5 – 0.7`

- General Q&A, explanations

**Creative writing:** `0.9 – 1.2`

- Storytelling, jokes

**Maximum randomness:** `1.5+`

- Brainstorming and wild ideas

> **Lower temperature makes responses more deterministic, while higher temperature makes them more random and creative.**

## Open-Source Models

**Open-source language models** are freely available AI models that can be **downloaded, modified, fine-tuned, and deployed** without restrictions from a central provider.

Unlike closed-source models such as **OpenAI’s GPT-4, Anthropic’s Claude, or Google’s Gemini**, open-source models give developers greater **control and customization** over how the model is used.

This makes open-source models particularly useful when you want more control over the model, its deployment, or the data used with it.

For example, instead of sending every request to a provider’s API, an open-source model can be downloaded and run in your own environment, depending on the model’s requirements.

> **Open-source models provide greater control and customization because they can be downloaded, modified, fine-tuned, and deployed by developers.**

## Open-Source Models vs Closed-Source Models

Open-source and closed-source models differ mainly in **cost, control, privacy, customization, deployment, and how they are accessed**.

Since Medium doesn’t support the table format used in the README, let’s break down the comparison into individual points.

### 1. Cost

- Open-Source Models: Generally free to download and use, without paying for an API.
- Closed-Source Models: Typically accessed through paid APIs or provider platforms.

### 2. Control

- Open-Source Models: Give developers more control to modify, fine-tune, and deploy the model.
- Closed-Source Models: The model and underlying infrastructure are controlled by the provider.

### 3. Privacy

- Open-Source Models: Can be run locally, allowing data to remain within your own environment.
- Closed-Source Models: Requests are generally processed through the provider’s servers.

### 4. Customization

- Open-Source Models: Can be customized and fine-tuned using your own datasets.
- Closed-Source Models: Provide limited or no access to the underlying model for customization.

### 5. Deployment

- Open-Source Models: Can be deployed locally or on your own cloud infrastructure.
- Closed-Source Models: Usually accessed through the provider’s API or platform.

### 6. Examples

- Open-Source Models: LLaMA, Mistral, Falcon, Gemma
- Closed-Source Models: GPT-4, Claude, Gemini

### 7. Internet Requirement

- Open-Source Models: Can be used offline after the model and required dependencies have been set up locally.
- Closed-Source Models: Usually require access to the provider’s API.

### 8. Best Suited For

- Open-Source Models: Research, privacy-sensitive applications, and highly customized solutions.
- Closed-Source Models: Production-ready applications and quick integration.

> **Open-source models provide more control and customization, while closed-source models offer convenient access to provider-managed models and infrastructure.**

## Some Famous Open-Source Models

There are several open-source language models available for different types of applications. They vary in **size, architecture, performance, and intended use case**.

Here are some notable open-source models:

**LLaMA-2–7B / 13B / 70B**

- Developer: Meta AI
- Parameters: 7B–70B
- Best Use Case: General-purpose text generation

**Mixtral-8x7B**

- Developer: Mistral AI
- Parameters: 8x7B (MoE)
- Best Use Case: Efficient and fast responses

**Mistral-7B**

- Developer: Mistral AI
- Parameters: 7B
- Best Use Case: Small-scale, high-performance model

**Falcon-7B / 40B**

- Developer: TII UAE
- Parameters: 7B–40B
- Best Use Case: High-speed inference

**BLOOM-176B**

- Developer: BigScience
- Parameters: 176B
- Best Use Case: Multilingual text generation

**GPT-J-6B**

- Developer: EleutherAI
- Parameters: 6B
- Best Use Case: Lightweight and efficient tasks

**GPT-NeoX-20B**

- Developer: EleutherAI
- Parameters: 20B
- Best Use Case: Large-scale AI applications

**StableLM**

- Developer: Stability AI
- Parameters: 3B–7B
- Best Use Case: Compact chatbot models

These are the models and descriptions listed in the project README.

> **Open-source models come in different sizes and configurations, allowing developers to choose a model based on their application’s requirements and available resources.**

## Where to Find Open-Source Models?

There are many open-source language models available for developers to explore, download, and use in their own applications.

One of the most popular platforms for discovering these models is **Hugging Face**. It provides a large collection of open-source models that can be explored and used for different AI tasks.

[Hugging Face Models](https://huggingface.co/models?utm_source=chatgpt.com)

**Hugging Face** is one of the most popular places to discover open-source models. You can explore models based on their task, architecture, language, size, and other requirements.

Apart from Hugging Face, open-source models can also be found through:

- Model provider repositories — Many organizations publish their models and model documentation through their own websites or GitHub repositories.
- GitHub — Useful for finding model repositories, implementations, and projects built around open-source models.
- Kaggle — Provides a model hub and resources for experimenting with machine-learning models.

However, **Hugging Face remains the main platform we’ll use in this series** because the project itself uses Hugging Face models such as **TinyLlama**.

For example, in this project, we use **TinyLlama** from Hugging Face for our Hugging Face LLM and Chat Model implementations.

> **Hugging Face is a popular platform for discovering and working with open-source AI models.**

## Ways to Use Open-Source Models

Once you have found an open-source model, there are different ways to use it in your applications.

The two approaches we’ll focus on in this project are:

- Using the Hugging Face Inference API — Access an open-source model through a hosted API without running the model directly on your machine.
- Running the model locally — Download and run the model on your own machine, giving you more control over the model and its execution.

![Diagram showing open-source models branching into two approaches: using the Hugging Face Inference API and running the model locally.](https://miro.medium.com/v2/1*2mevs9I60gltuhkDUnu-VQ.png)

_Two ways to use open-source models: through the Hugging Face Inference API or by running them locally._

In the upcoming examples, we’ll use **Hugging Face models** to demonstrate both approaches. For the API-based approach, we use `HuggingFaceEndpoint`, while for local execution, we use `HuggingFacePipeline`.

> **Open-source models can be accessed through hosted inference APIs or run locally, giving developers flexibility in how they use and deploy them.**

## Disadvantages of using Open-Source Models

Although open-source models provide greater **control, customization, and flexibility**, they also come with some challenges.

### 1. High Hardware Requirements

Running large models such as **LLaMA-2–70B** requires powerful and expensive GPUs.

### 2. Setup Complexity

Running open-source models can require additional setup and configuration of tools such as **PyTorch, CUDA, and Transformers**.

### 3. Lack of RLHF

Many open-source models are not heavily fine-tuned with **Reinforcement Learning from Human Feedback (RLHF)**. As a result, their instruction-following capabilities may be weaker.

### 4. Limited Multimodal Abilities

Many open-source models have limited support for **images, audio, and video** compared to models such as GPT-4V.

### 5. Maintenance Overhead

When running models yourself, you are responsible for **updates, optimization, and infrastructure management**.

### 6. Slower Inference on Local Systems

Running models locally on low-end hardware can result in **slower response times**, especially with larger models.

> **Open-source models provide greater control and flexibility, but they can require significant hardware, setup, and maintenance.**

## Embedding Models

**Embedding Models** are models that convert text into **numerical vectors** that represent the semantic meaning of the text.

Instead of generating a text response like an LLM or Chat Model, an embedding model transforms text into a vector that can be used for tasks such as **semantic search, similarity comparison, and Retrieval-Augmented Generation (RAG)**.

For example:

```
Text
  ↓
Embedding Model
  ↓
Numerical Vector
```

A sentence such as:

```
Delhi is the capital of India.
```

can be converted into a vector such as:

```
[0.21, -0.45, 0.88, ...]
```

The actual vector contains many numerical values, and the values represent the semantic characteristics of the input text.

### Embedding Models — Example

The following example shows how an Embedding Model converts text into a numerical vector.

For instance, when we provide the text **“Delhi is the capital of India.”**, the embedding model transforms it into a vector representation that can later be used to compare its meaning with other pieces of text.

![Diagram showing the text “Delhi is the capital of India.” being passed into an Embedding Model and converted into a numerical vector such as [0.21, -0.45, 0.88, …].](https://miro.medium.com/v2/1*Eft--bRUb7QUlMwoYVTgTw.png)

_An Embedding Model converts text into a numerical vector that represents its semantic meaning._

In the next sections, we’ll see how to create embeddings using different providers and how these vectors can be used to find **similar documents**. The project includes implementations using **OpenAI, Google, and Hugging Face**.

> **Embedding Models convert text into numerical vectors that capture semantic meaning, making them useful for search and similarity-based applications.**

### Using Embedding Models with LangChain

Now that we understand what Embedding Models are, let’s see how we can create embeddings and use them for **document similarity** with LangChain.

In this project, we’ll work with three different embedding providers:

- OpenAI
- Google
- Hugging Face

We’ll start by embedding a single query, then move to embedding multiple documents, and finally use those embeddings to find the most similar document.

### 1. OpenAI — Embed a Query

We can use `OpenAIEmbeddings` to convert a single text query into a numerical vector.

```python
from langchain_openai import OpenAIEmbeddings
from dotenv import load_dotenv

load_dotenv()

embedding = OpenAIEmbeddings(model='text-embedding-3-large', dimensions=32)

result = embedding.embed_query("Delhi is the capital of India")

print(str(result))
```

Here, we initialize the OpenAI embedding model and use `embed_query()` to convert the given text into a vector representation.

The result is a list of numerical values representing the semantic meaning of the query.

### 2. OpenAI — Embed Documents

Instead of embedding a single query, we can also generate embeddings for multiple documents.

```python
from langchain_openai import OpenAIEmbeddings
from dotenv import load_dotenv

load_dotenv()

embedding = OpenAIEmbeddings(model="text-embedding-3-large", dimensions=32)

documents = [
    "Delhi is the capital of India",
    "Kolkata is the capital of West Bengal",
    "Paris is the capital of France",
]

result = embedding.embed_documents(documents)

print(str(result))
```

Here, `embed_documents()` generates a vector representation for each document in the list.

So if we have three documents, we get three corresponding embedding vectors.

```
Documents
    ↓
Embedding Model
    ↓
Vector 1
Vector 2
Vector 3
```

### 3. OpenAI — Document Similarity

Once we have embeddings for multiple documents, we can compare them with a query to find the document that is **semantically most similar**.

```python
from langchain_openai import OpenAIEmbeddings
from dotenv import load_dotenv
from sklearn.metrics.pairwise import cosine_similarity
import numpy as np

load_dotenv()

embedding = OpenAIEmbeddings(model="text-embedding-3-large", dimensions=300)

documents = [
    "Virat Kohli is an Indian cricketer known for his aggressive batting and leadership.",
    "MS Dhoni is a former Indian captain famous for his calm demeanor and finishing skills.",
    "Sachin Tendulkar, also known as the 'God of Cricket', holds many batting records.",
    "Rohit Sharma is known for his elegant batting and record-breaking double centuries.",
    "Jasprit Bumrah is an Indian fast bowler known for his unorthodox action and yorkers.",
]

query = "tell me about bumrah"

doc_embeddings = embedding.embed_documents(documents)
query_embedding = embedding.embed_query(query)

scores = cosine_similarity([query_embedding], doc_embeddings)[0]

index, score = sorted(list(enumerate(scores)), key=lambda x: x[1])[-1]

print(query)
print(documents[index])
print("similarity score is:", score)
```

In this example, we first generate embeddings for all the documents and then generate an embedding for the query.

We use **cosine similarity** to compare the query embedding with each document embedding. The document with the highest similarity score is selected as the most relevant document.

The overall process is:

```
Documents → Document Embeddings
                         ↓
Query → Query Embedding → Cosine Similarity
                         ↓
                Most Similar Document
```

This is a basic example of how embeddings can be used for **semantic search**.

### 4. Google — Embed a Query

We can perform the same query embedding operation using Google’s embedding model.

```python
from langchain_google_genai import GoogleGenerativeAIEmbeddings
from dotenv import load_dotenv

load_dotenv()

embedding = GoogleGenerativeAIEmbeddings(
    model="models/embedding-001"
)

result = embedding.embed_query("Delhi is the capital of India")

print(result)
```

Here, `GoogleGenerativeAIEmbeddings` is initialized with Google's `models/embedding-001` model, and `embed_query()` converts the text into its vector representation.

### 5. Google — Embed Documents

Google’s embedding model can also generate embeddings for multiple documents.

```python
from langchain_google_genai import GoogleGenerativeAIEmbeddings
from dotenv import load_dotenv

load_dotenv()

embedding = GoogleGenerativeAIEmbeddings(model="models/embedding-001")

documents = [
    "Delhi is the capital of India",
    "Kolkata is the capital of West Bengal",
    "Paris is the capital of France",
]

result = embedding.embed_documents(documents)

print(result)
```

Here, `embed_documents()` converts each document into its corresponding vector representation.

The important methods we’ve seen so far are:

- embed_query() → creates an embedding for a single query.
- embed_documents() → creates embeddings for multiple documents.

### 6. Google — Document Similarity

We can also use Google’s embeddings to perform semantic similarity between a query and a collection of documents.

```python
from langchain_google_genai import GoogleGenerativeAIEmbeddings
from dotenv import load_dotenv
from sklearn.metrics.pairwise import cosine_similarity
import numpy as np

load_dotenv()

embedding = GoogleGenerativeAIEmbeddings(model="models/embedding-001")

documents = [
    "Virat Kohli is an Indian cricketer known for his aggressive batting and leadership.",
    "MS Dhoni is a former Indian captain famous for his calm demeanor and finishing skills.",
    "Sachin Tendulkar, also known as the 'God of Cricket', holds many batting records.",
    "Rohit Sharma is known for his elegant batting and record-breaking double centuries.",
    "Jasprit Bumrah is an Indian fast bowler known for his unorthodox action and yorkers.",
]

query = "tell me about bumrah"

doc_embeddings = embedding.embed_documents(documents)
query_embedding = embedding.embed_query(query)

scores = cosine_similarity([query_embedding], doc_embeddings)[0]

index, score = sorted(list(enumerate(scores)), key=lambda x: x[1])[-1]

print(query)
print(documents[index])
print("similarity score is:", score)
```

The process is the same as our OpenAI example: generate embeddings for the documents and query, calculate cosine similarity, and select the document with the highest similarity score.

This demonstrates that the same semantic-search workflow can be implemented with different embedding providers.

### 7. Hugging Face — Embed Documents Locally

Finally, we can generate embeddings locally using a Hugging Face embedding model.

```python
from langchain_huggingface import HuggingFaceEmbeddings

embedding = HuggingFaceEmbeddings(
    model_name="sentence-transformers/all-MiniLM-L6-v2"
)

documents = [
    "Delhi is the capital of India",
    "Kolkata is the capital of West Bengal",
    "Paris is the capital of France",
]

vector = embedding.embed_documents(documents)

print(str(vector))
```

Here, we use `HuggingFaceEmbeddings` with the `sentence-transformers/all-MiniLM-L6-v2` model.

The documents are passed to `embed_documents()`, which generates vector representations for them.

Unlike the previous hosted examples, this demonstrates how embeddings can be generated using a **local Hugging Face model**.

### What Did We Learn?

Across these examples, we used different embedding providers and operations:

```
                    Embedding Models
                           ↓
          ┌────────────────┼────────────────┐
          ↓                ↓                ↓
       OpenAI            Google        Hugging Face
          ↓                ↓                ↓
   Query/Documents    Query/Documents     Documents
          ↓                ↓
       Similarity        Similarity
```

We also learned two important embedding operations:

- **embed_query()** — Converts a query into a vector.
- **embed_documents()** — Converts multiple documents into vectors.

Once queries and documents are represented as vectors, we can compare them using **cosine similarity** to identify semantically similar content.

> **Embedding Models convert text into vectors, and those vectors can be compared to find semantically similar content.**

## Key Takeaways

- Models in LangChain: The Model component provides a uniform interface for working with different language and embedding models.
- Language Models: Language Models process, generate, and understand natural language.
- LLMs: Large Language Models are primarily used for general-purpose, free-form text generation.
- Chat Models: Chat Models are optimized for conversational applications and work with structured messages.
- LLMs vs Chat Models: LLMs generally use plain text input and output, while Chat Models work with structured conversational messages.
- Temperature: Temperature controls the randomness of a model’s output. Lower values produce more predictable responses, while higher values produce more creative responses.
- Open-Source Models: Open-source models can be downloaded, modified, fine-tuned, and deployed with greater control and customization.
- Open-Source vs Closed-Source: Open-source models provide more control and flexibility, while closed-source models are generally accessed through provider-managed platforms and APIs.
- Using Open-Source Models: Open-source models can be accessed through hosted inference APIs or run locally.
- Embedding Models: Embedding Models convert text into numerical vectors that represent semantic meaning.
- Semantic Similarity: Embeddings can be compared using similarity measures such as cosine similarity to find semantically related documents.

> **LangChain provides a consistent way to work with different language and embedding models, making it easier to build applications across multiple model providers.**

## Conclusion

In this part, we explored **Models in LangChain**, one of the core components used to build AI applications.

We started by understanding **Language Models**, including the difference between traditional **LLMs** and **Chat Models**. We then explored important model concepts such as **temperature** and saw how it affects the randomness and creativity of model responses.

We also looked at **open-source models**, their advantages and disadvantages, different ways to use them, and some popular models available through platforms such as Hugging Face.

Finally, we explored **Embedding Models** and learned how text can be converted into numerical vectors and compared using similarity measures such as cosine similarity.

Most importantly, we saw how LangChain provides a consistent interface for working with models from different providers, including **OpenAI, Anthropic, Google, and Hugging Face**.

> **Understanding models is essential for building LangChain applications because models provide the intelligence behind text generation, conversation, semantic search, and many other AI workflows.**

### What’s Next?

Now that we understand **Models in LangChain** and how different types of models work, it’s time to look at another important building block of LangChain applications: **Prompts**.

In the next part, we’ll explore **Prompts in LangChain**:

- What are Prompts? — Understand how prompts guide model responses.
- Dynamic & Reusable Prompts — Create prompt templates that can work with different inputs.
- Role-Based Prompting — Assign specific roles or behaviors to the AI.
- Few-Shot Prompting — Guide models by providing examples.
- Prompt Templates — Create structured and reusable prompts with variables.
- ChatPromptTemplates — Build prompts for conversational applications.
- Message Placeholders — Dynamically include chat history and lists of messages.

These concepts form the foundation for communicating effectively with language models and building more flexible AI applications.

In Part 4, we’ll explore prompts in LangChain and understand how to create **dynamic, reusable, role-based, and conversation-aware prompts**.

> **Series**: Generative AI using LangChain— Part 3 of 18

## Connect with me

**_Connect with me on_**[**_LinkedIn_**](https://www.linkedin.com/in/shubhamnagar234/)**_,_**[**_GitHub_**](https://github.com/shubhamnagar234)**_,_**[**_X (Twitter)_**](https://x.com/nagarshubham234)**_, or explore my_**[**_Portfolio_**](https://shubhamnagar234.vercel.app/)**_._**
