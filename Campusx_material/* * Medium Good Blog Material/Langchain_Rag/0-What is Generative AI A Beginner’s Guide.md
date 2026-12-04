---
title: What is Generative AI? A Beginner’s Guide — Part 0
author: Shubham Nagar
author_url: "https://medium.com/@shubhamnagar234"
published: 2026-09-15
source: Medium
source_url: "https://medium.com/@shubhamnagar234/what-is-generative-ai-a-beginners-guide-part-0-5bbc69ce5b92"
reading_time: 9 min read
---

# What is Generative AI? A Beginner’s Guide — Part 0

> A beginner-friendly introduction to Generative AI, foundation models, and the two perspectives of building with AI.

Generative AI is changing how we create, build, and interact with technology. Let’s understand the foundations before we start building applications with LangChain.

> You ask an AI assistant to explain a complex topic — and it generates an answer in seconds.
>
> You describe an idea — and an image appears.
>
> You give an AI coding tool a requirement — and it generates working code.
>
> You provide a document — and an AI system can summarize it, answer questions about it, or help you find information inside it.
>
> But how does AI generate all this new content?
>
> **The answer starts with Generative AI.**

## Overview

- _What is Generative AI?_
- _GenAI Impact Areas_
- _Is GenAI Successful?_
- _What are Foundation Models?_
- _User Perspective vs Builder Perspective_
- _The Builder’s Perspective_
- _The User’s Perspective_
- _Do we need to learn both?_
- _AI Engineer_
- _Key Takeaways_
- _Conclusion_
- _What’s Next?_

## What is Generative AI?

**Generative AI (GenAI)** is a type of artificial intelligence that creates new content — such as **text, images, music, or code** — by learning patterns from existing data and using those patterns to generate new content.

In simple terms, instead of only analyzing or predicting from existing information, Generative AI can **create something new** based on the patterns it has learned.

For example:

- Generate an answer to a question
- Create an image from a text description
- Generate or complete code
- Create music or other forms of content

![Generative AI (GenAI) is a subset of Deep Learning, which is part of Machine Learning and Artificial Intelligence.](https://miro.medium.com/v2/1*we6EWkxdm01kON8HXGOj9g.png)

_Generative AI (GenAI) is a subset of Deep Learning, which is part of Machine Learning and Artificial Intelligence._

## GenAI Impact Areas

Generative AI is not limited to one type of application. It is already being used across different industries and workflows to create content, assist people, and automate parts of everyday work.

Some of the major areas where GenAI is making an impact include:

### Customer Support

GenAI can assist with answering customer questions, handling common requests, and providing support through conversational interfaces.

### Content Creation

GenAI can help create different forms of content, including **text, images, and other creative outputs**.

### Education

GenAI can support learning by helping explain concepts, answer questions, summarize information, and provide personalized assistance.

### Software Development

GenAI can assist developers with tasks such as **code generation, code completion, debugging, and understanding code**.

![Four areas where Generative AI is making an impact: customer support, content creation, education, and software development.](https://miro.medium.com/v2/1*OmzmOJqlXkii1LPB0-G53A.png)

_Generative AI is transforming customer support, content creation, education, and software development._

## Is GenAI Successful?

A simple way to understand the impact of Generative AI is to look at it from a practical perspective.

- Does it solve real-world problems? YES
- Is it useful on a daily basis? YES
- Is it impacting the world economy? YES
- Is it creating new jobs? YES
- Is it accessible? YES

These questions highlight that Generative AI is not just a theoretical technology. It is already being considered and used across practical applications, everyday workflows, and different areas of work.

## What are Foundation Models?

Foundation models are **large-scale AI models pre-trained on massive, diverse datasets using self-supervised learning**. They act as a versatile **“engine” for Generative AI applications**.

These models develop a broad understanding of patterns from the data they are trained on. Because of this, they can be adapted — through **fine-tuning or prompting** — to perform different downstream tasks such as:

- Text generation
- Coding
- Image creation

At a high level:

> **Foundation models provide the underlying capabilities that can be adapted to build different Generative AI applications.**

There are two perspective of foundation models:

![Diagram showing foundation models connecting the user perspective and builder perspective.](https://miro.medium.com/v2/1*5K6pONezTexP2VJNUiN3lQ.png)

_Foundation models act as the underlying engine for a wide range of Generative AI applications._

## User Perspective vs Builder Perspective

Foundation models can be looked at from two different perspectives: the **User Perspective** and the **Builder Perspective**.

### User Perspective

From the User Perspective, the focus is on **using foundation models to build applications and solve real-world problems**.

The lists areas such as:

- Prompt Engineering
- Retrieval-Augmented Generation (RAG)
- AI Agents
- Vector Databases
- Fine Tuning

### Builder Perspective

From the Builder Perspective, the focus is on **understanding, training, optimizing, and improving foundation models**.

The lists areas such as:

- Reinforcement Learning from Human Feedback (RLHF)
- Pretraining
- Quantization
- Fine Tuning

![Diagram showing two perspectives of foundation models: User Perspective and Builder Perspective.](https://miro.medium.com/v2/1*CI0Lx92jYkWXX-NiA0u0vw.png)

_Two perspectives of working with foundation models: the User Perspective and the Builder Perspective._

> **There are two ways to look at foundation models — as someone who builds/improves the models and as someone who uses them to build applications.**

## The Builder’s Perspective

The **Builder’s Perspective** focuses on understanding what happens behind the foundation models — from their architecture and pretraining to optimization, fine-tuning, evaluation, and deployment.

Let’s look at the major areas involved.

### Transformer Architecture

Transformers are the underlying architecture behind many modern foundation models. Understanding this architecture provides the foundation for understanding how these models process and learn from data.

### Types of Transformers

Transformers can be broadly categorized into:

- Encoder Only (BERT)
- Decoder (GPT)
- Encoder & Decoder based (T5)

### Pretraining

Pretraining is the process of training a model on large-scale datasets before adapting it for specific tasks.

This involves areas such as:

- Training Objectives
- Tokenization Strategies
- Training Strategies
- Handling Strategies

### Optimization

Once a model is trained, optimization helps improve how efficiently it can be trained and used.

This includes:

- Training Optimization
- Model Compression
- Optimizing Inference

### Fine Tuning

Fine-tuning adapts a pretrained model for specific requirements or tasks.

This includes:

- Task specific tuning (RLHF)
- Instruction tuning (PEFT)
- Continual Pretraining

### Evaluation

Models need to be evaluated to understand how well they perform and whether they meet the requirements of the intended use case.

### Deployment

Finally, a trained and evaluated model needs to be deployed so that it can be used in real-world applications.

![Diagram showing the Builder’s Perspective of foundation models, covering Transformer architecture, pretraining, optimization, fine-tuning, evaluation, and deployment.](https://miro.medium.com/v2/1*eFXUUgSkbC9mmsFRF-c7uw.png)

_The Builder’s Perspective: from Transformer architecture and pretraining to optimization, fine-tuning, evaluation, and deployment._

> **A model builder works much closer to the foundation model itself — understanding its architecture, training it, optimizing it, fine-tuning it, evaluating it, and deploying it.**

## The User’s Perspective

The **User’s Perspective** focuses on using foundation models to build applications and work with their capabilities.

Instead of building or training a foundation model from scratch, the focus here is on understanding how to use existing models and the technologies around them.

There are several important areas to explore.

### Building Basic LLM Apps

The first step is learning how to build applications using existing Large Language Models (LLMs).

This includes understanding:

- Open Source vs Closed Source LLMs
- Using LLM APIs
- LangChain
- HuggingFace
- Ollama

### Prompt Engineering

Prompt Engineering focuses on designing effective prompts to get better results from LLMs.

### Retrieval-Augmented Generation (RAG)

RAG is another important area when building applications with foundation models, particularly when applications need to work with external information.

### Fine Tuning

Fine-tuning allows existing models to be adapted for specific requirements.

### Agents

Agents extend LLM-based applications by enabling them to work through more complex tasks and workflows.

### LLMOps

LLMOps focuses on the operational side of working with LLM-based applications.

### Miscellaneous

There are also other areas and techniques that don’t fall neatly into the categories above.

![Diagram showing the User’s Perspective, including building basic LLM apps, prompt engineering, RAG, fine-tuning, agents, LLMOps, and miscellaneous topics.](https://miro.medium.com/v2/1*1cf2u9bmgw3t420N71dVaA.png)

_The User’s Perspective: building applications with LLMs using APIs, LangChain, RAG, agents, and other tools and techniques._

## Do we need to learn both?

The **Builder’s Perspective** and the **User’s Perspective** cover different parts of the Generative AI ecosystem.

The Builder’s Perspective focuses on areas such as **Transformer Architecture, Pretraining, Optimization, Fine Tuning, Evaluation, and Deployment**.

The User’s Perspective focuses more on **building LLM applications, Prompt Engineering, RAG, Fine Tuning, Agents, LLMOps, and other application-focused areas**.

So, do you need to learn both?

**Not necessarily at the same depth.**

The depth you need depends on the role you want to pursue.

If your goal is to **build applications with existing foundation models**, the User’s Perspective becomes especially important. If your goal is to **build and improve foundation models themselves**, the Builder’s Perspective becomes much more important.

However, having an understanding of **both perspectives** can help you see the bigger picture and understand how the different parts of the Generative AI ecosystem fit together.

> **The goal is not to master everything at once, but to understand where your role fits in the Generative AI ecosystem.**

## AI Engineer

An **AI Engineer** works across the Generative AI ecosystem, connecting the **Builder’s Perspective** with the **User’s Perspective**.

The role involves understanding how foundation models work while also knowing how to use them to build practical AI applications.

The goal is not to master every topic at the same depth. Instead, it is to understand the different areas of Generative AI and know **where and how they fit together**.

![Diagram illustrating the AI Engineer’s position between the Builder’s Perspective and the User’s Perspective.](https://miro.medium.com/v2/1*6gycfwiamVlsxcztCytaOw.png)

_An AI Engineer connects the User and Builder perspectives to build and work with Generative AI systems._

## Key Takeaways

- Generative AI — Creates new content such as text, images, music, and code by learning patterns from existing data and mimicking human creativity.
- GenAI Impact Areas — Generative AI is being used across customer support, content creation, education, and software development.
- Foundation Models — Large-scale AI models pretrained on massive, diverse datasets that act as the underlying engine for Generative AI applications.
- User Perspective — Focuses on using foundation models to build applications through Prompt Engineering, RAG, AI Agents, Vector Databases, and Fine Tuning.
- Builder Perspective — Focuses on Transformer Architecture, Pretraining, Optimization, Fine Tuning, Evaluation, and Deployment.
- Transformer Architecture — Modern foundation models are built using Transformer architectures, including Encoder-only, Decoder, and Encoder & Decoder models.
- Building LLM Applications — The User Perspective includes working with Open Source and Closed Source LLMs, LLM APIs, LangChain, HuggingFace, and Ollama.
- RAG & Agents — Retrieval-Augmented Generation and Agents are important areas when building applications with foundation models.
- AI Engineer — An AI Engineer works across the Generative AI ecosystem, connecting the User and Builder perspectives.
- Learning Both Perspectives — You don’t need to master both perspectives at the same depth; the required depth depends on the role you want to pursue.

> **The goal is not to master everything at once, but to understand where your role fits in the Generative AI ecosystem.**

## Conclusion

Generative AI is no longer just a concept — it is becoming a practical part of how we build software, create content, learn, and solve real-world problems.

In this article, we started with the fundamentals of **Generative AI** and explored how **Foundation Models** provide the underlying capabilities for these applications. We also looked at the two perspectives of working with these models: the **Builder Perspective** and the **User Perspective**.

You don’t need to master every area at once. What matters is understanding the ecosystem, knowing where your role fits, and gradually building the skills needed for the applications you want to create.

In the next part, we’ll move from the broader Generative AI landscape to one of the key frameworks for building LLM applications:

> **_LangChain._**

### What’s Next?

Now that you understand what Generative AI is, how foundation models work, and the **User and Builder perspectives**, the next step is to understand how we can build applications powered by **Large Language Models (LLMs)**.

In the next post, we’ll move from the foundations of Generative AI to **LangChain**. You’ll learn:

- What is LangChain: What LangChain is and how it helps developers build applications powered by LLMs.
- Why We Need LangChain: Why modern LLM applications involve much more than simply sending prompts, including document ingestion, semantic search, embeddings, RAG, context management, and LLM orchestration.
- Semantic Search & Context-Aware AI: How semantic search retrieves relevant information and how retrieved context can be combined with a user query to generate better responses.
- Complete RAG Pipeline: How documents move through loading, text splitting, embeddings, vector storage, retrieval, prompt construction, and LLM processing.
- LangChain Ecosystem: The benefits of LangChain and what you can build with it, including chatbots, AI knowledge assistants, agents, workflow automation, and research helpers.

> **_Series_**_:_ Generative AI using LangChain — Part 0 of 18

## Connect with me

**_Connect with me on_**[**_LinkedIn_**](https://www.linkedin.com/in/shubhamnagar234/)**_,_**[**_GitHub_**](https://github.com/shubhamnagar234)**_,_**[**_X (Twitter)_**](https://x.com/nagarshubham234)**_, or explore my_**[**_Portfolio_**](https://shubhamnagar234.vercel.app/)**_._**
