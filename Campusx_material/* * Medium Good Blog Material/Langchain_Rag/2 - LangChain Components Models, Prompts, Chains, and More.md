---
title: "LangChain Components: Models, Prompts, Chains, and More — Part 2"
author: Shubham Nagar
author_url: "https://medium.com/@shubhamnagar234"
published: 2026-09-17
source: Medium
source_url: "https://medium.com/@shubhamnagar234/langchain-components-models-prompts-chains-and-more-part-2-e5a688a57260"
reading_time: 14 min read
---

# LangChain Components: Models, Prompts, Chains, and More — Part 2

> **A beginner-friendly guide to the core components that make LangChain applications possible.**

LangChain is not just a framework for calling an LLM.

When building real AI applications, we often need to work with **models, prompts, workflows, external knowledge, conversation context, and tools**. LangChain brings these pieces together through a set of reusable components.

In this part, we’ll break down the **core components of LangChain** and understand what each one does.

> _Imagine building an AI application where you need to switch between different LLM providers, create reusable prompts, connect multiple steps into a workflow, search through private documents, maintain conversation context, and let an AI system use external tools._
>
> _Building each of these pieces independently can quickly become complicated._
>
> **This is where LangChain’s components come into play.**

## Overview

- _Core Components of LangChain_
- _Models_
- _Prompts_
- _Chains_
- _Indexes_
- _Memory_
- _Agents_
- _Key Takeaways_
- _Conclusion_
- _What’s Next_

## Core Components of LangChain

LangChain is built around a set of core components that help developers construct complete AI applications. The main components are:

- Models — Interact with different AI models through a standardized interface.
- Prompts — Provide instructions and context to guide model behavior.
- Chains — Connect multiple AI components to create automated workflows.
- Indexes — Connect applications to external knowledge and enable semantic search.
- Memory — Maintain context across multiple interactions.
- Agents — Combine reasoning capabilities with external tools to perform tasks.

These components can be used individually or combined together to build more complex AI applications.

![Diagram showing the six core components of LangChain: Models, Prompts, Chains, Indexes, Memory, and Agents.](https://miro.medium.com/v2/1*7DZcd8X7pVom6t9t355Q5g.png)

_The six core components of LangChain: Models, Prompts, Chains, Indexes, Memory, and Agents._

> **Together, these components provide the building blocks for developing LLM-powered applications with LangChain.**

## Models

In LangChain, **models** are the core interface through which you interact with AI models.

They provide a standardized way to interact with different AI models such as **OpenAI, Claude, and Gemini**, helping developers avoid managing different API implementations for each provider.

### Types of Models in LangChain

In LangChain, the two most important categories are:

- Language Models (LLMs)
- Embedding Models

These models solve different problems and are often combined to build intelligent AI systems.

This diagram illustrates the two primary categories of models used in modern AI applications.

![Diagram showing two types of models in LangChain: Language Models that transform text input into text output, and Embedding Models that transform text into vector representations used for semantic search.](https://miro.medium.com/v2/1*at65lDPoYYWRAKIpcnddwQ.png)

_The two primary categories of models in LangChain: Language Models (LLMs) and Embedding Models._

> **Language Models generate and understand text, while Embedding Models convert text into numerical representations that capture semantic meaning.**

### Language Models (LLMs)

Language Models (LLMs) are used to **understand natural language and generate text**.

In LangChain, they can be used for tasks such as:

- Answering questions
- Summarizing text
- Generating content
- Writing code
- Reasoning over information

The basic workflow is:

> **Text Input → LLM → Text Output**

Some examples of language models are: **GPT-4, Claude, Gemini, Llama, and Mistral**.

LLMs can be used to build applications such as:

- Chatbots
- Coding assistants
- Content generation tools
- AI tutors
- Question-answering systems

> **Language Models take text as input and generate text as output, making them a core building block for many AI applications.**

### Embedding Models

Embedding models convert text into **numerical vector representations** that capture the semantic meaning of the text.

Unlike Language Models, which generate text, embedding models transform text into vectors that can be compared based on their meaning.

The basic workflow is:

> **Text Input → Vector Embedding**

Embedding models are commonly used for:

- Semantic Search — Finding information based on meaning rather than exact keywords.
- Similarity Matching — Comparing texts based on their semantic similarity.
- Recommendations — Finding content that is semantically related.
- RAG — Retrieving relevant information from external knowledge before generating a response.

For example, traditional keyword search may look for an exact word match, while semantic search uses embeddings to understand the **meaning and context** of the query, resulting in more relevant results.

Embedding models are therefore an important **backbone of Retrieval-Augmented Generation (RAG)** systems.

> **Embedding models convert text into vectors that capture semantic meaning, making them essential for semantic search and RAG applications.**

### Using OpenAI and Anthropic Without LangChain

Without LangChain, developers can interact with AI models directly through the APIs provided by model providers such as **OpenAI** and **Anthropic**.

This means the application needs to handle the provider-specific API implementation manually.

For example, when working directly with these providers, developers may need to manage:

- API client setup
- Prompt formatting
- Message structures
- Model configuration
- Request and response handling
- Error handling

This approach works, but it becomes more difficult as an application grows or needs to support multiple model providers.

![Diagram showing an application directly interacting with OpenAI and Anthropic APIs through separate provider-specific implementations.](https://miro.medium.com/v2/1*bSqPwtd61xhM0ykgUkfUpw.png)

_Direct interaction with OpenAI and Anthropic APIs requires applications to handle provider-specific implementations._

### The Problem Without LangChain

Different AI providers have different APIs, request formats, response structures, and configuration patterns.

As a result, switching from one provider to another can require changes throughout the application. This can lead to:

- Vendor Lock-In — Application code becomes closely tied to a specific provider.
- Boilerplate Code — Developers repeatedly handle provider-specific API details.
- Maintenance Overhead — Changes in APIs or application requirements can require additional code changes.
- Difficult Provider Switching — Moving between providers becomes more complicated.

> **Direct API integration gives you control, but managing different provider-specific implementations can make AI applications harder to maintain and switch between models.**

### Using OpenAI and Anthropic With LangChain

LangChain acts as a **unified abstraction layer** over multiple LLM providers.

Instead of learning and managing a separate SDK for every provider, developers can use a **common interface** to interact with different models.

![Diagram showing LangChain as an abstraction layer between an application and multiple LLM providers, including OpenAI and Anthropic.](https://miro.medium.com/v2/1*x1H49ovBn7zwf4vUOAQRhA.png)

_LangChain provides a unified abstraction layer for interacting with multiple LLM providers._

### Unified API

LangChain provides a common interface such as `model.invoke()`, which works consistently across different providers, including:

- OpenAI
- Anthropic
- Gemini
- Ollama
- Hugging Face
- Groq
- Together AI

This means the application can interact with different models without having to rewrite the entire integration for each provider.

### Advantages

Using this abstraction provides several benefits:

- Cleaner Code — LangChain removes repetitive boilerplate code.
- Easy Provider Switching — Models can be switched with minimal code changes.
- Standardized Interfaces — Consistent APIs are available for chat models, embeddings, memory, agents, and retrieval systems.
- Faster Development — Developers can focus on application logic instead of provider-specific SDK differences.

> **LangChain provides a common interface that makes it easier to work with different AI model providers and switch between them.**

## Prompts

In LangChain, a **prompt** is the set of instructions or context provided to a Large Language Model (LLM) to guide its response.

Prompts help define **what the model should do and how it should respond**. In LangChain, prompts can also be made reusable and adapted for different tasks.

LangChain supports techniques such as:

- Dynamic & Reusable Prompts — Use variables inside prompt templates so the same prompt can be reused with different inputs.
- Role-Based Prompting — Assign a specific role or behavior to the AI before generating a response.
- Few-Shot Prompting — Provide examples to the model before asking it to perform a task.

![Diagram showing a user providing a prompt to an LLM, which processes the instructions and generates a response.](https://miro.medium.com/v2/1*C-yGj2dILdQzb6miw1i91Q.png)

_Prompts provide instructions and context to guide the behavior of a Large Language Model._

> **A prompt provides the instructions and context that guide an LLM toward the desired response.**

### 1. Dynamic & Reusable Prompts

Dynamic prompting uses **variables inside prompts**, allowing the same prompt template to be reused with different inputs.

Instead of writing a new prompt every time the input changes, we can create a reusable template and provide different values when using it.

For example, we can create a reusable prompt template with variables for the **topic**, **style**, and **length**:

```python
from langchain_core.prompts import PromptTemplate

prompt = PromptTemplate.from_template(
    'Summarize {topic} in {style} tone with {length} details.'
)

print(
    prompt.format(
        topic='LangChain',
        style='friendly',
        length='detailed'
    )
)
```

The variables are replaced with actual values when the prompt is formatted.

The resulting prompt becomes:

```
Summarize LangChain in friendly tone with detailed details.
```

This same template can be reused with different values for `topic`, `style`, and `length` without rewriting the entire prompt.

So instead of creating separate `PromptTemplate` code blocks, write it like this:

```python
print(
    prompt.format(
        topic='Machine Learning',
        style='simple',
        length='beginner-friendly'
    )
)
```

produces**:**

```
Summarize Machine Learning in simple tone with beginner-friendly details.
```

or:

```
prompt.format(
    topic='Neural Networks',
    style='simple',
    length='beginner-friendly'
)
```

produces**:**

```
Summarize Neural Networks in simple tone with beginner-friendly details.
```

This makes prompts more **flexible, reusable, and easier to manage** when building AI applications.

![Code example showing LangChain PromptTemplate with topic, style, and length variables, followed by the formatted prompt output for LangChain.](https://miro.medium.com/v2/1*7ktrg9h6r1zj2Prri2UK4g.png)

_Dynamic and reusable prompts use variables to create flexible prompt templates that can be formatted with different inputs._

> **Dynamic and reusable prompts allow one prompt template to handle different inputs without rewriting the prompt each time.**

### 2. Role-Based Prompting

Role-based prompting assigns a **specific role or behavior to the AI before generating a response**. This helps guide the model’s behavior based on the role provided.

For example, we can define a `ChatPromptTemplate` with two types of messages:

- System — Defines the role or behavior of the AI.
- User — Provides the actual task or topic.

```
# Define the ChatPromptTemplate using from_template
chat_prompt = ChatPromptTemplate.from_template([
    ("system", "Hi you are a experienced {profession}"),
    ("user", "Tell me about {topic}"),
])

# Format the prompt with the variable
formatted_messages = chat_prompt.format_messages(
    profession="Data Scientist",
    topic="Machine Learning"
)Here, the system message establishes the AI’s role as an expert Python tutor, while the user message provides the task.
```

The variables `{profession}` and `{topic}` are replaced with the values provided when formatting the prompt.

The resulting messages are:

```
[
    {'role': 'system', 'content': 'Hi you are a experienced Data Scientist'},
    {'role': 'user', 'content': 'Tell me about Machine Learning'}
]
```

![Code example using ChatPromptTemplate with a system message defining an experienced Data Scientist role and a user message asking about Machine Learning, followed by the formatted messages.](https://miro.medium.com/v2/1*ZlWias2m-s3nCjlW09esaQ.png)

_Role-based prompting defines the AI’s role and uses a user message to provide the topic or task._

> **Role-based prompting uses a system message to define the AI’s role and a user message to provide the task.**

### 3. Few-Shot Prompting

Few-shot prompting provides **examples to the model before asking it to perform a task**. These examples help the model understand the expected pattern and apply it to a new input.

For example, we can provide several customer support tickets along with their categories. The model can then use these examples to classify a new ticket.

```
# Step 1: Define examples
examples = [
    {"input": "I was charged twice for my subscription this month.", "output": "Billing Issue"},
    {"input": "The app crashes every time I try to log in.", "output": "Technical Problem"},
    {"input": "Can you explain how to upgrade my plan?", "output": "General Inquiry"},
    {"input": "I need a refund for a payment I didn’t authorize.", "output": "Billing Issue"},
]

# Step 2: Create an example template
example_template = """
Ticket: {input}
Category: {output}
"""

# Step 3: Build the few-shot prompt template
few_shot_prompt = FewShotPromptTemplate(
    examples=examples,
    example_prompt=PromptTemplate(
        input_variables=["input", "output"],
        template=example_template
    ),
    prefix="""Classify the following customer support tickets into one of the categories:
'Billing Issue', 'Technical Problem', or 'General Inquiry'.\n\n""",
    suffix="\nTicket: {user_input}\nCategory:",
    input_variables=["user_input"],
)
```

The examples show the model how different types of tickets map to their corresponding categories. When a new ticket is provided, the model can use those examples as a reference.

For example:

```
Classify the following customer support tickets into one of the categories:
'Billing Issue', 'Technical Problem', or 'General Inquiry'.

Ticket: I was charged twice for my subscription this month.
Category: Billing Issue

Ticket: The app crashes every time I try to log in.
Category: Technical Problem

Ticket: Can you explain how to upgrade my plan?
Category: General Inquiry

Ticket: I need a refund for a payment I didn’t authorize.
Category: Billing Issue

Ticket: I am unable to connect to the internet using your service.
Category: Technical Problem
```

![Code example showing a FewShotPromptTemplate with customer support ticket examples mapped to Billing Issue, Technical Problem, and General Inquiry categories, followed by a new ticket classification.](https://miro.medium.com/v2/1*UgLuQcBZzww1V6sM8w8JJw.png)

_Few-shot prompting provides examples of customer support tickets and their categories before classifying a new ticket._

> **Few-shot prompting teaches the model the expected pattern by providing examples before the actual task.**

## Chains

Chains are the **namesake component of LangChain** and enable the creation of complex pipelines.

A LangChain chain is a workflow that connects multiple AI components, where the **output of one component becomes the input for the next**. This allows us to create automated **sequential, parallel, and conditional** data-processing pipelines.

For example, instead of performing every step manually, we can connect multiple steps together:

> **Input → Component 1 → Component 2 → Component 3 → Final Output**

![Diagram showing a LangChain chain as a pipeline where the output of one component becomes the input of the next component.](https://miro.medium.com/v2/1*RFkgfcdkBc34DqspgNfOJw.png)

_Chains connect multiple AI components together to create automated workflows._

LangChain supports three important types of chains:

- Sequential Chains — Process tasks step-by-step.
- Parallel Chains — Run multiple tasks at the same time and combine their results.
- Conditional Chains — Make decisions based on conditions and follow different paths.

> **A chain connects multiple AI components into a workflow, allowing complex tasks to be broken into smaller, connected steps.**

### Sequential Chains

A **Sequential Chain** processes tasks **step-by-step**, where the output of one component becomes the input for the next component. This allows multiple tasks to be connected together into a single workflow.

For example, an English article can be processed through multiple steps:

**Text → Translate → Summarize → Final Output**

Each step takes the result from the previous step and passes it to the next one.

![Diagram showing a sequential workflow where an English article is first translated into Hindi, then summarized into a shorter final output.](https://miro.medium.com/v2/1*8HEbI6v_HWCZ8_uhYn2Qwg.png)

_Sequential Chain processes an article step-by-step by translating it and then summarizing the translated content._

> **A Sequential Chain connects tasks step-by-step, where the output of one step becomes the input for the next.**

### Parallel Chains

A **Parallel Chain** runs multiple tasks at the same time and then combines their results into a single output. This is useful when different parts of the same input can be processed independently.

For example, when analyzing product reviews, we can use separate LLMs to extract the **pros** and **cons** at the same time:

> **Product Reviews → LLM 1 → Pros**  
>  **Product Reviews → LLM 2 → Cons**  
>  **Pros + Cons → Merged Results**

This allows both tasks to run independently before their results are combined.

![Diagram showing product reviews being processed by two LLMs in parallel, with one extracting pros and the other extracting cons, followed by merging the results.](https://miro.medium.com/v2/1*Gum5nitPsXRiQ2u9B27B2Q.png)

_Parallel Chains process different tasks simultaneously and combine their results into a single output._

> **A Parallel Chain runs multiple independent tasks at the same time and combines their results into a single output.**

### Conditional Chains

A **Conditional Chain** makes decisions based on conditions and follows different paths depending on the input or result.

For example, a customer feedback workflow can take different actions depending on whether the feedback is positive or negative:

**Customer Feedback → Check Condition**

- Positive feedback → Send Thank You Message
- Negative feedback → Send Support Email

This allows the workflow to automatically choose the appropriate path based on the result.

![Diagram showing customer feedback entering a conditional workflow, with positive feedback leading to a thank-you message and negative feedback leading to a support email.](https://miro.medium.com/v2/1*JChPiJWb8PIfCoR3xfR0nA.png)

_Conditional Chains choose different paths based on whether the customer feedback is positive or negative._

> **A Conditional Chain uses conditions to decide which path a workflow should follow.**

## Indexes

Indexes connect your application to **external knowledge** such as PDFs, websites, or databases.

They use components such as **Document Loaders, Text Splitters, Vector Stores, and Retrievers** to enable semantic search over private data that the base model was not trained on.

This allows an AI application to work with information outside the model’s original training data and retrieve relevant information when needed.

![Diagram showing indexes connecting external knowledge such as PDFs, websites, and databases with document loaders, text splitters, vector stores, and retrievers for semantic search.](https://miro.medium.com/v2/1*xcc5hfkxG4VRWNW25MDgnQ.png)

_Indexes connect LangChain applications to external knowledge and enable semantic search over private data._

> **Indexes connect AI applications to external knowledge and enable semantic search over data that the base model was not trained on.**

## Memory

LLM API calls are **stateless**. This means that each interaction is treated independently unless the application provides the previous conversation context.

LangChain provides **memory components**, such as `ConversationBufferMemory`, to maintain context across multiple interactions. This enables applications to build more effective **conversational chatbots**.

For example, in a chatbot conversation, memory allows the application to retain previous messages so that later interactions can continue with the relevant context.

![Diagram illustrating how LangChain memory maintains previous conversation messages so a chatbot can use context across multiple interactions.](https://miro.medium.com/v2/1*XzA3GZY1m9tUal3-HahcEw.png)

_LangChain memory components maintain conversation context across multiple interactions._

### Types of Memory

LangChain provides different types of memory for different use cases:

- ConversationBufferMemory — Stores a transcript of recent messages. It is useful for short chats but can grow large quickly.
- ConversationBufferWindowsMemory — Keeps only the last N interactions to avoid excessive token usage.
- Summarizer-BasedMemory — Periodically summarizes older chat segments to maintain a condensed memory footprint.
- Custom Memory — Allows specialized state to be stored for advanced use cases, such as user preferences or key facts.

> **Memory allows LangChain applications to maintain context across multiple interactions, making conversational AI more effective.**

## Agents

Agents represent an **evolution of chatbots**.

Unlike a traditional chatbot that primarily generates text in response to a user, agents combine **reasoning capabilities with access to external tools**. This allows them to perform actions and solve problems step-by-step rather than simply generating text.

For example, an agent can work with external tools such as:

- Calculators — Perform calculations.
- Web Search APIs — Retrieve information from external sources.

The agent can determine when these tools are needed, use them as part of its workflow, and then produce a final response.

![Diagram showing an AI agent combining an LLM with external tools.](https://miro.medium.com/v2/1*CIYWdtzSWanMGyVDUeWtqw.png)

_An AI agent combines an LLM with external tools to perform actions and solve problems._

> **Agents combine reasoning with external tools, allowing AI systems to perform actions and solve problems step-by-step.**

## Key Takeaways

- Models — Provide the core interface for interacting with different AI models through a standardized interface.
- Language Models (LLMs) — Understand natural language and generate text for tasks such as question answering, summarization, coding, and reasoning.
- Embedding Models — Convert text into numerical vector representations that capture semantic meaning, making them useful for semantic search and RAG.
- Prompts — Provide instructions and context to guide an LLM’s response.
- Dynamic & Reusable Prompts — Use variables inside prompt templates so the same prompt can be reused with different inputs.
- Role-Based Prompting — Assign a specific role or behavior to the AI before generating a response.
- Few-Shot Prompting — Provide examples to the model before asking it to perform a task.
- Chains — Connect multiple AI components into automated workflows using sequential, parallel, or conditional processing.
- Indexes — Connect applications to external knowledge such as PDFs, websites, and databases, enabling semantic search over private data.
- Memory — Maintain context across multiple interactions, enabling more effective conversational applications.
- Agents — Combine reasoning capabilities with external tools to perform actions and solve problems step-by-step.

> **LangChain’s core components provide the building blocks needed to connect models, prompts, workflows, external knowledge, memory, and tools into complete AI applications.**

## Conclusion

LangChain’s core components provide the building blocks needed to develop applications powered by Large Language Models.

We started with **Models**, which provide a standardized interface for interacting with different AI models. We then explored **Prompts** and how dynamic, role-based, and few-shot prompting can guide model behavior.

Next, we looked at **Chains**, which connect multiple components into sequential, parallel, and conditional workflows. We also explored **Indexes** for connecting applications to external knowledge, **Memory** for maintaining context across interactions, and **Agents** for combining reasoning capabilities with external tools.

The important thing to remember is that these components do not work in isolation. They can be combined to create complete AI workflows — for example, an application can use models and prompts together, retrieve information through indexes, maintain conversation context with memory, and use agents and tools to perform tasks.

> **Understanding these core components gives you the foundation for building more advanced applications with LangChain.**

### What’s Next?

Now that we understand the **core components of LangChain**, it’s time to take a deeper look at **Models** — one of the most important components in the framework.

In the next part, we’ll explore:

- Language Models — Understand how language models process and generate text.
- LLMs vs Chat Models — Learn the difference between traditional LLMs and newer chat models.
- Temperature — Understand how temperature controls the randomness and creativity of model responses.
- Open-Source Models — Explore open-source models, their advantages, limitations, and different ways to use them.
- Embedding Models — Learn how text is converted into numerical vectors for semantic search and comparison.

We’ll also work with different model providers and explore how to use **OpenAI, Anthropic, Google, Hugging Face, and local models** through LangChain.

In Part 3, we’ll dive deeper into LangChain Models and learn how to work with different language and embedding models.

> **Series:** Generative AI using LangChain — Part 2 of 18

## Connect with me

**_Connect with me on_**[**_LinkedIn_**](https://www.linkedin.com/in/shubhamnagar234/)**_,_**[**_GitHub_**](https://github.com/shubhamnagar234)**_,_**[**_X (Twitter)_**](https://x.com/nagarshubham234)**_, or explore my_**[**_Portfolio_**](https://shubhamnagar234.vercel.app/)**_._**
