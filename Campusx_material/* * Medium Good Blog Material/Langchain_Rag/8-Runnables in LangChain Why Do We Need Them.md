---
title: "Runnables in LangChain: Why Do We Need Them? — Part 8"
author: Shubham Nagar
author_url: "https://medium.com/@shubhamnagar234"
published: 2026-09-23
source: Medium
source_url: "https://medium.com/@shubhamnagar234/runnables-in-langchain-why-do-we-need-them-part-8-b1f1e8f7b236"
reading_time: 20 min read
---

# Runnables in LangChain: Why Do We Need Them? — Part 8

> A beginner-friendly introduction to Runnables, their purpose, and how they simplify the way LangChain components work together.

So far in this series, we have learned how LangChain helps us build LLM applications using different components such as **prompts, models, output parsers, and chains**.

We have also seen how Chains can connect these components to create **simple, sequential, parallel, and conditional workflows**.

But as our applications become more complex, another question appears:

> **How do all these different components communicate with each other in a consistent way?**
>
> **This is where Runnables come into the picture.**

Runnables provide a structured and modular way to define, execute, and manage different tasks within an AI workflow. They allow components such as models, prompts, retrievers, and custom logic to be connected and reused more easily.

In this part, we will first understand **why Runnables are needed**, how the traditional approach works, what problems it creates, and how Runnables provide a more consistent way to build AI workflows.

## A Small Story Before We Start

Imagine you are building an AI application.

You have:

- A Prompt to provide instructions
- An LLM to generate the response
- An Output Parser to process that response
- A Retriever to fetch relevant information
- Some custom Python logic to handle application-specific tasks

At first, connecting these components seems straightforward.

But as the application grows, more components need to communicate with each other.

> You start writing different pieces of code to connect them.
>
> One component expects a string.
>
> Another returns a message.
>
> Another expects a dictionary.
>
> Another has its own way of being invoked.
>
> Soon, the simple workflow becomes harder to manage.

This leads to an important question:

> **Can we have a common way for different LangChain components to work together?**

That’s the problem Runnables are designed to address.

## Overview

- _Recap: Building LLM Applications_
- _Why Do Runnables Exist?_
- _A Simple LLM Application_
- _Problems with the Traditional Approach_
- _What Are Runnables?_
- _Basics of Runnables_
- _Why Do We Need Runnables?_
- _Runnable Code Demo_
- _Understanding the Runnable Concept_
- _Different Types of Chains_
- _Understanding Chains with a Fake LLM_
- _Building a Runnable System from Scratch_
- _Key Takeaways_
- _Conclusion_
- _What’s Next?_

## Recap: Building LLM Applications

Before understanding Runnables, let’s quickly recap how we have been building LLM applications so far.

In the previous parts of this series, we learned that an LLM application is usually built by connecting different components together.

For example, a simple application can have:

- Prompt — provides instructions to the model.
- LLM — generates the response.
- Output Parser — converts the model response into a usable format.
- Retriever — retrieves relevant information when working with external knowledge.
- Custom Logic — performs application-specific processing.

A simple workflow can look like this:

```
User Input
    ↓
Prompt
    ↓
LLM
    ↓
Output Parser
    ↓
Final Output
```

As we saw in **Part 7**, these components can also be connected into different types of workflows, such as **Simple, Sequential, Parallel, and Conditional Chains**.

So far, this approach works well for smaller applications.

But as we start combining more components and building more complex workflows, we need a **consistent way for these components to communicate and work together**.

That brings us to the main question of this part:

> **Why do we need Runnables when Chains already help us connect components?**

## Why Do Runnables Exist?

At this point, you might be wondering:

> **If Chains already allow us to connect different LangChain components, why do we need Runnables?**

This is an important question.

Chains can connect components together, but as applications become more complex, we need a more **consistent and flexible way** to work with different components.

For example, an application might use:

- Prompt templates
- Language models
- Output parsers
- Retrievers
- Tools
- Custom application logic

Instead of having different ways to connect and interact with each component, Runnables provide a **common interface** that makes these components easier to combine and manage.

### 1. Integration of Components

Runnables make it easier to integrate different LangChain components such as **prompt templates, parsers, and retrievers** into an application.

This allows different building blocks to work together within the same workflow.

### 2. Standardization

Different components can follow a **common way of interacting**.

This standardization makes it easier to connect components without having to handle completely different interfaces for each one.

### 3. Flexibility

Runnables make it easier to create and modify workflows by connecting different components together.

As the application grows, we can compose these building blocks into more complex workflows while keeping the underlying code manageable.

### 4. Support for Different Workflows

Runnables can be used to build different kinds of workflows, including:

- Sequential workflows — components execute one after another.
- Parallel workflows — multiple components can execute independently.
- Conditional workflows — different components can execute depending on a condition.

We will explore the specific Runnable types used to build these workflows in **Part 9**. For now, the important thing is to understand that Runnables provide the underlying building blocks for composing these workflows.

> **Runnables exist to provide a standardized, flexible, and composable way to connect different LangChain components.**

Now that we understand **why Runnables are needed**, let’s look at a simple LLM application and see how we traditionally connect components before introducing Runnables.

## A Simple LLM Application

Before introducing Runnables, let’s look at a simple LLM application and see how we can connect a **Prompt Template** with an **LLM**.

For this example, we will build a small application that asks an LLM to generate a **catchy blog title** based on a topic provided by the user.

The workflow is straightforward:

```
User Input
    ↓
PromptTemplate
    ↓
LLM
    ↓
Generated Blog Title
```

### Let’s Build It

Here is the implementation from the project’s `simple_llm.py` file:

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from dotenv import load_dotenv

load_dotenv()

# Initialize the LLM
llm = OpenAI(model_name="gpt-4o-mini", temperature=0.7)

# Create a Prompt Template
prompt = PromptTemplate(
    input_variables=["topic"],
    template="Suggest a catchy blog title about  {topic}.",
)

# Define the input
topic = input("Enter the topic: ")

# Format the prompt manually using PromptTemplate
formatted_prompt = prompt.format(topic=topic)

# Call the LLM Directly
blog_title = llm.predict(formatted_prompt)

# Print the output
print("Generated Blog Title: ", blog_title)
```

This code follows a simple sequence of steps:

**1. Load the environment**

```
load_dotenv()
```

This loads the environment variables required by the application.

**2. Initialize the LLM**

```
llm = OpenAI(model_name="gpt-4o-mini", temperature=0.7)
```

Here, we initialize the OpenAI LLM with a temperature of `0.7`.

**3. Create a Prompt Template**

```
prompt = PromptTemplate(
    input_variables=["topic"],
    template="Suggest a catchy blog title about  {topic}.",
)
```

The prompt contains a variable called `{topic}`. This allows us to provide different topics without changing the prompt itself.

**4. Take input from the user**

```
topic = input("Enter the topic: ")
```

The application asks the user for a topic.

For example:

```
Enter the topic: Artificial Intelligence
```

**5. Format the prompt**

```
formatted_prompt = prompt.format(topic=topic)
```

The `{topic}` variable is replaced with the value provided by the user.

The resulting prompt becomes something like:

```
Suggest a catchy blog title about Artificial Intelligence.
```

**6. Call the LLM**

```
blog_title = llm.predict(formatted_prompt)
```

The formatted prompt is then passed directly to the LLM, which generates a blog title.

**7. Print the result**

```python
print("Generated Blog Title: ", blog_title)
```

Finally, the generated title is displayed to the user.

The complete implementation in the project follows this manual flow: creating the prompt, formatting it with the input, and then calling the LLM directly.

### Example Output

If we provide:

```
Enter the topic: Artificial Intelligence
```

the model might generate:

```
Generated Blog Title: The Future of Artificial Intelligence: How AI Is Changing the World
```

The exact title will vary because it is generated by the LLM.

### What Is Important Here?

The application works, but notice that **we are manually connecting the components**.

We explicitly:

1. Format the prompt.
2. Pass the formatted prompt to the LLM.
3. Receive the response.
4. Store the response.

For a small application, this is perfectly manageable.

But imagine an application where we have:

```
Prompt
   ↓
LLM
   ↓
Parser
   ↓
Retriever
   ↓
Another Prompt
   ↓
Another LLM
   ↓
Custom Python Logic
```

As the number of components increases, manually managing how data moves between them can become increasingly difficult.

And this is exactly where the motivation for **Runnables** becomes important.

> **Our simple LLM application works, but we are responsible for manually connecting each component. As workflows become more complex, we need a more consistent way to compose these components.**

## Problems with the Traditional Approach

The simple LLM application we just built works well for a small task.

We created a prompt, formatted it manually, passed it to the LLM, and received the result.

But as our application grows, this approach starts becoming difficult to manage.

### 1. Manual Data Flow

In the `simple_llm.py` example, we manually format the prompt:

```
formatted_prompt = prompt.format(topic=topic)
```

and then manually pass the formatted prompt to the LLM:

```
blog_title = llm.predict(formatted_prompt)
```

So, we are responsible for deciding **what goes into each component and how the output moves to the next component**.

For a simple application, this is fine.

But with more components, we may end up managing many such connections ourselves.

### 2. Different Components Have Different Interfaces

As an application becomes more complex, we might combine:

```
Prompt
   ↓
LLM
   ↓
Output Parser
   ↓
Retriever
   ↓
Another LLM
```

Each component performs a different job and may have different input and output expectations.

This makes it important to have a **consistent way of connecting these components**.

### 3. Older Chain Abstractions Can Become Harder to Compose

LangChain provided higher-level Chain abstractions to simplify some of this work.

For example, the project contains an `LLMChain` implementation:

```
chain = LLMChain(llm=llm, prompt=prompt)

output = chain.run(topic)
```

Here, the prompt and LLM are wrapped inside an `LLMChain`, so we no longer have to manually format the prompt and call the model ourselves.

This is an improvement over manually connecting the steps.

However, as workflows become more complex, we need a more general and consistent abstraction that can work across different types of components.

### 4. Complex Workflows Need More Flexibility

Consider a RAG application.

The project includes a `RetrievalQA` example that combines:

- Document loading
- Text splitting
- Embeddings
- FAISS vector storage
- Retrieval
- An LLM
- Question answering

The code creates a `RetrievalQA` chain after setting up these components.

This demonstrates how specialized Chain abstractions can package common workflows.

But as applications evolve, we may want to combine components in ways that don’t fit neatly into one predefined Chain abstraction.

This creates the need for something **more modular and composable**.

### So, What Do We Actually Need?

Instead of having different abstractions for different workflows, we want a common building block that can represent different components and allow them to be connected consistently.

Conceptually:

```
Traditional Approach

Prompt → manually connect → LLM → manually connect → Parser
                         ↓
                  more custom logic
                         ↓
                    more wiring
```

We want something closer to:

```
Runnable
   ↓
Runnable
   ↓
Runnable
   ↓
Runnable
```

Each component follows a common way of interacting, making the overall workflow easier to compose and manage.

> **The problem is not that the traditional approach cannot build LLM applications. The problem is that manually managing increasingly complex component interactions becomes harder to maintain and compose.**

This is the motivation for **Runnables**.

## What Are Runnables?

In LangChain, **Runnables** provide a structured and modular way to **define, execute, and manage tasks within a pipeline**.

A Runnable can encapsulate different parts of an AI application, such as:

- Models
- Tools
- Chains
- Custom logic

Because these components can be represented as Runnables, they can be **reused and composed** together to build larger workflows.

Instead of treating every component as something that needs a different way of connecting, Runnables give us a common building block for creating pipelines.

For example, a workflow can conceptually look like:

```
Input
  ↓
Prompt
  ↓
Model
  ↓
Output Parser
  ↓
Output
```

Each part can act as a building block within the workflow.

This becomes particularly useful when building complex AI applications. Rather than writing one large piece of code, we can break the application into **smaller, manageable units** and compose them together.

This gives us two important ideas:

- Reusable — a Runnable component can be used in different parts of an application.
- Composable — multiple Runnable components can be connected together to create a larger workflow.

So, at a high level:

```
Runnable
   ↓
Reusable Building Block
   ↓
Compose with Other Runnables
   ↓
Build Larger Workflows
```

![Minimal isometric illustration of colorful LEGO-style building blocks scattered on a white background, representing composable Runnables used to build workflows in LangChain.](https://miro.medium.com/v2/1*Dw_ssM9YF3s1ibvEWYpD3g.png)

_Runnables in LangChain — Composable building blocks for creating AI workflows._

## Alt Text

> **A Runnable is a reusable and composable building block that helps us connect and manage different components of a LangChain workflow.**

## Basics of Runnables

A **Runnable** in LangChain can be thought of like a **common plug** that allows different parts of an AI system to work together easily.

Just like a common plug allows different devices to connect to a power source without needing a completely different connection for every device, Runnables provide a common way for different LangChain components to interact.

For example, components such as:

- Prompt
- Language Model
- Retriever
- Other LangChain components

can communicate with each other when they follow the Runnable interface.

The important idea is that we don’t need to worry about the internal details of how each component works. Instead, we can treat these components as **building blocks** and connect them together.

For example:

```
Prompt
   ↓
Runnable
   ↓
Language Model
   ↓
Runnable
   ↓
Retriever
```

This approach saves time and effort because we don’t have to write completely different integration logic every time we want two components to work together.

Instead, we can compose them as reusable building blocks:

```
Building Block + Building Block + Building Block
                    ↓
              AI Workflow
```

This makes it easier to build and manage larger AI workflows while keeping individual components modular and reusable.

### But Didn’t Chains Already Do This?

This brings us to an important question.

In the previous part, we learned that **Chains** allow us to connect different components and create workflows.

So, if Chains already help components work together:

> **What is the need for Runnables?**

This is exactly the question we need to answer next.

The key difference is that **Runnables provide a more general and standardized abstraction for composing components**, rather than relying only on specialized Chain abstractions.

> **Runnables act as common building blocks that make it easier for different LangChain components to interact, connect, and be composed into workflows.**

## Why Do We Need Runnables?

Now that we understand what a Runnable is, let’s look at **why Runnables are useful when building LangChain applications**.

### 1. Integration of Components

Runnables make it easier to integrate the different components required to build an LLM application.

For example, we may need to work with:

- Prompt Templates
- Output Parsers
- Retrievers
- Language Models
- Other LangChain components

Runnables provide a common way for these components to work together within a workflow.

### 2. Standardization

Different components can follow a **standardized way of interacting with one another**.

This means that instead of handling each component differently, we can connect components using a common approach.

This makes the development process simpler and makes workflows easier to understand and maintain.

### 3. Flexibility

Runnables allow us to connect different components to create more complex workflows.

Because individual components can be composed together, we can modify or extend a workflow without having to completely rewrite the application.

This makes it easier to keep the codebase **modular and manageable** as the application grows.

### 4. Support for Different Workflows

Runnables can be used to create different types of workflows, including:

- Sequential execution — one component runs after another.
- Parallel execution — multiple components can run independently.
- Conditional execution — different components can be executed depending on a condition.

We will explore the specific Runnable types used for these workflows in **Part 9**. Here, the important point is simply that Runnables provide the foundation for composing these different execution patterns.

> **Runnables make LangChain applications easier to build by providing integration, standardization, flexibility, and support for different workflow patterns.**

## Runnable Code Demo

Now that we understand **why Runnables are needed**, let’s see a small example of what a Runnable looks like in LangChain.

Instead of building a complete workflow, this example focuses on one important idea: **a model itself can behave as a Runnable**.

### Checking a Model’s Input and Output

In LangChain, a Runnable exposes a consistent interface. One way to see this is by inspecting the model’s **input** and **output schemas**.

Here is the example from the project:

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

load_dotenv()

model = ChatOpenAI(model="gpt-4o-mini")

print("Input Schema:")
print(model.get_input_jsonschema())
print("\nOutput Schema:")
print(model.get_output_jsonschema())
```

### What is happening here?

**1. Import the chat model**

```python
from langchain_openai import ChatOpenAI
```

We use `ChatOpenAI` as the model component.

**2. Create the model**

```
model = ChatOpenAI(model="gpt-4o-mini")
```

The model is now represented as a LangChain component that follows the Runnable interface.

**3. Inspect the input schema**

```
model.get_input_jsonschema()
```

This shows the structure of the input that the model expects.

**4. Inspect the output schema**

```
model.get_output_jsonschema()
```

This shows the structure of the output produced by the Runnable.

### Why is this useful?

The important point is not the schema itself. It is that LangChain gives its components a **consistent interface**.

A model can therefore be treated as a building block that can later be connected with other Runnables.

Think of it as:

```
Input
  ↓
Runnable Model
  ↓
Output
```

And because different LangChain components follow this common Runnable approach, they can be composed into larger workflows.

> **A Runnable provides a common interface that makes LangChain components easier to inspect, connect, and compose.**

### From a Single Runnable to Larger Workflows

So far, we have looked at a model as a Runnable.

But LangChain applications rarely contain only one component. We may need prompts, models, retrievers, parsers, custom logic, and other components working together.

## Understanding the Runnable Concept

At this point, we have seen that Runnables provide a **common way to work with different LangChain components**.

The easiest way to understand the concept is to think of a Runnable as a **building block in an AI workflow**.

A Runnable can represent a model, prompt, retriever, or custom logic. Because these components follow a common interface, they can be connected together to build larger workflows.

For example:

```
Prompt
   ↓
Runnable
   ↓
Language Model
   ↓
Runnable
   ↓
Output
```

The important idea is that each component does its own job while remaining compatible with the components around it.

### Why This Matters

Imagine building an application where you need:

- A Prompt to prepare the input
- A Language Model to generate a response
- A Retriever to find relevant information
- An Output Parser to format the result
- Some Custom Logic to process the data

Without a common interface, connecting these components can become difficult as the workflow grows.

Runnables provide a structured way to treat these different pieces as **composable building blocks**.

This is what makes it possible to move from a simple workflow:

```
Prompt → Model
```

to a more complete workflow:

```
User Input
    ↓
Prompt
    ↓
Retriever
    ↓
Language Model
    ↓
Output Parser
    ↓
Final Response
```

Each component can be developed independently and then connected with the others.

> **The core idea behind Runnables is simple: different LangChain components can follow a common interface, making them easier to connect and compose into larger workflows.**

## Different Types of Chains

Before Runnables became the standard way to compose LangChain workflows, LangChain provided several **chain abstractions** for solving different types of problems.

These chains were designed for specific workflows — from simple LLM calls to retrieval, routing, conversational applications, and database queries.

Here are some of the commonly used chain abstractions:

- LLMChain — A basic chain that connects an LLM with a prompt template.
- SequentialChain — Connects multiple LLM calls in a specific sequence, where one step can pass its output to the next.
- SimpleSequentialChain — A simplified version of SequentialChain for easier sequential workflows.
- ConversationalRetrievalChain — Combines conversational question-answering with memory and document retrieval.
- RetrievalQA — Retrieves relevant documents and uses an LLM to answer a question using that information.
- RouterChain — Routes a user query to different chains based on the intended purpose or intent.
- MultiPromptChain — Dynamically selects different prompts depending on the user’s intent.
- HydeChain (Hypothetical Document Embeddings) — Generates a hypothetical answer or document to help improve document retrieval.
- AgentExecutorChain — Orchestrates tools and actions dynamically through an agent-based workflow.
- SQLDatabaseChain — Connects an LLM application with a SQL database so users can ask questions using natural language.

### Why Are We Moving Beyond These Chains?

Each of these abstractions was created to solve a particular type of workflow.

As LangChain applications became more complex, developers needed a **more consistent and flexible way to compose different components**.

This is where **Runnables** become important.

Instead of relying on a separate abstraction for every workflow pattern, Runnables provide common building blocks that can be composed in different ways.

We explored some of these chain patterns in **Part 7**, and in the next part of this series, we’ll start looking at how Runnables provide a more flexible approach to building these workflows.

### LLMChain: A Simple Chain Abstraction

Before Runnables, LangChain provided specialized chain classes such as `LLMChain`.

`LLMChain` combines a **prompt template** and an **LLM** into a single chain. Instead of manually formatting the prompt and calling the model, the chain handles these steps for us.

Here is the project example:

```python
from langchain.llms import OpenAI
from langchain.prompts import PromptTemplate
from langchain.chains import LLMChain
from dotenv import load_dotenv

load_dotenv()

# Load the LLM (GPT 4o-mini)
llm = OpenAI(model_name="gpt-4o-mini", temperature=0.7)

# Create a Prompt Template
prompt = PromptTemplate(
    input_variables=["topic"],
    template="Suggest a catchy blog title about  {topic}.",
)

# Create a Chain
chain = LLMChain(llm=llm, prompt=prompt)

# Define the input
topic = input("Enter the topic: ")

# Run the Chain with a specific topic
output = chain.run(topic)

# Print the output
print("Generated Blog Title: ", output)
```

The first step creates the LLM, while the `PromptTemplate` defines the structure of the prompt. The important part is:

```
chain = LLMChain(llm=llm, prompt=prompt)
```

Here, the prompt and model are combined into one chain. The user can then simply provide the topic:

```
output = chain.run(topic)
```

The chain takes care of connecting the input to the prompt and then passing the resulting prompt to the LLM.

Conceptually:

```
User Input
    ↓
PromptTemplate
    ↓
LLM
    ↓
Output
```

This is convenient, but it also illustrates the motivation for moving toward a more general composition model.

> **LLMChain packages a prompt and language model into a reusable chain, making a simple LLM workflow easier to execute.**

### RetrievalQA: Combining Retrieval with an LLM

Not every chain is limited to a prompt and an LLM.

For applications that need external information, LangChain also provided specialized chains such as `RetrievalQA`.

The project example builds a small retrieval-based question-answering workflow.

```python
from langchain.document_loaders import TextLoader
from langchain.text_splitter import RecursiveCharacterTextSplitter
from langchain.embeddings import OpenAIEmbeddings
from langchain.vectorstores import FAISS
from langchain.llms import OpenAI
from langchain.chains import RetrievalQA
from dotenv import load_dotenv

load_dotenv()

# Load the document
loader = TextLoader("docs.txt")
documents = loader.load()

# Split the text into smaller chunks
text_splitter = RecursiveCharacterTextSplitter(
    chunk_size=500,
    chunk_overlap=50
)
docs = text_splitter.split_documents(documents)

# Convert text into embeddings & store in FAISS
vectorstore = FAISS.from_documents(docs, OpenAIEmbeddings())

# Create a retriever
retriever = vectorstore.as_retriever()

# Initialize the LLM
llm = OpenAI(model_name="gpt-4o-mini", temperature=0.7)

# Create RetrievalQA Chain
qa_chain = RetrievalQA.from_chain_type(
    llm,
    retriever=retriever
)

# Ask a question
query = "What are the key takeaways from the document?"
answer = qa_chain.run(query)

print("Answer: ", answer)
```

There are several steps here:

- Load the document using TextLoader.
- Split the document into smaller chunks.
- Create embeddings for those chunks.
- Store the embeddings in FAISS.
- Create a retriever to find relevant documents.
- Create the RetrievalQA chain.
- Ask a question and let the chain retrieve relevant information before generating the answer.

The key abstraction is:

```
qa_chain = RetrievalQA.from_chain_type(
    llm,
    retriever=retriever
)
```

Once the chain is created, the application can simply pass a question to it:

```
answer = qa_chain.run(query)
```

The retrieval and question-answering workflow is handled by the chain rather than being manually connected by the developer.

Conceptually:

```
Document
   ↓
Text Splitting
   ↓
Embeddings
   ↓
FAISS
   ↓
Retriever
   ↓
RetrievalQA
   ↓
LLM
   ↓
Answer
```

> **RetrievalQA combines document retrieval and LLM-based question answering into a single chain abstraction.**

This is a good example of why LangChain introduced specialized chains for common application patterns.

### Manual Retrieval vs RetrievalQA

The project also contains an example where retrieval is performed manually.

The workflow first creates the vector store and retriever, but instead of using `RetrievalQA`, the application explicitly retrieves documents:

```
retrieved_docs = retriever.get_relevant_documents(query)
```

It then combines the retrieved content:

```
retrieved_text = "\n".join(
    [doc.page_content for doc in retrieved_docs]
)
```

Finally, that text is manually inserted into a prompt and sent to the LLM:

```
prompt = f"Based on the following text, answer the question: {query}\n\nText: {retrieved_text}\n\n"
answer = llm.predict(prompt)
```

So the workflow is:

```
Query
 ↓
Retriever
 ↓
Relevant Documents
 ↓
Combine Text
 ↓
Build Prompt
 ↓
LLM
 ↓
Answer
```

The code therefore gives us a useful comparison with `RetrievalQA`.

With the manual approach, **the developer explicitly connects the retrieval result to the LLM**.

With `RetrievalQA`, LangChain provides a chain abstraction that handles this workflow.

This comparison connects directly to the motivation behind Runnables: **developers need flexible, composable building blocks rather than a separate specialized abstraction for every possible workflow.**

## Understanding Chains with a Fake LLM

To understand what is happening underneath a chain, we can simplify the idea by creating our own lightweight components.

The notebook first defines a `FakeLLM`:

```python
class FakeLLM:

    def __init__(self):
        print('LLM created')

    def predict(self, prompt):
        response_list = [
            'Delhi is the capital of India',
            'IPL is a cricket league',
            'AI stands for Artificial Intelligence'
        ]

        return {'response': random.choice(response_list)}
```

Instead of calling a real model, it randomly returns one of three predefined responses.

A simple prompt template is also created:

```python
class FakePromptTemplate:

    def __init__(self, template, input_variables):
        self.template = template
        self.input_variables = input_variables

    def format(self, input_dict):
        return self.template.format(**input_dict)
```

The notebook then combines the prompt and fake model into a `FakeLLMChain`:

```python
class FakeLLMChain:

    def __init__(self, llm, prompt):
        self.llm = llm
        self.prompt = prompt

    def run(self, input_dict):
        final_prompt = self.prompt.format(input_dict)
        result = self.llm.predict(final_prompt)

        return result['response']
```

This shows the basic idea behind a chain:

```
Input
 ↓
Prompt Formatting
 ↓
LLM
 ↓
Output
```

The notebook then creates the chain and runs it:

```
chain = FakeLLMChain(llm, template)

chain.run({
    'length': 'short',
    'topic': 'india'
})
```

The recorded output is:

```
'AI stands for Artificial Intelligence'
```

Since the fake model selects randomly from predefined responses, the output is intentionally not related to the actual prompt.

> **A chain can be understood as an abstraction that connects multiple components and passes the output of one component to the next.**

## Building a Runnable System from Scratch

The notebook starts by defining a base `Runnable` class with an `invoke()` method:

```python
from abc import ABC, abstractmethod

class Runnable(ABC):

    @abstractmethod
    def invoke(input_data):
        pass
```

This establishes a common interface: a Runnable should be able to receive input through `invoke()`.

The notebook then creates several components that inherit from `Runnable`.

For example, `FakeLLM` implements:

```python
def invoke(self, prompt):
    ...
```

The prompt template also implements `invoke()`:

```python
def invoke(self, input_dict):
    return self.template.format(**input_dict)
```

And the output parser does the same:

```python
def invoke(self, input_data):
    return input_data['response']
```

So even though these components perform completely different jobs, they expose the **same basic interface**.

The most important class is `RunnableConnector`:

```python
class RunnableConnector(Runnable):

    def __init__(self, runnable_list):
        self.runnable_list = runnable_list

    def invoke(self, input_data):

        for runnable in self.runnable_list:
            input_data = runnable.invoke(input_data)

        return input_data
```

This connects multiple Runnables and passes the output of one into the next.

The notebook then creates:

```
chain = RunnableConnector([
    template,
    llm,
    parser
])
```

and invokes the entire workflow:

```
chain.invoke({
    'length': 'long',
    'topic': 'india'
})
```

The recorded result is:

```
'Delhi is the capital of India'
```

Again, this is a fake LLM, so the response comes from the predefined response list rather than being generated from the prompt.

### Connecting Chains Together

The notebook then demonstrates that entire chains can themselves become components of a larger workflow.

It creates:

```
chain1 = RunnableConnector([template1, llm])
chain2 = RunnableConnector([template2, llm, parser])

final_chain = RunnableConnector([chain1, chain2])
```

This means the output of `chain1` becomes the input to `chain2`.

Conceptually:

```
Input
  ↓
Chain 1
  ↓
Chain 2
  ↓
Final Output
```

This is one of the most important ideas behind Runnables:

**a Runnable can be a small component, but a composed workflow can also behave like a Runnable.**

> **The Runnable concept becomes powerful when individual components and composed workflows can follow the same interface and be connected together.**

## Key Takeaways

- Runnables provide a common interface for working with different LangChain components, making them easier to connect and compose.
- Runnables make components reusable and composable, allowing models, prompts, retrievers, parsers, and custom logic to work together as building blocks.
- Traditional chains solved specific workflows, such as LLMChain for prompt + LLM workflows and RetrievalQA for retrieval-based question answering.
- Runnables provide more flexibility by allowing different components and workflows to be connected through a consistent approach.
- Runnable workflows can be composed together, where one Runnable can pass its output to another Runnable.
- Different workflows are possible, including sequential, parallel, and conditional execution, making Runnables suitable for more complex AI applications.
- The core idea is composability: instead of creating a specialized chain for every possible use case, developers can combine reusable building blocks to create the workflow they need.

> **Runnables provide a standardized and flexible foundation for connecting LangChain components and building composable AI workflows.**

## Conclusion

Runnables are an important step in understanding how modern LangChain applications are built.

We started with a simple LLM application, where the prompt had to be formatted and passed to the model manually. We then looked at traditional chain abstractions such as `LLMChain` and `RetrievalQA`, which simplified specific workflows.

Runnables take this idea further by providing a **common and composable interface** for different LangChain components. Models, prompts, retrievers, parsers, and custom logic can be treated as building blocks and connected together to create larger workflows.

The key idea is simple:

```
Individual Components
        ↓
     Runnables
        ↓
Composable Workflows
```

This gives developers more flexibility when building increasingly complex AI applications.

In the next part, we’ll move from the **conceptual foundation of Runnables** to the different Runnable types and learn how they can be combined to build sequential, parallel, conditional, and other workflows.

### What’s Next?

In this part, we built the conceptual foundation for **Runnables in LangChain** and understood why they provide a more flexible way to connect and compose AI components.

We also saw how traditional abstractions such as `LLMChain` and `RetrievalQA` work, and how the Runnable concept can be understood through simple building blocks and composed workflows.

But we have only covered the **foundation** so far.

In **Part 9**, we will move from the concept of Runnables to their practical building blocks. We’ll explore the two main categories of Runnables:

- Task-Specific Runnables — components such as models, prompts, and retrievers that perform specific tasks.
- Runnable Primitives — building blocks that control how Runnables interact, such as RunnableSequence, RunnableParallel, RunnablePassthrough, RunnableLambda, and RunnableBranch.

We’ll then see how these primitives can be combined using **LangChain Expression Language (LCEL)** and the pipe (`|`) operator to create clean, composable workflows.

**Part 9 will be where we start using Runnables more practically and see how different execution patterns can be built with them.**

> **Series:** Generative AI using LangChain — Part 8 of 18

## Connect with me

**_Connect with me on_**[**_LinkedIn_**](https://www.linkedin.com/in/shubhamnagar234/)**_,_**[**_GitHub_**](https://github.com/shubhamnagar234)**_,_**[**_X (Twitter)_**](https://x.com/nagarshubham234)**_, or explore my_**[**_Portfolio_**](https://shubhamnagar234.vercel.app/)**_._**
