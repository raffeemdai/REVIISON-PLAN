---
title: "Runnables in LangChain: Sequence, Parallel, Lambda, Branch & LCEL — Part 9"
author: Shubham Nagar
author_url: "https://medium.com/@shubhamnagar234"
published: 2026-09-24
source: Medium
source_url: "https://medium.com/@shubhamnagar234/runnables-in-langchain-sequence-parallel-lambda-branch-lcel-part-9-5b62a18f5d01"
reading_time: 29 min read
---

# Runnables in LangChain: Sequence, Parallel, Lambda, Branch & LCEL — Part 9

> A practical guide to Runnable primitives, workflow composition, and LangChain Expression Language (LCEL).

In **Part 8**, we introduced Runnables and understood why LangChain needs a common and flexible way to connect different components.

We saw how prompts, models, retrievers, and other components can act as building blocks in an AI workflow. We also looked at traditional chain abstractions and explored how the Runnable concept makes workflows more composable.

But understanding the concept is only the beginning.

Now the important question is:

> **How do we actually use Runnables to build different types of workflows?**

In this part, we’ll move from the **concept of Runnables** to their **practical building blocks**.

We’ll learn how to execute Runnables sequentially, run multiple operations in parallel, preserve inputs, add custom Python logic, and conditionally route data through different workflows.

Finally, we’ll bring everything together with **LangChain Expression Language (LCEL)** and the pipe (`|`) operator.

## Overview

- _What are Runnables?_
- _Types of Runnables_
- _Task-Specific Runnables_
- _Runnable Primitives_
- **_RunnableSequence_**
- **_RunnableParallel_**
- **_RunnablePassthrough_**
- **_RunnableLambda_**
- **_RunnableBranch_**
- _LangChain Expression Language (LCEL)_
- _Key Features of LCEL_
- _LCEL Syntax_
- _Key Takeaways_
- _Conclusion_
- _What’s Next?_

## What are Runnables?

In Part 8, we introduced the idea of **Runnables** and understood why they are important for building flexible LangChain workflows.

Now, let’s take that concept one step further.

Runnables provide a common way to represent and connect different components in a LangChain application. Instead of treating every component differently, LangChain allows these components to work as **Runnables** that can be composed together in a workflow.

For example, components such as:

- Language Models — generate responses from user input.
- Prompt Templates — dynamically format prompts.
- Retrievers — retrieve relevant documents.
- Output Parsers — transform model output into a usable format.
- Custom Logic — perform application-specific processing.

These components can participate in a Runnable-based workflow and be connected with other Runnables.

The key idea is:

```
Input
  ↓
Runnable
  ↓
Runnable
  ↓
Runnable
  ↓
Output
```

Each Runnable performs a specific operation, while the overall workflow can combine multiple Runnables to accomplish a larger task.

This gives us a **modular and composable** approach to building AI applications. Instead of writing one large piece of logic, we can break the application into smaller components and connect them together.

> **Runnables are the building blocks that allow different LangChain components to work together as part of a larger, composable workflow.**

But not every Runnable has the same role. Some Runnables perform a **specific task**, while others control **how Runnables are executed and connected**.

## Types of Runnables

In LangChain, Runnables can be broadly divided into **two types**:

- Task-Specific Runnables
- Runnable Primitives

![The two main categories of Runnables in LangChain.](https://miro.medium.com/v2/1*L2V9NJ_ImqqHaOb2CJd8vQ.png)

_The two main categories of Runnables in LangChain._

These two categories have different responsibilities.

## Task-Specific Runnables

**Task-Specific Runnables** are core LangChain components that have been converted into Runnables so they can participate in pipelines.

Their purpose is to perform a **specific task** within an AI workflow.

Some examples include:

- **ChatOpenAI** — runs a language model.
- **PromptTemplate** — dynamically formats prompts.
- **Retriever** — retrieves relevant documents.

For example, a simple workflow could look like:

```
PromptTemplate
      ↓
   ChatOpenAI
      ↓
Output Parser
```

Each component has a specific responsibility, but because they can work as Runnables, they can participate in a larger pipeline.

## Runnable Primitives

**Runnable Primitives** are the fundamental building blocks used to **control and structure how different Runnables interact**.

Instead of performing one specific AI task, they help determine **how the workflow should execute** — for example, sequentially, in parallel, or conditionally.

Some important Runnable Primitives are:

- **RunnableSequence** — runs steps in order.
- **RunnableParallel** — runs multiple steps simultaneously.
- **RunnableMap** — maps the same input across multiple functions.
- **RunnableBranch** — provides conditional execution.
- **RunnableLambda** — wraps a custom Python function as a Runnable.
- **RunnablePassthrough** — forwards the input without modifying it.

A simple way to visualize the difference is:

```
                 Runnables
                    │
          ┌─────────┴─────────┐
          ↓                   ↓
 Task-Specific          Runnable Primitives
 Runnables                    │
          │          ┌────────┼────────┐
          │          ↓        ↓        ↓
       What to do?   How to execute?
                     │
              Sequence / Parallel
              Passthrough / Lambda
                     Branch
```

So, **Task-Specific Runnables perform the work**, while **Runnable Primitives help organize how that work is executed**.

> **Task-Specific Runnables define what a component does, while Runnable Primitives define how different Runnables work together.**

Now that we understand the two categories, let’s start with the first and most fundamental Runnable Primitive: `RunnableSequence`.

## Runnable Sequence

`RunnableSequence` is a Runnable Primitive used when we want to execute multiple Runnables **one after another**.

The output produced by one step automatically becomes the input for the next step. This makes `RunnableSequence` useful for building workflows where each stage depends on the result of the previous stage.

For example, imagine we want to build a simple workflow that:

1. Takes a topic as input.
2. Generates a joke about that topic.
3. Parses the generated response.
4. Sends the joke to another prompt.
5. Explains the joke.
6. Returns the final explanation.

### Understanding the Flow

The basic idea is:

```
Input
  ↓
Runnable 1
  ↓
Runnable 2
  ↓
Runnable 3
  ↓
Output
```

Each step runs in order.

![Sequential workflow showing input passing through multiple Runnable steps one after another until the final output.](https://miro.medium.com/v2/1*mpWZkUnWQ4spvp45lz8nKw.png)

_RunnableSequence passes the output of each Runnable to the next Runnable in sequence._

### Building a RunnableSequence

Let’s implement the same workflow using either **OpenAI** or **Google Gemini**.

Instead of maintaining two separate examples, we can switch between the models by changing only the import and model initialization.

```python
# If using ChatOpenAI
# from langchain_openai import ChatOpenAI

# If using ChatGoogleGenerativeAI
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnableSequence

# If using ChatOpenAI
# Initialize ChatOpenAI
# llm = ChatOpenAI(model="gpt-4o-mini")

# If using ChatGoogleGenerativeAI
# Initialize ChatGoogleGenerativeAI
llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")

# Prompt 1: Generate a joke
prompt1 = PromptTemplate(
    template="Write a joke about {topic}",
    input_variables=["topic"]
)

# Output parser
parser = StrOutputParser()

# Prompt 2: Explain the joke
prompt2 = PromptTemplate(
    template="Explain the following joke - {text}",
    input_variables=["text"]
)

# Create RunnableSequence
chain = RunnableSequence(
    prompt1,
    llm,
    parser,
    prompt2,
    llm,
    parser
)

# Run the chain
result = chain.invoke({"topic": "AI"})

print(result)

# Visualize the chain
chain.get_graph().print_ascii()
```

The important part is the `RunnableSequence`:

```
chain = RunnableSequence(
    prompt1,
    llm,
    parser,
    prompt2,
    llm,
    parser
)
```

Each component executes in order:

```
Prompt 1
   ↓
LLM
   ↓
Output Parser
   ↓
Prompt 2
   ↓
LLM
   ↓
Output Parser
```

The first prompt receives the topic and generates a joke.

The `StrOutputParser` converts the model response into a string. That string then becomes the input for the second prompt.

The second prompt asks the model to explain the generated joke, and the final parser converts the response into the final string output.

### Understanding the Example

The following example shows the complete data flow using the same `RunnableSequence`:

![RunnableSequence example showing the topic AI passing through a prompt template, Gemini 2.5 Flash, output parser, generated joke, second prompt, Gemini 2.5 Flash, output parser, and final joke explanation.](https://miro.medium.com/v2/1*AXHzZE21LG0CZovIDZC0Uw.png)

_Example of a RunnableSequence workflow that generates a joke and then explains it._

et’s break it down:

- Input: The workflow receives AI as the topic.
- Prompt 1: The first prompt creates the instruction to write a joke about AI.
- LLM: The selected model generates the joke.
- Output Parser: StrOutputParser converts the response into a string.
- Generated Joke: The parsed joke becomes the output of the first part of the sequence.
- Prompt 2: The joke is inserted into the second prompt.
- LLM: The model generates an explanation of the joke.
- Output Parser: The final response is converted into a string.
- Final Output: The workflow returns the joke explanation.

The important idea is that **we don’t manually pass the output from one step to another**.

`RunnableSequence` handles that flow for us.

### Visualizing the RunnableSequence

LangChain also allows us to visualize the workflow using:

```
chain.get_graph().print_ascii()
```

This helps us understand how LangChain has connected the individual Runnables.

![Graph visualization showing the sequential connection between two prompt templates, language model calls, and output parsers.](https://miro.medium.com/v2/1*qFdTMBFv4WgebSL0F38HDg.png)

_ASCII graph representation of the RunnableSequence showing the order of execution._

The graph makes the structure of the workflow easier to inspect, especially when a sequence contains many steps.

### OpenAI or Gemini?

The workflow itself does not change.

Only the model import and initialization need to change:

```python
# OpenAI
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4o-mini")
```

or:

```python
# Google Gemini
from langchain_google_genai import ChatGoogleGenerativeAI

llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")
```

Everything else in the `RunnableSequence` remains the same.

This is one of the useful aspects of LangChain’s Runnable interface: **the workflow can remain largely independent of the specific model provider.**

> `RunnableSequence`**connects multiple Runnables in a fixed order, automatically passing the output of one step to the next.**

Now that we understand how to execute steps **one after another**, the next question is:

**What if we want to execute multiple tasks at the same time?**

That’s where `RunnableParallel` comes in.

## `RunnableParallel`

In the previous section, we used `RunnableSequence` to execute tasks **one after another**.

But not every workflow needs to be sequential.

Sometimes, we have multiple independent tasks that can be performed at the same time. Running them sequentially would add unnecessary steps.

This is where `RunnableParallel` becomes useful.

`RunnableParallel` allows multiple Runnables to execute **in parallel using the same input**, with each Runnable producing its own result.

For example, suppose we want to:

1. Generate a joke about a topic.
2. Keep the generated joke as it is.
3. Explain that joke separately.
4. Return both the joke and its explanation.

These tasks can be organized as parallel branches.

### How `RunnableParallel` Works

The basic idea looks like this:

```
                 ┌──→ Runnable A ──→ Output A
Input ───────────┤
                 └──→ Runnable B ──→ Output B
```

Both branches receive the same input, but they perform different operations.

### Understanding the Flow

The results are then combined into a dictionary-like output.

![RunnableParallel flow showing one input being sent to multiple independent Runnables and producing separate outputs.](https://miro.medium.com/v2/1*kbn5U2DCk3UaelhX9VePGQ.png)

_Flow of RunnableParallel where multiple Runnables process the same input independently._

### Building a RunnableParallel

Let’s build a practical example where we generate a joke and then produce an explanation for that joke.

As with `RunnableSequence`, we can use either **OpenAI** or **Google Gemini** without changing the overall workflow.

```python
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import (
    RunnableSequence,
    RunnableParallel,
    RunnablePassthrough
)

# If using ChatOpenAI
# from langchain_openai import ChatOpenAI

# If using ChatGoogleGenerativeAI
from langchain_google_genai import ChatGoogleGenerativeAI

# If using ChatOpenAI
# Initialize ChatOpenAI
# llm = ChatOpenAI(model="gpt-4o-mini")

# If using ChatGoogleGenerativeAI
# Initialize ChatGoogleGenerativeAI
llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")

# Prompt 1: Generate a joke
prompt1 = PromptTemplate(
    template="Write a joke about {topic}",
    input_variables=["topic"]
)

# Prompt 2: Explain the joke
prompt2 = PromptTemplate(
    template="Explain the following joke - {joke}",
    input_variables=["joke"]
)

# Output parser
parser = StrOutputParser()

# First generate the joke
joke_gen_chain = RunnableSequence(
    prompt1,
    llm,
    parser
)

# Run two tasks in parallel
parallel_chain = RunnableParallel({
    "joke": RunnablePassthrough(),
    "explanation": RunnableSequence(
        prompt2,
        llm,
        parser
    )
})

# Combine the chains
final_chain = RunnableSequence(
    joke_gen_chain,
    parallel_chain
)

# Run the chain
result = final_chain.invoke({"topic": "AI"})

print(result)

# Visualize the chain
final_chain.get_graph().print_ascii()
```

The important part is:

```
parallel_chain = RunnableParallel({
    "joke": RunnablePassthrough(),
    "explanation": RunnableSequence(
        prompt2,
        llm,
        parser
    )
})
```

Here, `RunnableParallel` creates two branches:

- **joke** → RunnablePassthrough() keeps the generated joke unchanged.
- **explanation** → sends the same joke through prompt2, the LLM, and the output parser.

The results are combined into a single structure:

```json
{
    "joke": "...",
    "explanation": "..."
}
```

### Understanding the Example

The complete workflow can be visualized like this:

![RunnableParallel example showing a generated joke being passed into two branches: one preserves the joke and the other generates an explanation.](https://miro.medium.com/v2/1*co6ouvcR6rw6mdSsDknK0g.png)

_Example of RunnableParallel generating a joke and its explanation as parallel outputs._

Let’s break it down:

- Input: The workflow receives a topic such as AI.
- Joke Generation: The first sequence generates a joke using the topic.
- Parallel Execution: The generated joke is passed to two branches.
- Joke Branch: RunnablePassthrough returns the joke without modifying it.
- Explanation Branch: The joke is passed to the second prompt and the model generates an explanation.
- Combined Output: Both results are returned together as joke and explanation.

The key difference from `RunnableSequence` is that the parallel branches are **independent**.

Instead of:

```
A → B → C
```

we can create:

```
       ┌→ A
Input ─┤
       └→ B
```

### Another Example: Multiple Independent Tasks

`RunnableParallel` becomes even more useful when we have completely independent tasks.

For example, we can generate a **tweet** and a **LinkedIn post** about the same topic at the same time.

```python
# If using ChatOpenAI
# from langchain_openai import ChatOpenAI

# If using ChatGoogleGenerativeAI
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnableParallel, RunnableSequence

# If using ChatOpenAI
# Initialize ChatOpenAI
# llm = ChatOpenAI(model="gpt-4o-mini")

# If using ChatGoogleGenerativeAI
# Initialize ChatGoogleGenerativeAI
llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")

parser = StrOutputParser()

tweet_prompt = PromptTemplate(
    template="Write a short tweet about {topic}.",
    input_variables=["topic"]
)

linkedin_prompt = PromptTemplate(
    template="Write a professional LinkedIn post about {topic}.",
    input_variables=["topic"]
)

parallel_chain = RunnableParallel({
    "tweet": RunnableSequence(
        tweet_prompt,
        llm,
        parser
    ),
    "linkedin": RunnableSequence(
        linkedin_prompt,
        llm,
        parser
    )
})

result = parallel_chain.invoke({
    "topic": "Generative AI"
})

print(result)
```

Here, both branches receive the same topic:

```
                 ┌──→ Tweet Prompt ──→ LLM ──→ Tweet
"Generative AI" ─┤
                 └──→ LinkedIn Prompt ──→ LLM ──→ LinkedIn Post
```

Because these two tasks do not depend on each other, they can be handled independently.

### Visualizing the RunnableParallel

Just like `RunnableSequence`, we can inspect the structure of the parallel workflow using:

```
final_chain.get_graph().print_ascii()
```

![Graph visualization showing an input workflow splitting into parallel branches and producing separate outputs.](https://miro.medium.com/v2/1*kNJJs8zk4iYsWqV9JNDs9Q.png)

_Graph representation of a RunnableParallel workflow showing multiple execution branches._

The graph makes the parallel structure easier to understand, especially when a workflow contains multiple independent operations.

### `RunnableSequence` vs `RunnableParallel`

The difference can be summarized simply:

`RunnableSequence`

```
A → B → C → D
```

Each step waits for the previous step's output.

With `RunnableParallel`:

```
        ┌→ B
A ──────┤
        └→ C
```

Multiple branches can work independently on the same input.

This means we can combine both primitives when building more complex workflows.

For example:

```
                 ┌→ Task A
Input → Sequence ┤
                 └→ Task B
```

A workflow can first perform a sequence of operations and then split into multiple parallel tasks.

> `RunnableParallel`**allows multiple independent Runnables to process an input in parallel and combines their results into a single output.**

Now we know how to execute Runnables **sequentially** with `RunnableSequence` and **in parallel** with `RunnableParallel`.

But sometimes we don't want to transform the input at all—we simply want to **pass it through unchanged** while using it in another part of the workflow.

That's where `RunnablePassthrough` comes in.

## `RunnablePassthrough`

In the previous section, we used `RunnableParallel` to send data through multiple branches.

But sometimes, one of those branches does not need to transform the input at all.

We simply want to **keep the original input unchanged** while other parts of the workflow perform additional processing.

This is where `RunnablePassthrough` becomes useful.

`RunnablePassthrough` is a special Runnable Primitive that simply **returns the input as output without modifying it**.

For example, if we have a generated joke and want to:

- Keep the original joke.
- Generate an explanation of that joke.

We can use `RunnablePassthrough` to preserve the original joke while another Runnable processes it.

### How `RunnablePassthrough` Works

The idea is very simple:

```
Input
  │
  ▼
RunnablePassthrough
  │
  ▼
Same Input
```

It receives a value and passes that exact value forward.

### Understanding the Flow

![RunnablePassthrough flow showing an input entering the Runnable and being returned as the same output without modification.](https://miro.medium.com/v2/1*lK0-FYnL3_2v1FeZR9wEMA.png)

_Flow of RunnablePassthrough where the input is returned unchanged._

### Building a RunnablePassthrough

Let’s use the same joke-generation workflow from the previous section.

First, we generate a joke. Then `RunnableParallel` creates two branches:

- One branch uses RunnablePassthrough to preserve the joke.
- The other branch generates an explanation of the joke.

As before, we can use either **OpenAI** or **Google Gemini** by changing only the model import and initialization.

```python
# If using ChatOpenAI
# from langchain_openai import ChatOpenAI

# If using ChatGoogleGenerativeAI
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import (
    RunnableSequence,
    RunnableParallel,
    RunnablePassthrough
)

# If using ChatOpenAI
# Initialize ChatOpenAI
# llm = ChatOpenAI(model="gpt-4o-mini")

# If using ChatGoogleGenerativeAI
# Initialize ChatGoogleGenerativeAI
llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")

# Prompt 1: Generate a joke
prompt1 = PromptTemplate(
    template="Write a joke about {topic}",
    input_variables=["topic"]
)

# Prompt 2: Explain the joke
prompt2 = PromptTemplate(
    template="Explain the following joke - {joke}",
    input_variables=["joke"]
)

# Output parser
parser = StrOutputParser()

# Generate the joke
joke_gen_chain = RunnableSequence(
    prompt1,
    llm,
    parser
)

# Keep the original joke and generate an explanation
parallel_chain = RunnableParallel({
    "joke": RunnablePassthrough(),
    "explanation": RunnableSequence(
        prompt2,
        llm,
        parser
    )
})

# Combine the chains
final_chain = RunnableSequence(
    joke_gen_chain,
    parallel_chain
)

# Run the chain
result = final_chain.invoke({"topic": "AI"})

print(result)
```

The most important part is:

```
parallel_chain = RunnableParallel({
    "joke": RunnablePassthrough(),
    "explanation": RunnableSequence(
        prompt2,
        llm,
        parser
    )
})
```

Here, the generated joke enters `RunnableParallel`.

The first branch:

```
"joke": RunnablePassthrough()
```

simply returns the joke as it is.

The second branch:

```
"explanation": RunnableSequence(
    prompt2,
    llm,
    parser
)
```

takes that same joke and processes it to generate an explanation.

### Understanding the Example

The complete workflow looks like this:

![RunnablePassthrough example showing a generated joke entering two parallel branches, with one branch returning the joke unchanged and the other generating an explanation.](https://miro.medium.com/v2/1*Gn4JyKkS2oM7xtit7gejVA.png)

_Example of RunnablePassthrough preserving the original joke while another branch generates its explanation._

Let’s break it down:

- Input: The workflow receives a topic such as AI.
- Joke Generation: The first RunnableSequence generates a joke about the topic.
- Parallel Processing: The generated joke is passed into two branches.
- Passthrough Branch: RunnablePassthrough returns the joke without changing it.
- Explanation Branch: The joke is inserted into the second prompt and sent to the model.
- Combined Output: Both the original joke and its explanation are returned.

The important point is that `RunnablePassthrough`**does not perform any transformation**.

It simply preserves the value so that it can be used alongside other processing.

### Why Is `RunnablePassthrough` Useful?

Consider a workflow where we want to process some input but also retain the original value.

Without `RunnablePassthrough`, we may need to manually manage the original input.

With it, we can clearly express our intention:

```
RunnableParallel({
    "original": RunnablePassthrough(),
    "processed": some_processing_chain
})
```

This gives us both:

```
                 ┌──→ Original Input
Input ───────────┤
                 └──→ Processed Output
```

This pattern is especially useful when combining the original data with additional information generated from it.

### Visualizing the Workflow

Just like `RunnableSequence` and `RunnableParallel`, we can inspect the workflow using:

```
final_chain.get_graph().print_ascii()
```

![Graph visualization showing a generated joke entering a parallel workflow where one branch uses RunnablePassthrough and another branch processes the joke.](https://miro.medium.com/v2/1*n31s1mousdOQbjTAVhp2uw.png)

_Graph representation of a workflow using RunnablePassthrough alongside another processing branch._

The graph makes it easier to see that one branch preserves the original value while the other performs additional processing.

### OpenAI or Gemini?

The workflow remains the same regardless of the model provider.

Only the model setup changes:

```python
# OpenAI
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4o-mini")
```

or:

```python
# Google Gemini
from langchain_google_genai import ChatGoogleGenerativeAI

llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")
```

Everything involving `RunnablePassthrough`, `RunnableParallel`, and `RunnableSequence` remains unchanged.

> `RunnablePassthrough`**returns the input unchanged, making it useful when we need to preserve original data while performing additional processing.**

So far, we have seen how to execute Runnables **sequentially**, **in parallel**, and how to **preserve data without modifying it**.

Next, we’ll look at how to insert our own Python logic into a Runnable workflow using `RunnableLambda`.

## `RunnableLambda`

In the previous sections, we saw how to:

- Execute Runnables sequentially with RunnableSequence.
- Execute multiple tasks in parallel with RunnableParallel.
- Preserve the original input with RunnablePassthrough.

But what if we want to add **our own Python logic** to an AI workflow?

For example, suppose we want to count the number of words in a generated joke.

This is not something that necessarily requires another LLM call. We can simply write a Python function and add it to our Runnable workflow.

This is where `RunnableLambda` becomes useful.

`RunnableLambda` allows us to wrap a **custom Python function** and use it as a Runnable inside a LangChain workflow.

### How `RunnableLambda` Works

The basic idea is:

```
Input
  ↓
RunnableLambda
  ↓
Custom Python Function
  ↓
Output
```

For example:

```python
def word_count(text):
    return len(text.split())
```

We can turn this function into a Runnable:

```
RunnableLambda(word_count)
```

Now the function can participate in a LangChain workflow just like other Runnables.

### Understanding the Flow

![RunnableLambda flow showing input passing through a custom Python function and producing a transformed output.](https://miro.medium.com/v2/1*xgP2QvEYtAVxBri7arlh0g.png)

_Flow of RunnableLambda where a custom Python function is integrated into a Runnable workflow._

### Building a RunnableLambda

Let’s use a practical example.

We will first generate a joke about a topic. Then, instead of sending the joke to another LLM, we will use a custom Python function to calculate its word count.

As before, the same example can work with either **OpenAI** or **Google Gemini**.

```python
# If using ChatOpenAI
# from langchain_openai import ChatOpenAI

# If using ChatGoogleGenerativeAI
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import (
    RunnableSequence,
    RunnableParallel,
    RunnablePassthrough,
    RunnableLambda
)

# If using ChatOpenAI
# Initialize ChatOpenAI
# llm = ChatOpenAI(model="gpt-4o-mini")

# If using ChatGoogleGenerativeAI
# Initialize ChatGoogleGenerativeAI
llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")

# Custom Python function
def word_count(text):
    return len(text.split())

# Prompt: Generate a joke
prompt = PromptTemplate(
    template="Write a joke about {topic}",
    input_variables=["topic"]
)

# Output parser
parser = StrOutputParser()

# Generate the joke
joke_chain = RunnableSequence(
    prompt,
    llm,
    parser
)

# Run two operations in parallel
parallel_chain = RunnableParallel({
    "joke": RunnablePassthrough(),
    "word_count": RunnableLambda(word_count)
})

# Combine the chains
final_chain = RunnableSequence(
    joke_chain,
    parallel_chain
)

# Run the chain
result = final_chain.invoke({"topic": "AI"})

print(result)

# Visualize the chain
final_chain.get_graph().print_ascii()
```

The key part is the custom function:

```python
def word_count(text):
    return len(text.split())
```

We then wrap it with:

```
RunnableLambda(word_count)
```

This allows our normal Python function to become part of the Runnable workflow.

### Understanding the Example

The complete workflow looks like this:

![RunnableLambda example showing a generated joke entering two parallel branches, with one preserving the joke and the other calculating its word count using a custom Python function.](https://miro.medium.com/v2/1*uBa8jHMb_2O1BtGfbPWwEg.png)

_Example of RunnableLambda using a custom Python function to count the words in a generated joke._

Let’s break it down:

- Input: The workflow receives a topic such as AI.
- Joke Generation: The first RunnableSequence sends the topic to the prompt and LLM.
- Generated Joke: The model produces a joke, which is converted into a string by StrOutputParser.
- Parallel Processing: The generated joke is sent to two branches.
- Joke Branch: RunnablePassthrough preserves the original joke.
- Word Count Branch: RunnableLambda passes the joke to the custom word_count() function.
- Word Count: The Python function counts the words using len(text.split()).
- Combined Output: Both the joke and its word count are returned.

The workflow can be visualized as:

```
                 ┌──→ RunnablePassthrough ──→ Joke
Generated Joke ──┤
                 └──→ RunnableLambda ──→ word_count()
```

This demonstrates an important idea:

**Not every step in an AI application needs to be performed by an LLM.**

We can combine LLM-based operations with normal Python logic inside the same Runnable workflow.

## Why Is `RunnableLambda` Useful?

`RunnableLambda` is useful whenever we need to insert custom logic into an AI pipeline.

For example, a Python function could be used for:

- Preprocessing — clean or transform input before sending it to a model.
- Transformation — modify data between workflow steps.
- Filtering — apply custom rules to information.
- Calculations — perform operations that don’t require an LLM.
- Post-processing — modify or analyze model output.
- External operations — connect custom Python logic to other parts of an application.

The important point is that the function becomes a normal Runnable and can therefore be composed with other Runnables.

### Visualizing the RunnableLambda

Just like the previous Runnable primitives, we can visualize the workflow using:

```
final_chain.get_graph().print_ascii()
```

![Graph visualization showing a joke-generation sequence followed by parallel branches for preserving the joke and calculating its word count.](https://miro.medium.com/v2/1*VYkygyMbpV9CXlsyRiQCBw.png)

_Graph representation of a Runnable workflow containing a custom RunnableLambda function._

The graph helps us see where our custom Python logic fits into the overall workflow.

### OpenAI or Gemini?

Once again, the workflow itself remains unchanged.

Only the model setup changes:

```python
# OpenAI
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4o-mini")
```

or:

```python
# Google Gemini
from langchain_google_genai import ChatGoogleGenerativeAI

llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")
```

Everything else — including `RunnableLambda`—remains the same.

> `RunnableLambda`**allows us to integrate custom Python functions into LangChain workflows, making it possible to combine AI operations with our own application logic.**

So far, our workflows have been able to execute tasks **sequentially**, **in parallel**, **preserve data**, and **run custom Python logic**.

But there is one more important capability we need to explore.

What if our workflow needs to **make a decision and choose which path to execute**?

That’s where `RunnableBranch` comes in.

## `RunnableBranch`

In the previous sections, we learned how to execute Runnables **sequentially**, **in parallel**, preserve data with `RunnablePassthrough`, and add custom Python logic with `RunnableLambda`.

But sometimes a workflow needs to **make a decision**.

For example:

- If the generated text is long → summarize it.
- If the generated text is short → return it as it is.

Instead of executing every possible path, we want the workflow to choose the appropriate one based on a condition.

This is where `RunnableBranch` becomes useful.

`RunnableBranch` is a control-flow component in LangChain that conditionally routes input data to different chains or Runnables based on custom logic.

It works much like an `if / elif / else` structure for a Runnable workflow.

### How `RunnableBranch` Works

The basic idea looks like this:

```
                         ┌──→ Condition 1 → Runnable A
                         │
Input ──→ RunnableBranch ┤
                         │
                         ├──→ Condition 2 → Runnable B
                         │
                         └──→ Default → Runnable C
```

`RunnableBranch` checks the conditions in order.

The **first matching condition** is executed.

If none of the conditions match, a **default Runnable** can be used.

![RunnableBranch flow showing input being evaluated against conditions and routed to the first matching Runnable or a default path.](https://miro.medium.com/v2/1*DnWkz1bl9SMXxWlI2D_Etw.png)

_Flow of RunnableBranch showing how input is conditionally routed to different Runnables._

### Building a RunnableBranch

Let’s build a practical example.

Suppose we want to generate a detailed report about a topic.

After generating the report, we can check its length:

- If the report contains more than 300 words, summarize it.
- Otherwise, return the report without further processing.

This gives us a simple example of conditional routing.

As with the previous examples, we can use either **OpenAI** or **Google Gemini** by changing only the model import and initialization.

```python
# If using ChatOpenAI
# from langchain_openai import ChatOpenAI

# If using ChatGoogleGenerativeAI
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import (
    RunnableBranch,
    RunnablePassthrough
)

# If using ChatOpenAI
# Initialize ChatOpenAI
# llm = ChatOpenAI(model="gpt-4o-mini")

# If using ChatGoogleGenerativeAI
# Initialize ChatGoogleGenerativeAI
llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")

# Prompt 1: Generate a detailed report
prompt1 = PromptTemplate(
    template="Write a detailed report about {topic}",
    input_variables=["topic"]
)

# Prompt 2: Summarize the report
prompt2 = PromptTemplate(
    template="Summarize the following report:\n\n{text}",
    input_variables=["text"]
)

# Output parser
parser = StrOutputParser()

# Generate the report
report_gen_chain = prompt1 | llm | parser

# Create conditional branch
branch_chain = RunnableBranch(
    (
        lambda x: len(x.split()) > 300,
        prompt2 | llm | parser
    ),
    RunnablePassthrough()
)

# Combine the chains
final_chain = report_gen_chain | branch_chain

# Run the chain
result = final_chain.invoke({
    "topic": "Russia vs Ukraine"
})

print(result)

# Visualize the chain
final_chain.get_graph().print_ascii()
```

The most important part is the `RunnableBranch`:

```
branch_chain = RunnableBranch(
    (
        lambda x: len(x.split()) > 300,
        prompt2 | llm | parser
    ),
    RunnablePassthrough()
)
```

Here, the condition is:

```
lambda x: len(x.split()) > 300
```

This checks whether the generated report contains more than 300 words.

If the condition is **True**, the report is passed through:

```
prompt2 | llm | parser
```

which generates a summary.

If the condition is **False**, the default:

```
RunnablePassthrough()
```

returns the original report without modifying it.

### Understanding the Example

The complete workflow looks like this:

![RunnableBranch example showing a generated report being checked for length, with long reports sent to a summarization chain and shorter reports passed through unchanged.](https://miro.medium.com/v2/1*KcSaKOnDiR85rIyAq4g78w.png)

_Example of RunnableBranch routing a generated report based on its word count._

Let’s break it down:

- Input: The workflow receives a topic such as Russia vs Ukraine.
- Report Generation: The first prompt asks the model to generate a detailed report.
- Output Parser: StrOutputParser converts the model response into a string.
- Condition: RunnableBranch checks the number of words in the generated report.
- Long Report: If the report has more than 300 words, it is sent to the summarization prompt.
- Short Report: If the condition is not satisfied, RunnablePassthrough returns the original report.
- Final Output: The workflow returns either the generated summary or the original report.

The workflow can be represented as:

```
                       ┌──→ > 300 words → Summarize
Generated Report ──────┤
                       └──→ Otherwise → Return Original
```

This is similar to writing normal Python logic:

```
if len(text.split()) > 300:
    summarize(text)
else:
    return text
```

The difference is that `RunnableBranch` lets us express this decision **as part of a composable LangChain workflow**.

### Why Is `RunnableBranch` Useful?

Real-world AI applications often need to make decisions based on the input or an intermediate result.

For example, a workflow could:

- Route long content to a summarization chain.
- Route short content directly to the next step.
- Choose different prompts based on the input.
- Route requests to different models or tools.
- Handle different types of user queries with specialized workflows.

The important idea is that the workflow doesn’t have to follow one fixed path.

It can **choose a path based on a condition**.

### Visualizing the RunnableBranch

Just like the previous Runnable primitives, we can inspect the workflow using:

```
final_chain.get_graph().print_ascii()
```

![Graph visualization showing a report generation sequence followed by a conditional branch that routes the result to either summarization or passthrough.](https://miro.medium.com/v2/1*miHNgXsoPKBneNQLW4HK2w.png)

_Graph representation of a RunnableBranch workflow showing conditional execution paths._

The graph helps us understand where the decision point exists in the workflow and which paths can be executed.

### OpenAI or Gemini?

Once again, the workflow remains the same.

Only the model setup changes:

```python
# OpenAI
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4o-mini")
```

or:

```python
# Google Gemini
from langchain_google_genai import ChatGoogleGenerativeAI

llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")
```

Everything involving `RunnableBranch` remains unchanged.

> `RunnableBranch`**allows a LangChain workflow to conditionally route input to different Runnables based on custom logic, similar to an**`if / elif / else`**structure.**

With `RunnableBranch`, we have now covered the main Runnable primitives from this part:

- **RunnableSequence** → execute steps sequentially.
- **RunnableParallel** → execute independent tasks in parallel.
- **RunnablePassthrough** → preserve the original input.
- **RunnableLambda** → integrate custom Python logic.
- **RunnableBranch** → conditionally choose a workflow path.

There is still one important piece that brings these concepts together: **LangChain Expression Language (LCEL)**.

Next, we’ll see how the pipe operator (`|`) allows us to compose these Runnables into clean and readable workflows.

## LangChain Expression Language (LCEL)

So far, we have explored the main Runnable primitives:

- **RunnableSequence** → execute steps sequentially.
- **RunnableParallel** → execute independent tasks in parallel.
- **RunnablePassthrough** → pass the input through unchanged.
- **RunnableLambda** → add custom Python logic.
- **RunnableBranch** → conditionally route data.

Now let’s see how LangChain allows us to **combine these building blocks into clean and readable workflows**.

This is where **LangChain Expression Language (LCEL)** comes in.

LCEL, or **LangChain Expression Language**, is used to connect AI building blocks such as prompts, models, data retrievers, and output parsers using the **pipe (**`|`**) operator**.

Instead of writing a workflow with many individual steps, we can connect the components in the order we want:

```
chain = prompt | llm | output_parser
```

The output from one component automatically becomes the input to the next.

### How LCEL Works

The basic idea is:

```
Prompt
   ↓
LLM
   ↓
Output Parser
   ↓
Final Output
```

Using LCEL, we can express the same workflow as:

```
chain = prompt | llm | output_parser
```

The pipe operator makes the data flow easy to understand directly from the code.

### Runnable Interface

At the heart of LCEL are **Runnables**.

Runnables are modular components that encapsulate functions or operations and can be connected together to form workflows.

Because LangChain components implement the Runnable interface, they can be composed using the pipe (`|`) operator.

For example:

```
chain = prompt | llm | output_parser
```

Here:

- prompt is a Runnable.
- llm is a Runnable.
- output_parser is a Runnable.

The output of `prompt` becomes the input to `llm`, and the output of `llm` becomes the input to `output_parser`.

```
Prompt
  │
  │ output
  ▼
LLM
  │
  │ output
  ▼
Output Parser
  │
  ▼
Final Output
```

This gives us a simple way to build data flows by connecting individual components.

### Declarative Chains

LCEL allows us to define workflows in a **declarative** way.

Instead of focusing on every individual execution step, we describe **how the components should be connected**.

For example:

```
chain = prompt | llm | output_parser
```

We can immediately understand the structure:

```
Prompt → LLM → Output Parser
```

This makes the workflow easier to read and understand compared with writing each operation separately.

It also makes individual components easier to replace.

For example, we could change the model:

```python
# OpenAI
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4o-mini")
```

or:

```python
# Google Gemini
from langchain_google_genai import ChatGoogleGenerativeAI

llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")
```

while keeping the rest of the chain unchanged:

```
chain = prompt | llm | output_parser
```

This is the same idea we have seen throughout this part: **the workflow can be composed from reusable Runnable components without tightly coupling it to one model provider.**

### Why Use LCEL?

LCEL helps us build AI workflows that are:

- Clean — the pipe syntax makes the data flow easy to read.
- Modular — individual components can be added, removed, or replaced.
- Composable — multiple Runnables can be combined into larger workflows.
- Flexible — different execution patterns can be built using Runnable primitives.
- Easier to understand — the chain structure is visible directly in the code.

For example, a simple workflow:

```
chain = prompt | llm | output_parser
```

can later become a more complex workflow by combining additional Runnables.

The same Runnable primitives we learned earlier can be composed with LCEL to create more sophisticated AI applications.

### Combining Runnables with LCEL

We have already used LCEL syntax in several examples.

For example, our `RunnableBranch` workflow could be written as:

```
report_gen_chain = prompt1 | llm | parser

branch_chain = RunnableBranch(
    (
        lambda x: len(x.split()) > 300,
        prompt2 | llm | parser
    ),
    RunnablePassthrough()
)

final_chain = report_gen_chain | branch_chain
```

Here, LCEL connects the individual components together:

```
Prompt 1
   ↓
LLM
   ↓
Parser
   ↓
RunnableBranch
   ├──→ Summarization Chain
   └──→ Passthrough
```

This shows how LCEL and Runnable primitives work together.

LCEL provides the **syntax for composing the workflow**, while Runnables provide the **building blocks that make up the workflow**.

> **LCEL provides a clean and declarative way to compose LangChain Runnables using the pipe (**`|`**) operator, allowing data to flow naturally from one component to the next.**

Now that we understand what LCEL is and how the Runnable interface fits into it, let’s look at some of the **key features LCEL provides for building and running AI workflows**.

## Key Features of LCEL

Now that we understand what **LangChain Expression Language (LCEL)** is and how it uses the Runnable interface and pipe (`|`) operator, let's look at some of its key features.

### Declarative Syntax Using Pipe Operators

LCEL allows us to construct chains by connecting Runnables with the **pipe (**`|`**) operator**.

For example:

```
chain = prompt | llm | output_parser
```

This creates a clear **left-to-right data flow**:

```
Prompt → LLM → Output Parser
```

The output of each component automatically becomes the input to the next component.

This makes the structure of an AI workflow easy to understand directly from the code.

### Parallel Execution

LCEL also supports **parallel execution** for independent tasks using `RunnableParallel`.

For example:

```
parallel_chain = RunnableParallel({
    "tweet": tweet_chain,
    "linkedin": linkedin_chain
})
```

Here, the two independent chains can process the input in parallel rather than waiting for one task to finish before starting the other.

This can help reduce the **overall execution time** of workflows containing independent operations.

The same `RunnableParallel` we explored earlier is therefore an important part of building efficient LCEL workflows.

### Asynchronous Support

LCEL also supports **asynchronous execution**, which is useful when building applications that need to handle many requests efficiently.

For example, a chain can be invoked asynchronously using:

```
result = await chain.ainvoke(input)
```

This can be particularly useful in applications such as web servers and other high-throughput systems where we don’t want one operation to unnecessarily block another.

### Streaming Output

LCEL supports **streaming**, allowing applications to receive model output incrementally instead of waiting for the complete response.

For example:

```python
for chunk in chain.stream(input):
    print(chunk, end="")
```

Instead of waiting for the entire response, the application can process the output as it becomes available.

This can improve the perceived responsiveness of AI applications, especially when working with language models that generate longer responses.

### Seamless Deployment with LangServe

LCEL chains can also be deployed using **LangServe**, which provides a way to expose LangChain chains as production-ready services.

This makes it easier to take a chain developed with LCEL and make it available to an application through an API.

LangServe also provides capabilities such as:

- Retries — handle temporary failures.
- Fallbacks — use alternative components when needed.
- Scaling — support production workloads.

This makes the transition from building a chain locally to deploying it as part of an application more straightforward.

> **LCEL provides a clean way to build and run composable AI workflows with features such as declarative syntax, parallel execution, asynchronous execution, streaming, and deployment support.**

With the key features of LCEL covered, there’s one final piece we need to understand: **LCEL syntax**.

Next, we’ll build a simple chain using the familiar `prompt | llm | output_parser` pattern and see how the pipe operator connects everything together.

## LCEL Syntax

Using **LangChain Expression Language (LCEL)**, we create chains differently from traditional Chain objects. Instead of explicitly creating a Chain object for every workflow, we can connect Runnables using the **pipe (**`|`**) operator**.

A basic LLM workflow consists of three main components:

- LLM
- Prompt
- Output Parser

These components can be connected together to form a complete chain.

### LLM

An **LLM (Large Language Model)** is the model responsible for generating the response.

LangChain provides a common interface for working with different language models, such as OpenAI and Google Gemini.

For example:

```python
# OpenAI
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4o-mini")
```

Or:

```python
# Google Gemini
from langchain_google_genai import ChatGoogleGenerativeAI

llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")
```

The rest of the LCEL workflow can remain the same regardless of which model we use.

### Prompt

The **Prompt** provides the instructions and input to the LLM.

In LangChain, we can create reusable prompts using `PromptTemplate`.

For example:

```python
from langchain_core.prompts import PromptTemplate

prompt = PromptTemplate(
    template="Write a short explanation about {topic}.",
    input_variables=["topic"]
)
```

Here, `{topic}` is a placeholder that will be replaced with the actual value when we invoke the chain.

### Output Parser

The **Output Parser** defines how the model’s response should be processed before it becomes the final output.

For a simple text response, we can use `StrOutputParser`:

```python
from langchain_core.output_parsers import StrOutputParser

output_parser = StrOutputParser()
```

It converts the model response into a string that we can easily use in our application.

### Chain

A **Chain** ties these components together into a complete workflow.

With LCEL, we can connect them using the pipe (`|`) operator:

```
chain = prompt | llm | output_parser
```

The data flows from left to right:

```
Prompt
   ↓
LLM
   ↓
Output Parser
   ↓
Final Output
```

The output of the `prompt` becomes the input to the `llm`.

Then, the output of the `llm` becomes the input to the `output_parser`.

Finally, the parser produces the final response.

The difference becomes clearer when we compare a traditional approach with an LCEL-based workflow.

![Comparison showing verbose code without LCEL versus a concise LCEL workflow connecting prompt, GPT-4o-mini, and StrOutputParser with the pipe operator.](https://miro.medium.com/v2/1*0yt6J4fYzaUIhGMbCvbpNw.png)

_Comparison of a traditional LLM workflow with an LCEL chain using the pipe operator._

### Understanding the LCEL Example

The image shows how LCEL simplifies the way we connect different components.

On the **left**, the workflow is implemented manually. We need to format the prompt, create the messages, call the OpenAI client, extract the response, and manage the flow ourselves.

On the **right**, LCEL expresses the same basic workflow by composing Runnables:

```
chain = (
    {"topic": RunnablePassthrough()}
    | prompt
    | model
    | output_parser
)
```

The data flows naturally from one component to the next:

```
Input → Prompt Template → LLM → Output Parser → Output
```

This is exactly the idea behind LCEL: **instead of manually coordinating every step, we describe how the components should be connected.**

### Complete Example

Putting the three components together:

```python
# If using ChatOpenAI
# from langchain_openai import ChatOpenAI

# If using ChatGoogleGenerativeAI
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser

# If using ChatOpenAI
# Initialize ChatOpenAI
# llm = ChatOpenAI(model="gpt-4o-mini")

# If using ChatGoogleGenerativeAI
# Initialize ChatGoogleGenerativeAI
llm = ChatGoogleGenerativeAI(model="gemini-2.5-flash")

# Create a prompt
prompt = PromptTemplate(
    template="Write a short explanation about {topic}.",
    input_variables=["topic"]
)

# Create an output parser
output_parser = StrOutputParser()

# Create the LCEL chain
chain = prompt | llm | output_parser

# Run the chain
result = chain.invoke({
    "topic": "Generative AI"
})

print(result)
```

The most important line is:

```
chain = prompt | llm | output_parser
```

This single line defines the complete workflow.

Instead of manually calling each component and passing its output to the next component, LCEL allows us to describe the workflow directly through the pipe operator.

```
Prompt → LLM → Output Parser
```

This is the basic pattern behind many LangChain applications.

### Why the Pipe Operator Matters

The pipe operator makes LCEL workflows **short, readable, and composable**.

For example:

```
chain = prompt | llm | output_parser
```

is immediately understandable as:

> **Take the prompt → send it to the LLM → parse the response.**

And because these components are Runnables, we can continue composing them with other Runnable primitives such as `RunnableParallel`, `RunnablePassthrough`, `RunnableLambda`, and `RunnableBranch`.

This means a simple chain can gradually become a more sophisticated workflow without changing the fundamental way we connect its components.

> **LCEL uses the pipe (**`|`**) operator to connect Runnables such as prompts, models, and output parsers into clean and composable AI workflows.**

## Key Takeaways

Let’s quickly recap what we learned in this part about **Runnables and LangChain Expression Language (LCEL)**.

- Runnables provide a structured and modular way to connect different components and build AI workflows.
- Task-Specific Runnables represent components such as prompts, models, and retrievers that perform specific tasks.
- **RunnableSequence** executes multiple Runnables in a fixed order, where the output of one step becomes the input to the next.
- **RunnableParallel** allows multiple independent Runnables to process data in parallel and return their results together.
- **RunnablePassthrough** preserves the original input without modifying it, which is useful when we need to retain data alongside additional processing.
- **RunnableLambda** allows us to integrate custom Python functions into a Runnable workflow.
- **RunnableBranch** provides conditional routing, allowing a workflow to choose different Runnables based on custom logic.
- LCEL (LangChain Expression Language) provides a clean and declarative way to compose Runnables using the pipe (**|**) operator.
- LCEL supports different workflow capabilities, including sequential composition, parallel execution, asynchronous execution, streaming, and deployment support.
- The Runnable interface is at the heart of LCEL, allowing different components to be composed into flexible and reusable workflows.

> **Runnables provide the building blocks for modular AI workflows, while LCEL makes it simple to compose those building blocks into clean, readable, and flexible chains.**

## Conclusion

In this part, we moved from the **concept of Runnables** to their practical use in building flexible LangChain workflows.

We explored how different Runnable primitives can be combined to control the way data moves through an AI application.

We started with `RunnableSequence`, where components execute one after another. Then we used `RunnableParallel` to execute independent tasks in parallel, `RunnablePassthrough` to preserve the original input, `RunnableLambda` to integrate custom Python logic, and `RunnableBranch` to conditionally route data through different paths.

Finally, we introduced **LangChain Expression Language (LCEL)** and saw how the pipe (`|`) operator makes it simple to connect Runnables into clean and readable workflows.

The main idea is simple:

> **Runnables provide the building blocks, while LCEL provides a clean way to compose those building blocks into practical AI workflows.**

With this foundation, we can move beyond simple model calls and start designing workflows that are **sequential, parallel, conditional, and composable**.

In the next part, we’ll continue building on this foundation and explore the next concept in our LangChain journey.

### What’s Next?

In this part, we explored how **Runnables** provide the building blocks for creating flexible and composable AI workflows. We also saw how `RunnableSequence`, `RunnableParallel`, `RunnablePassthrough`, `RunnableLambda`, and `RunnableBranch` can control how data flows through different parts of an application.

But an AI application needs more than just models and workflows.

To build applications that can work with **real-world knowledge**, we first need a way to bring information from external sources into our LangChain pipeline.

This is where **Document Loaders** come in.

In **Part 10**, we will explore **Document Loaders in LangChain** and learn how different types of data can be loaded into a common `Document` format. This is an important foundation for building **Retrieval-Augmented Generation (RAG)** systems.

We will cover:

- **TextLoader** — loading plain text files.
- **PyPDFLoader** — loading content from PDF files, page by page.
- **DirectoryLoader** — loading multiple documents from a directory.
- **WebBaseLoader** — extracting text from web pages.
- **CSVLoader** — loading CSV data into LangChain Document objects.
- **load()** vs **lazy_load()** — understanding eager and lazy document loading.

We’ll also see how these loaders fit into a larger RAG workflow, where external documents are loaded, processed, and eventually used as context for an LLM.

> **Series:**Generative AI usingLangChain — Part 9 of 18

## Connect with me

**_Connect with me on_**[**_LinkedIn_**](https://www.linkedin.com/in/shubhamnagar234/)**_,_**[**_GitHub_**](https://github.com/shubhamnagar234)**_,_**[**_X (Twitter)_**](https://x.com/nagarshubham234)**_, or explore my_**[**_Portfolio_**](https://shubhamnagar234.vercel.app/)**_._**
