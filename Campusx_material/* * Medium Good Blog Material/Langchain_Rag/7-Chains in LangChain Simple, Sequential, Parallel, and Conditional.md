---
title: "Chains in LangChain: Simple, Sequential, Parallel, and Conditional — Part 7"
author: Shubham Nagar
author_url: "https://medium.com/@shubhamnagar234"
published: 2026-09-22
source: Medium
source_url: "https://medium.com/@shubhamnagar234/chains-in-langchain-simple-sequential-parallel-and-conditional-part-7-d77a8014e4d8"
reading_time: 34 min read
---

# Chains in LangChain: Simple, Sequential, Parallel, and Conditional — Part 7

> A beginner-friendly guide to connecting prompts, LLMs, output parsers, and multiple steps into automated workflows using Chains in LangChain.

Building an LLM application rarely means making just **one model call**.

In a real application, we may need to:

- Create a prompt
- Send it to an LLM
- Parse the response
- Pass that response to another prompt
- Run multiple tasks at the same time
- Choose a different workflow based on a condition

> If we handle every step manually, the code can quickly become difficult to manage.
>
> This is where **Chains** come into the picture.

Chains allow us to connect different LangChain components and create **automated pipelines**, where the output of one step can automatically become the input to the next step.

For example:

> **Prompt → LLM → Output Parser → Output**

Or, for a more complex workflow:

> **Prompt 1 → LLM → Parser → Prompt 2 → LLM → Parser → Final Output**

LangChain also allows us to create workflows where multiple chains run in parallel or where a condition determines which chain should execute.

In this article, we will build these different types of chains step by step.

> **Chains help us connect different components together to build structured and automated LLM workflows.**

## Overview

- _What are Chains?_
- _Why do we need Chains?_
- _Types of Chains_
- _Simple Chains_
- _Sequential Chains_
- _Parallel Chains_
- _Conditional Chains_
- _Key Takeaways_
- _Conclusion_
- _What’s Next?_

## What are Chains?

Building an LLM application often involves more than a single prompt or model call. We may need to perform a series of small steps, such as creating a prompt, sending it to an LLM, parsing the response, and then passing that result to another component.

**Chains** help us connect these different steps into an automated pipeline.

A Chain connects multiple LangChain components — such as **prompts, models, and output parsers** — so that the output from one step is automatically passed as the input to the next step.

For example:

```
Prompt → LLM → Output Parser → Output
```

Here, each component performs a specific task:

- Prompt takes the required input and creates instructions for the model.
- LLM processes the prompt and generates a response.
- Output Parser processes the model’s response into the required format.
- Output is the final result of the pipeline.

Instead of manually taking the output from one step and passing it to the next, a Chain handles this flow automatically.

We can think of chaining as connecting individual building blocks to create a larger LLM-powered application:

```
Input
  ↓
Component 1
  ↓
Component 2
  ↓
Component 3
  ↓
Output
```

This becomes especially useful when an application contains multiple steps. We can connect these steps together to build **more sophisticated and complex workflows** while keeping the data flow organized.

> **Chains connect different LangChain components and automatically pass the output of one step to the next, making it easier to build complex LLM-powered pipelines.**

The basic idea of a Chain can be seen as:

> **Input → Process → Output → Process → Output**

## Why do we need Chains?

Building an LLM application often involves multiple steps. If we manage the data flow between these steps manually, the code can quickly become difficult to understand and maintain.

**Chains simplify this process by automatically handling how data moves from one component to another.**

There are three important reasons why Chains are useful:

### 1. Simplify Data Flow

Chains automatically pass the **output of one step as the input to the next step**. This means we don’t have to manually connect every component ourselves.

For example:

```
Prompt → LLM → Output Parser → Output
```

Without a Chain, we would need to manually handle the output from each component and pass it to the next one.

With a Chain, the flow can be defined more clearly:

```
chain = prompt | llm | parser
```

This makes the code **cleaner, easier to understand, and less prone to errors**.

### 2. Handle Multi-Step Application Logic

Real-world LLM applications often require **multiple LLM calls and different prompt templates**.

For example:

```
Topic
  ↓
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
  ↓
Final Output
```

Managing this flow manually can become messy as the application grows.

Chains allow us to organize these steps into a **clear and structured workflow**, where the output of one step automatically flows into the next.

### 3. Make Scaling Easier

Chains also make individual components more reusable and easier to replace.

For example, suppose our application currently uses **Gemini**:

```
chain = prompt | gemini | parser
```

If we want to switch to **OpenAI**, we can replace the model component:

```
chain = prompt | openai | parser
```

The rest of the workflow — such as the prompt and output parser — can remain unchanged.

This makes it easier to adapt an application as requirements change or as the project grows.

### Why Chains Matter

So, Chains give us three major benefits:

- Simpler data flow — automatically connect the output of one step to the next.
- Multi-step workflows — organize multiple prompts, models, and parsers into a single pipeline.
- Easier scaling — reuse components and switch models or services without redesigning the entire workflow.

> **Chains make complex LLM workflows easier to build, understand, maintain, and scale.**

## Types of Chains

LangChain provides four main types of Chains:

- Simple Chain
- Sequential Chain
- Parallel Chain
- Conditional Chain

We will explore each type individually and understand how it works through examples and implementation.

> **The four types of Chains allow us to build workflows ranging from simple linear pipelines to parallel and condition-based applications.**

## Simple Chains

A **Simple Chain** is the most basic type of Chain in LangChain. It connects components in a **straight-line sequence**, where the output of one component is directly passed as the input to the next.

There is no branching or condition involved.

For example:

```
Input
  ↓
Prompt Template
  ↓
LLM
  ↓
Output Parser
  ↓
Output
```

In our example, we want to study a topic in **easy language without going too deeply into technical details**.

The Simple Chain for this use case is:

```
prompt → llm → parser
```

The flow is:

**Input (**`topic`**) → Prompt Template → LLM → Output Parser (optional) → Output**

### Flow

![Simple Chain flow showing a topic input passing through a Prompt Template, LLM, optional Output Parser, and final output.](https://miro.medium.com/v2/1*DWwSKgLieStnPSZ4e6WCLw.png)

_Flow of a Simple Chain connecting an input, prompt template, LLM, and output parser._

### Example

For our implementation, we provide **cricket** as the topic and ask the model to generate five interesting facts.

The flow looks like:

```
{'topic': 'cricket'}
        ↓
PromptTemplate
        ↓
LLM
        ↓
StrOutputParser
        ↓
Five interesting facts about cricket
```

![Simple Chain example showing cricket as input, a PromptTemplate generating instructions, Gemini 2.5 Flash producing facts, StrOutputParser converting the response to a string, and the final response.](https://miro.medium.com/v2/1*uNciZAU0vHxm7JKob8bTRA.png)

_Example of a Simple Chain generating five interesting facts about cricket._

We will implement this Simple Chain using **Google Gemini** first and then use the same workflow with **OpenAI**.

### Google Gemini Example

Let’s start by implementing the Simple Chain using **Google Gemini**.

The complete code from our project is:

```python
from langchain_google_genai import GoogleGenerativeAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from dotenv import load_dotenv

load_dotenv()

llm = GoogleGenerativeAI(model="gemini-2.5-flash")

prompt = PromptTemplate(
    template='Generate 5 interesting facts about {topic}',
    input_variables=['topic']
)

parser = StrOutputParser()

chain = prompt | llm | parser

result = chain.invoke({'topic':'cricket'})
# print(result)

chain.get_graph().print_ascii()
```

This implementation uses `GoogleGenerativeAI` with `gemini-2.5-flash`, followed by `StrOutputParser`. The chain is created using `prompt | llm | parser`.

### Understanding the Code

1. Import the required components

```python
from langchain_google_genai import GoogleGenerativeAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from dotenv import load_dotenv
```

We import:

- **GoogleGenerativeAI** — to use Google's Gemini model.
- **PromptTemplate** — to create a prompt with a dynamic {topic} variable.
- **StrOutputParser** — to convert the LLM response into a string.
- **load_dotenv** — to load environment variables.

**2. Load environment variables**

```
load_dotenv()
```

This loads the environment variables required by the application.

**3. Create the LLM**

```
llm = GoogleGenerativeAI(model="gemini-2.5-flash")
```

Here, we create the Gemini model using `gemini-2.5-flash`.

**4. Create the Prompt Template**

```
prompt = PromptTemplate(
    template='Generate 5 interesting facts about {topic}',
    input_variables=['topic']
)
```

The prompt contains a dynamic `{topic}` variable.

When we invoke the chain with:

```
{'topic': 'cricket'}
```

the prompt becomes:

```
Generate 5 interesting facts about cricket
```

**5. Create the Output Parser**

```
parser = StrOutputParser()
```

The `StrOutputParser` processes the LLM response and returns the result as a string.

**6. Create the Simple Chain**

```
chain = prompt | llm | parser
```

This is the most important line.

The `|` operator connects the components together:

```
PromptTemplate → Gemini 2.5 Flash → StrOutputParser
```

The output of the `PromptTemplate` becomes the input to the LLM, and the output of the LLM becomes the input to the parser.

**7. Invoke the Chain**

```
result = chain.invoke({'topic':'cricket'})
```

We provide `cricket` as the input topic.

The complete chain then executes automatically:

```
cricket
   ↓
PromptTemplate
   ↓
Gemini 2.5 Flash
   ↓
StrOutputParser
   ↓
Final Result
```

### Output

The output will be a string containing five interesting facts about cricket.

For example:

```
1. Cricket originated in England and has been played for several centuries.
2. A cricket team consists of 11 players.
3. Test cricket matches can last up to five days.
4. The Cricket World Cup is one of the major international cricket tournaments.
5. Cricket is especially popular in countries such as India, Australia, England, and New Zeakand.
```

The exact wording can vary because the response is generated by the LLM.

### OpenAI Example

Now let’s implement the **same Simple Chain using OpenAI**.

The interesting part is that the overall chain structure does not change.

The complete code is:

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from dotenv import load_dotenv

load_dotenv()
llm = ChatOpenAI(model="gpt-4o-mini")
prompt = PromptTemplate(
    template='Generate 5 interesting facts about {topic}',
    input_variables=['topic']
)
parser = StrOutputParser()
chain = prompt | llm | parser
result = chain.invoke({'topic':'cricket'})
print(result)
chain.get_graph().print_ascii()
```

This implementation uses `ChatOpenAI` with `gpt-4o-mini`, while keeping the same `PromptTemplate`, `StrOutputParser`, and chain composition.

### Understanding the Code

The first few steps are almost identical to the Gemini implementation.

**1. Create the OpenAI model**

```
llm = ChatOpenAI(model="gpt-4o-mini")
```

Instead of `GoogleGenerativeAI`, we use `ChatOpenAI`.

**2. Create the Prompt Template**

```
prompt = PromptTemplate(
    template='Generate 5 interesting facts about {topic}',
    input_variables=['topic']
)
```

The Prompt Template remains exactly the same.

**3. Create the Output Parser**

```
parser = StrOutputParser()
```

The same `StrOutputParser` is used here as well.

**4. Create the Chain**

```
chain = prompt | llm | parser
```

Again, the structure remains:

```
PromptTemplate → OpenAI → StrOutputParser
```

**5. Invoke the Chain**

```python
result = chain.invoke({'topic':'cricket'})
print(result)
```

The topic is passed to the chain, and the complete workflow executes automatically.

### Output

The OpenAI chain also returns a string containing five interesting facts about cricket.

For example:

```
1. Cricket is believed to have originated in England.
2. Each cricket team has 11 players.
3. A Test match can be played over a maximum of five days.
4. The Cricket World Cup is one of the most important international cricket tournaments.
5. Cricket has a particularly large following in India and several other countries.
```

Again, the exact response may vary because it is generated by the model.

### Visualizing the Chain

The project also uses:

```
chain.get_graph().print_ascii()
```

This allows us to visualize the structure of the chain.

The resulting graph represents the flow:

```
PromptInput
     *
     *
PromptTemplate
     *
     *
GoogleGenerativeAI
     *
     *
StrOutputParser
     *
     *
StrOutputParserOutput
```

![ASCII flow showing PromptInput passing through PromptTemplate, GoogleGenerativeAI, StrOutputParser, and the final parser output.](https://miro.medium.com/v2/1*YZQtZ9KADfZA6o7DzNpG8Q.png)

_ASCII graph showing the components of the Google Gemini Simple Chain._

### Comparing Both Implementations

The two implementations use different LLM providers, but the surrounding Chain remains almost identical.

### Google Gemini

```
Input
  ↓
PromptTemplate
  ↓
GoogleGenerativeAI
  ↓
StrOutputParser
  ↓
Output
```

### OpenAI

```
Input
  ↓
PromptTemplate
  ↓
ChatOpenAI
  ↓
StrOutputParser
  ↓
Output
```

The important point is that only the **LLM component** changes.

```
# Google Gemini
llm = GoogleGenerativeAI(model="gemini-2.5-flash")

# OpenAI
llm = ChatOpenAI(model="gpt-4o-mini")
```

The Prompt Template, Output Parser, and Chain composition can remain the same.

This demonstrates one of the benefits of using LangChain: we can build our workflow around standardized components and change the model without redesigning the complete pipeline.

### Understanding the Complete Flow

The Simple Chain can now be understood as:

```
Input
  ↓
PromptTemplate
  ↓
LLM
  ↓
StrOutputParser
  ↓
Output
```

For our example:

```
{'topic': 'cricket'}
        ↓
PromptTemplate
        ↓
"Generate 5 interesting facts about cricket"
        ↓
LLM
        ↓
Raw LLM Response
        ↓
StrOutputParser
        ↓
Final String Output
```

So, the main idea behind a **Simple Chain** is straightforward: each component performs one step, and the output of that step automatically becomes the input to the next component.

> **A Simple Chain connects components in a straight-line workflow, where the output of each step becomes the input to the next.**

## Sequential Chains

A **Sequential Chain** is a more advanced type of Chain in LangChain where multiple components are connected and executed **one after another**.

Unlike a Simple Chain, which usually contains a single sequence such as:

```
Prompt → LLM → Output Parser
```

a Sequential Chain can contain **multiple prompt templates, LLM calls, output parsers, and other components**.

The key idea is simple:

> **The output of the current step becomes the input to the next step.**

There is no branching or conditional logic in a Sequential Chain. The components are executed in a **fixed, sequential order**.

For example:

```
Input
  ↓
Prompt Template 1
  ↓
LLM 1
  ↓
Output Parser
  ↓
Prompt Template 2
  ↓
LLM 2
  ↓
Output Parser
  ↓
Output
```

### Example

Let’s consider a task that involves two phases:

1. Generate a detailed report about a topic.
2. Generate a 5-point summary from that report.

The output of the first phase becomes the input to the second phase.

```
Input
  ↓
Explanation Prompt
  ↓
LLM
  ↓
StrOutputParser
  ↓
Detailed Report
  ↓
Summary Prompt
  ↓
LLM
  ↓
StrOutputParser
  ↓
5-Point Summary
```

In this example, we have two Prompt Templates:

- **explaination_prompt** — generates a detailed report about the topic.
- **summary_prompt** — takes the detailed report as input and generates a 5-point summary.

### Flow

![Diagram showing a topic input flowing through Prompt Template 1, LLM, Output Parser, Prompt Template 2, LLM, Output Parser, and final output in a sequential workflow.](https://miro.medium.com/v2/1*5_AKVcTjhtyIEeOo4pz42Q.png)

_Flow of a Sequential Chain connecting multiple prompts, LLM calls, output parsers, and a final output._

### Example

![Diagram showing Generative AI as the input, Gemini 2.5 Flash generating a detailed report, and a second Gemini 2.5 Flash call generating a five-point summary from that report.](https://miro.medium.com/v2/1*l7wPZTnoyy4eBHsAeEkb4w.png)

_Example of a Sequential Chain generating a detailed report and then a 5-point summary._

We will implement this Sequential Chain using **Google Gemini** first and then use the same workflow with **OpenAI**.

### Google Gemini Example

Let’s start by implementing the Sequential Chain using **Google Gemini**.

The complete code from our project is:

```python
from langchain_google_genai import GoogleGenerativeAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser

from dotenv import load_dotenv
load_dotenv()
llm = GoogleGenerativeAI(model="gemini-2.5-flash")
# Prompt 1 : Explanation
explaination_prompt = PromptTemplate(
    template='Generate a detailed report on {topic}',
    input_variables=['topic']
)
# Prompt 2 : Summary
summary_prompt = PromptTemplate(
    template='Generate a 5 pointer summary from the following text \n {text}',
    input_variables=['text']
)
parser = StrOutputParser()
chain = explaination_prompt | llm | parser | summary_prompt | llm | parser
result = chain.invoke({"topic": "Generative AI"})
# print(result)
chain.get_graph().print_ascii()
```

This implementation uses `GoogleGenerativeAI` with `gemini-2.5-flash` and connects two Prompt Templates, two LLM calls, and `StrOutputParser` into one sequential pipeline.

### Understanding the Code

**1. Import the required components**

```python
from langchain_google_genai import GoogleGenerativeAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from dotenv import load_dotenv
```

We import:

- **GoogleGenerativeAI** — to use Google's Gemini model.
- **PromptTemplate** — to create reusable prompts with input variables.
- **StrOutputParser** — to convert the LLM response into a string.
- **load_dotenv** — to load environment variables.

**2. Load environment variables**

```
load_dotenv()
```

This loads the environment variables required by the application.

**3. Create the LLM**

```
llm = GoogleGenerativeAI(model="gemini-2.5-flash")
```

Here, we create the Gemini model using `gemini-2.5-flash`.

The same LLM is used for both stages of our Sequential Chain.

**4. Create the first Prompt Template**

```
explaination_prompt = PromptTemplate(
    template='Generate a detailed report on {topic}',
    input_variables=['topic']
)
```

This is our first prompt.

It takes `topic` as input and asks the LLM to generate a detailed report.

For example, when we invoke the chain with:

```json
{"topic": "Generative AI"}
```

the prompt becomes:

```
Generate a detailed report on Generative AI
```

**5. Create the second Prompt Template**

```
summary_prompt = PromptTemplate(
    template='Generate a 5 pointer summary from the following text \n {text}',
    input_variables=['text']
)
```

This is our second prompt.

Notice that it expects an input variable called `{text}`.

Where does this `text` come from?

It comes from the **output of the first stage**.

So the detailed report generated by the first LLM becomes the input to this Prompt Template.

**6. Create the Output Parser**

```
parser = StrOutputParser()
```

We use `StrOutputParser` to convert the LLM response into a plain string.

This allows the generated report to be passed cleanly into the next Prompt Template.

**7. Create the Sequential Chain**

```
chain = explaination_prompt | llm | parser | summary_prompt | llm | parser
```

This is the most important line.

The `|` operator connects all the components together.

The complete structure is:

```
Explanation Prompt
        ↓
      Gemini
        ↓
 StrOutputParser
        ↓
  Summary Prompt
        ↓
      Gemini
        ↓
 StrOutputParser
        ↓
     Final Output
```

Here, the output of each component automatically becomes the input to the next component.

**8. Invoke the Chain**

```
result = chain.invoke({"topic": "Generative AI"})
```

We provide `Generative AI` as the input topic.

The complete Sequential Chain then executes automatically:

```
"Generative AI"
       ↓
Explanation Prompt
       ↓
Gemini
       ↓
StrOutputParser
       ↓
Detailed Report
       ↓
Summary Prompt
       ↓
Gemini
       ↓
StrOutputParser
       ↓
Final 5-Point Summary
```

### Output

The final output will be a **5-point summary of Generative AI**.

For example:

```
1. Generative AI is a branch of artificial intelligence that creates new content.
2. It can generate text, images, audio, video, and code.
3. Foundation models are an important part of modern Generative AI systems.
4. Generative AI is used across areas such as education, software development, and customer support.
5. It is enabling applications that can automate and simplify many creative and knowledge-based tasks.
```

The exact wording can vary because the response is generated by the LLM.

The important thing to notice is that this output is **not generated directly from the original topic**. First, Gemini generates a detailed report, and that report is then passed to the second prompt to generate the final summary.

### OpenAI Example

Now let’s implement the **same Sequential Chain using OpenAI**.

The interesting part is that the overall workflow does not change.

The complete code from our project is:

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser

from dotenv import load_dotenv
load_dotenv()
llm = ChatOpenAI()
explaination_prompt = PromptTemplate(
    template="Generate a detailed report on {topic}",
    input_variables=["topic"]
)
summary_prompt = PromptTemplate(
    template="Generate a 5 pointer summary from the following text \n {text}",
    input_variables=["text"],
)
parser = StrOutputParser()
chain = explaination_prompt | llm | parser | summary_prompt | llm | parser
result = chain.invoke({"topic": "Generative AI"})
print(result)
chain.get_graph().print_ascii()
```

This implementation follows the same two-stage Sequential Chain as the Gemini version: explanation prompt → LLM → parser → summary prompt → LLM → parser.

### Understanding the Code

The overall structure is almost identical to the Gemini implementation.

**1. Create the OpenAI model**

```
llm = ChatOpenAI()
```

Instead of `GoogleGenerativeAI`, we use `ChatOpenAI`.

**2. Create the Explanation Prompt**

```
explaination_prompt = PromptTemplate(
    template="Generate a detailed report on {topic}",
    input_variables=["topic"]
)
```

The first Prompt Template remains the same.

It takes the topic and asks the LLM to generate a detailed report.

**3. Create the Summary Prompt**

```
summary_prompt = PromptTemplate(
    template="Generate a 5 pointer summary from the following text \n {text}",
    input_variables=["text"],
)
```

The second Prompt Template expects the detailed report as `{text}`.

This is where the Sequential Chain becomes useful: the output from the first stage is automatically passed into this prompt.

**4. Create the Output Parser**

```
parser = StrOutputParser()
```

We use the same `StrOutputParser` as in the Gemini implementation.

**5. Create the Sequential Chain**

```
chain = explaination_prompt | llm | parser | summary_prompt | llm | parser
```

The structure remains exactly the same:

```
Prompt 1
   ↓
OpenAI
   ↓
StrOutputParser
   ↓
Prompt 2
   ↓
OpenAI
   ↓
StrOutputParser
   ↓
Final Output
```

Only the LLM component has changed.

**6. Invoke the Chain**

```
result = chain.invoke({"topic": "Generative AI"}
```

We provide the topic as input.

The chain then automatically performs both stages.

### Output

The final result will be a **5-point summary generated from the detailed report**.

For example:

```
1. Generative AI creates new content by learning patterns from existing data.
2. It is powered by large foundation models trained on diverse datasets.
3. Generative AI can produce text, images, audio, video, and code.
4. It is being used in many industries and applications.
5. It is becoming an important part of modern AI-powered software.
```

Again, the exact response can vary because it is generated by the model.

### Visualizing the Chain

We can also visualize the Sequential Chain using:

```
chain.get_graph().print_ascii()
```

This represents the structure of our chain as a graph.

The flow is:

```
PromptInput
     *
     *
PromptTemplate
     *
     *
GoogleGenerativeAI
     *
     *
StrOutputParser
     *
     *
PromptTemplate
     *
     *
GoogleGenerativeAI
     *
     *
StrOutputParser
     *
     *
StrOutputParserOutput
```

![ASCII graph showing PromptInput flowing through a PromptTemplate, GoogleGenerativeAI, StrOutputParser, another PromptTemplate, another GoogleGenerativeAI call, and a final StrOutputParser output.](https://miro.medium.com/v2/1*VQOBcFXC2SFofDXZqLwPBQ.png)

_ASCII graph showing the sequential flow of two Prompt Templates, two LLM calls, and two output parsers._

### Comparing Both Implementations

The Google Gemini and OpenAI implementations follow the **same Sequential Chain structure**.

The only major difference is the **LLM component** being used.

### Google Gemini

```
Input
  ↓
Explanation Prompt
  ↓
GoogleGenerativeAI
  ↓
StrOutputParser
  ↓
Summary Prompt
  ↓
GoogleGenerativeAI
  ↓
StrOutputParser
  ↓
Output
```

### OpenAI

```
Input
  ↓
Explanation Prompt
  ↓
ChatOpenAI
  ↓
StrOutputParser
  ↓
Summary Prompt
  ↓
ChatOpenAI
  ↓
StrOutputParser
  ↓
Output
```

The important point is that the **Prompt Templates, Output Parser, and Sequential Chain structure remain the same**.

Only the LLM implementation changes:

```
# Google Gemini
llm = GoogleGenerativeAI(model="gemini-2.5-flash")

# OpenAI
llm = ChatOpenAI()
```

The chain itself remains:

```
chain = explaination_prompt | llm | parser | summary_prompt | llm | parser
```

This shows how LangChain allows us to keep the overall application workflow consistent while switching between different LLM providers.

The complete Sequential Chain can therefore be viewed as:

```
Prompt 1
   ↓
LLM 1
   ↓
Parser
   ↓
Prompt 2
   ↓
LLM 2
   ↓
Parser
   ↓
Output
```

The important difference from a Simple Chain is that here we have **multiple stages**, where the output generated by the first stage is passed into the next stage.

### Understanding the Complete Flow

Let’s put everything together.

Our Sequential Chain is:

```
Input
  ↓
PromptTemplate 1
  ↓
LLM 1
  ↓
StrOutputParser
  ↓
Detailed Report
  ↓
PromptTemplate 2
  ↓
LLM 2
  ↓
StrOutputParser
  ↓
Final Output
```

For our **Generative AI** example:

```json
{"topic": "Generative AI"}
            ↓
    Explanation Prompt
            ↓
      "Generate a detailed
       report on Generative AI"
            ↓
           LLM
            ↓
    StrOutputParser
            ↓
      Detailed Report
            ↓
      Summary Prompt
            ↓
    "Generate a 5 pointer
     summary from the following text"
            ↓
           LLM
            ↓
    StrOutputParser
            ↓
     5-Point Summary
```

This is the core idea behind **Sequential Chains**.

The first LLM call does not directly produce the final result. Instead, its output is passed to the next stage, which performs another operation.

We can continue adding more steps to the pipeline when our application requires a more complex sequence.

For example:

```
Prompt
  ↓
LLM
  ↓
Parser
  ↓
Prompt
  ↓
LLM
  ↓
Parser
  ↓
Prompt
  ↓
LLM
  ↓
Output
```

However, all of these steps still execute in a fixed order. **There is no branching or conditional logic in a Sequential Chain.**

> **A Sequential Chain connects multiple components in a fixed order, where the output of one step automatically becomes the input to the next.**

## Parallel Chains

A **Parallel Chain** is a type of Chain in LangChain that allows multiple **sub-chains to run in parallel**.

Unlike a Sequential Chain, where one step waits for the previous step to finish, a Parallel Chain can execute multiple independent sub-chains **at the same time**.

A Parallel Chain can be represented as:

```
                    ┌──→ Sub-Chain 1 ──→ Output 1
                    │
Input ──────────────┼──→ Sub-Chain 2 ──→ Output 2
                    │
                    └──→ Sub-Chain 3 ──→ Output 3
                                      ↓
                              Combined Output
```

Each sub-chain is independent, meaning the output of one sub-chain does not affect the output of another.

The basic workflow is:

1. Each sub-chain is independent and has its own input and output.
2. All sub-chains are executed simultaneously.
3. The Parallel Chain waits until all sub-chains finish.
4. The outputs of all sub-chains are combined into the final result.

The output of a Parallel Chain is a **dictionary**, where the **key represents the name of the sub-chain** and the **value represents its output**.

For example:

```json
{
    "facts": "...",
    "definition": "...",
    "use_case": "..."
}
```

### Example

Let’s consider a simple use case.

We provide a topic such as **Artificial Intelligence**. From the same input, we want to perform three independent tasks:

- Generate five interesting facts.
- Generate a concise definition.
- Generate a real-world use case.

These tasks do not depend on each other, so there is no reason to execute them one after another.

Instead, we can execute all three sub-chains in parallel:

```
                         Input
                           ↓
                    RunnableParallel
                     /      |      \
                    /       |       \
                   ↓        ↓        ↓
               Facts    Definition  Use Case
                 ↓         ↓          ↓
                LLM       LLM        LLM
                 ↓         ↓          ↓
               Parser    Parser     Parser
                    \       |       /
                     \      |      /
                      ↓     ↓     ↓
                     Combined Result
```

In this example, we create three independent chains:

- **facts** — generates five interesting facts.
- **definition** — generates a concise definition.
- **use_case** — generates a real-world use case.

These chains are combined using the `RunnableParallel` runnable.

### Flow

![Diagram showing an input being passed to RunnableParallel, which distributes it to three independent Prompt Template, LLM, and Output Parser pipelines before combining their results.](https://miro.medium.com/v2/1*64xnPKxy86WIaTbyi0-RHA.png)

_Flow of a Parallel Chain where multiple independent sub-chains execute simultaneously and their outputs are combined._

### Example

![Diagram showing Artificial Intelligence as input to RunnableParallel, which runs three Gemini 2.5 Flash sub-chains in parallel to generate facts, a definition, and a real-world use case.](https://miro.medium.com/v2/1*LDz28LFJrVi4wPvK2jm0kg.png)

_Example of a Parallel Chain generating facts, a definition, and a real-world use case from the same topic._

We will implement this Parallel Chain using **Google Gemini** first and then look at another implementation using **OpenAI and Anthropic**.

### Why Use a Parallel Chain?

There are two important reasons to use a Parallel Chain.

### 1. Speed Optimization

Parallel Chains can execute independent sub-chains **simultaneously**.

For example, suppose we have three independent chains and each one takes approximately **2 seconds** to execute.

If we execute them sequentially:

```
Chain 1 → 2 seconds
Chain 2 → 2 seconds
Chain 3 → 2 seconds

Total ≈ 6 seconds
```

With parallel execution:

```
Chain 1 ─┐
Chain 2 ─┼→ execute together → ≈ 2 seconds
Chain 3 ─┘
```

So, when the tasks are independent, parallel execution can significantly reduce the overall execution time.

### 2. Independent Chains

Parallel Chains are useful when multiple tasks use the same input but **do not depend on each other’s output**.

For example, given the same document, we might want to:

- Generate a summary.
- Extract key topics.
- Generate questions.

The document can be provided to all three chains independently:

```
                    Document
                       ↓
               ┌───────┼───────┐
               ↓       ↓       ↓
            Summary  Topics  Questions
```

The output of the Summary chain does not need to be passed to the Topics chain or the Questions chain.

This makes the tasks good candidates for parallel execution.

### Google Gemini Example

Let’s implement the Parallel Chain using **Google Gemini**.

The complete code from our project is:

```python
from langchain_google_genai import GoogleGenerativeAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnableParallel

from dotenv import load_dotenv
load_dotenv()

llm = GoogleGenerativeAI(model="gemini-2.5-flash")
parser = StrOutputParser()

# Prompt 1: Facts
fact_prompt = PromptTemplate(
    input_variables=["topic"],
    template="Give five interesting short facts about: {topic}"
)

# Prompt 2: Definition
definition_prompt = PromptTemplate(
    input_variables=["topic"],
    template="Give a concise definition of: {topic}"
)

# Prompt 3: Use Case
usecase_prompt = PromptTemplate(
    input_variables=["topic"],
    template="What is a real-world use case of: {topic}?"
)

# Run all chains in parallel
parallel_chain = RunnableParallel({
    "facts": fact_prompt | llm | parser,
    "definition": definition_prompt | llm | parser,
    "use_case": usecase_prompt | llm | parser
})

# Invoke parallel chain
result = parallel_chain.invoke({"topic": "Artificial Intelligence"})

# print(type(result))
# print(result)
# print("\n📌 Facts:\n", result["facts"])
# print("\n📘 Definition:\n", result["definition"])
# print("\n🛠️ Use Case:\n", result["use_case"])

parallel_chain.get_graph().print_ascii()
```

This implementation creates three independent chains and combines them using `RunnableParallel`. The project invokes the parallel chain with **Artificial Intelligence** as the topic.

### Understanding the Code

**1. Import the required components**

```python
from langchain_google_genai import GoogleGenerativeAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnableParallel
```

We import:

- **GoogleGenerativeAI** — to use the Gemini model.
- **PromptTemplate** — to create the three prompts.
- **StrOutputParser** — to convert each LLM response into a string.
- **RunnableParallel** — to execute the independent chains in parallel.

**2. Create the LLM**

```
llm = GoogleGenerativeAI(model="gemini-2.5-flash")
```

Here, we create the Gemini 2.5 Flash model.

The same model is used by all three sub-chains.

**3. Create the Output Parser**

```
parser = StrOutputParser()
```

Each sub-chain uses `StrOutputParser` to convert the model response into a string.

**4. Create the first Prompt Template**

```
fact_prompt = PromptTemplate(
    input_variables=["topic"],
    template="Give five interesting short facts about: {topic}"
)
```

This prompt is responsible for generating five interesting facts about the topic.

**5. Create the second Prompt Template**

```
definition_prompt = PromptTemplate(
    input_variables=["topic"],
    template="Give a concise definition of: {topic}"
)
```

This prompt generates a concise definition of the topic.

**6. Create the third Prompt Template**

```
usecase_prompt = PromptTemplate(
    input_variables=["topic"],
    template="What is a real-world use case of: {topic}?"
)
```

This prompt generates a real-world use case for the topic.

Notice that all three prompts use the same input variable:

```
{topic}
```

However, their tasks are completely independent.

**7. Create the Parallel Chain**

Now comes the most important part:

```
parallel_chain = RunnableParallel({
    "facts": fact_prompt | llm | parser,
    "definition": definition_prompt | llm | parser,
    "use_case": usecase_prompt | llm | parser
})
```

`RunnableParallel` receives a dictionary of sub-chains.

The keys:

```
facts
definition
use_case
```

identify each sub-chain.

The values are the actual chains:

```
fact_prompt → LLM → parser

definition_prompt → LLM → parser

usecase_prompt → LLM → parser
```

These three chains can execute independently.

**8. Invoke the Parallel Chain**

```
result = parallel_chain.invoke({"topic": "Artificial Intelligence"})
```

We provide a single input:

```json
{"topic": "Artificial Intelligence"}
```

The input is then provided to all three sub-chains.

Conceptually:

```
Artificial Intelligence
          ↓
    RunnableParallel
     /      |       \
    ↓       ↓        ↓
  Facts  Definition  Use Case
    ↓       ↓        ↓
   LLM     LLM      LLM
    ↓       ↓        ↓
 Parser   Parser   Parser
     \      |       /
      \     |      /
       Combined Result
```

### Output

The result is a **dictionary** containing the output of each sub-chain.

For example:

```json
{
    "facts": "1. Artificial Intelligence enables machines to perform tasks that normally require human intelligence.\n2. ...",
    "definition": "Artificial Intelligence is the field of creating systems that can perform tasks requiring human-like intelligence.",
    "use_case": "A real-world use case of AI is customer support chatbots that can understand and respond to user queries."
}
```

The exact wording will vary because the responses are generated by the LLM.

The important part is the structure:

```
result["facts"]
result["definition"]
result["use_case"]
```

Each key gives us the output of its corresponding sub-chain.

### OpenAI Example

Now let’s look at another implementation of a Parallel Chain.

In the project, the OpenAI version uses **OpenAI for one sub-chain and Anthropic for the other**, followed by another OpenAI call to merge their outputs.

The complete project code is:

```python
from langchain_openai import ChatOpenAI
from langchain_anthropic import ChatAnthropic
from dotenv import load_dotenv
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain.schema.runnable import RunnableParallel

load_dotenv()

model1 = ChatOpenAI()

model2 = ChatAnthropic(model_name='claude-3-7-sonnet-20250219')

prompt1 = PromptTemplate(
    template='Generate short and simple notes from the following text \n {text}',
    input_variables=['text']
)

prompt2 = PromptTemplate(
    template='Generate 5 short question answers from the following text \n {text}',
    input_variables=['text']
)

prompt3 = PromptTemplate(
    template='Merge the provided notes and quiz into a single document \n notes -> {notes} and quiz -> {quiz}',
    input_variables=['notes', 'quiz']
)

parser = StrOutputParser()

parallel_chain = RunnableParallel({
    'notes': prompt1 | model1 | parser,
    'quiz': prompt2 | model2 | parser
})

merge_chain = prompt3 | model1 | parser

chain = parallel_chain | merge_chain

text = """
Support vector machines (SVMs) are a set of supervised learning methods used for classification, regression and outliers detection.

The advantages of support vector machines are:

Effective in high dimensional spaces.

Still effective in cases where number of dimensions is greater than the number of samples.

Uses a subset of training points in the decision function (called support vectors), so it is also memory efficient.

Versatile: different Kernel functions can be specified for the decision function. Common kernels are provided, but it is also possible to specify custom kernels.

The disadvantages of support vector machines include:

If the number of features is much greater than the number of samples, avoid over-fitting in choosing Kernel functions and regularization term is crucial.

SVMs do not directly provide probability estimates, these are calculated using an expensive five-fold cross-validation (see Scores and probabilities, below).

The support vector machines in scikit-learn support both dense (numpy.ndarray and convertible to that by numpy.asarray) and sparse (any scipy.sparse) sample vectors as input. However, to use an SVM to make predictions for sparse data, it must have been fit on such data. For optimal performance, use C-ordered numpy.ndarray (dense) or scipy.sparse.csr_matrix (sparse) with dtype=float64.
"""

result = chain.invoke({'text': text})

print(result)

chain.get_graph().print_ascii()
```

This project implementation creates two parallel sub-chains — one for notes and one for a quiz — and then passes their combined dictionary output to a third chain that merges them into one document.

### Understanding the Code

**1. Create the models**

```
model1 = ChatOpenAI()

model2 = ChatAnthropic(model_name='claude-3-7-sonnet-20250219')
```

Here, the project uses two different models:

- **ChatOpenAI** — used for generating notes and later merging the results.
- **ChatAnthropic** — used for generating the quiz.

This demonstrates that different sub-chains can use different models.

**2. Create the first Prompt Template**

```
prompt1 = PromptTemplate(
    template='Generate short and simple notes from the following text \n {text}',
    input_variables=['text']
)
```

This prompt generates short and simple notes from the input text.

**3. Create the second Prompt Template**

```
prompt2 = PromptTemplate(
    template='Generate 5 short question answers from the following text \n {text}',
    input_variables=['text']
)
```

This prompt generates five short question-answer pairs from the same input text.

These two tasks are independent, so they can run in parallel.

**4. Create the merge Prompt Template**

```
prompt3 = PromptTemplate(
    template='Merge the provided notes and quiz into a single document \n notes -> {notes} and quiz -> {quiz}',
    input_variables=['notes', 'quiz']
)
```

This prompt is used **after** the parallel execution.

It expects two inputs:

```
notes
quiz
```

These values come from the outputs of the two parallel sub-chains.

**5. Create the Parallel Chain**

```
parallel_chain = RunnableParallel({
    'notes': prompt1 | model1 | parser,
    'quiz': prompt2 | model2 | parser
})
```

Here, two independent chains are executed in parallel:

```
                Input Text
                    ↓
             RunnableParallel
                /        \
               ↓          ↓
          Notes Chain   Quiz Chain
               ↓          ↓
          OpenAI        Anthropic
               ↓          ↓
            Parser      Parser
                \        /
                 ↓      ↓
                Dictionary
```

The result looks conceptually like:

```json
{
    "notes": "...",
    "quiz": "..."
}
```

**6. Create the Merge Chain**

```
merge_chain = prompt3 | model1 | parser
```

The merge chain takes the dictionary produced by `parallel_chain`.

It uses the `notes` and `quiz` values to create a combined document.

**7. Connect Both Stages**

```
chain = parallel_chain | merge_chain
```

This creates a larger workflow:

```
                    Input Text
                        ↓
                 RunnableParallel
                  /            \
                 ↓              ↓
              Notes            Quiz
                 ↓              ↓
              OpenAI         Anthropic
                 ↓              ↓
              Parser          Parser
                  \            /
                   ↓          ↓
                 Combined Dictionary
                        ↓
                  Merge Prompt
                        ↓
                      OpenAI
                        ↓
                      Parser
                        ↓
                  Final Output
```

Notice the important difference here:

The **parallel portion** runs independently, but the **merge step waits for both outputs** before it can execute.

**8. Invoke the Complete Chain**

```
result = chain.invoke({'text': text})
```

The input document is provided to the complete workflow.

The two parallel chains process the document first. Once both finish, their outputs are passed to the merge chain.

### Visualizing the Chain

We can visualize the Parallel Chain using:

```
parallel_chain.get_graph().print_ascii()
```

The resulting graph represents the branching structure:

```
                 Parallel<...>Input
                   /      |      \
                  /       |       \
          PromptTemplate PromptTemplate PromptTemplate
               ↓              ↓              ↓
              LLM            LLM            LLM
               ↓              ↓              ↓
          StrOutputParser StrOutputParser StrOutputParser
                  \          |          /
                   \         |         /
                    Parallel<...>Output
```

![ASCII graph showing a parallel input branching into multiple Prompt Template, LLM, and StrOutputParser pipelines before producing a combined parallel output.](https://miro.medium.com/v2/1*X51PpNGbBVI02PMUF4uOKg.png)

_ASCII graph showing a Parallel Chain branching into multiple independent sub-chains and combining their outputs._

### Comparing Both Implementations

The Google Gemini and OpenAI-based implementations demonstrate the same core idea: **independent chains can be executed in parallel**.

### Google Gemini

```
Input
  ↓
RunnableParallel
  ├── Facts → Gemini → Parser
  ├── Definition → Gemini → Parser
  └── Use Case → Gemini → Parser
              ↓
       Dictionary Output
```

The Google implementation uses three independent sub-chains, all using Gemini 2.5 Flash.

### OpenAI + Anthropic

```
Input
  ↓
RunnableParallel
  ├── Notes → OpenAI → Parser
  └── Quiz → Anthropic → Parser
              ↓
       Dictionary Output
              ↓
         Merge Chain
              ↓
            OpenAI
              ↓
            Output
```

The OpenAI-based project implementation goes one step further by taking the parallel results and passing them into a separate merge chain.

The important concept remains the same:

```
RunnableParallel({
    "chain_1": chain_1,
    "chain_2": chain_2,
    "chain_3": chain_3
})
```

Each key identifies a sub-chain, while each value contains the actual chain.

### Understanding the Complete Flow

Let’s put everything together.

A basic Parallel Chain looks like:

```
                         Input
                           ↓
                    RunnableParallel
                    /       |       \
                   ↓        ↓        ↓
               Sub-chain Sub-chain Sub-chain
                   ↓        ↓        ↓
                 Output   Output   Output
                    \       |       /
                     \      |      /
                      ↓     ↓     ↓
                        Dictionary
```

For our Google Gemini example:

```json
{"topic": "Artificial Intelligence"}
                ↓
        RunnableParallel
          /      |      \
         ↓       ↓       ↓
      Facts  Definition  Use Case
         ↓       ↓       ↓
       Gemini  Gemini   Gemini
         ↓       ↓       ↓
      Parser  Parser   Parser
          \      |      /
           \     |     /
             Dictionary
```

The final result is a dictionary:

```json
{
    "facts": "...",
    "definition": "...",
    "use_case": "..."
}
```

This is what makes a Parallel Chain different from a Sequential Chain.

In a **Sequential Chain**, the output of one stage becomes the input to the next:

```
A → B → C → D
```

In a **Parallel Chain**, independent stages can execute at the same time:

```
       ┌→ A ─┐
Input ─┼→ B ─┼→ Combined Output
       └→ C ─┘
```

So, the main idea behind a **Parallel Chain** is straightforward: independent sub-chains can execute simultaneously, and their results can then be combined into a single dictionary output.

> **A Parallel Chain executes multiple independent sub-chains simultaneously and combines their results into a single output**

## Conditional Chains

A **Conditional Chain** is a type of Chain in LangChain where the next step is selected based on a **condition**.

Unlike a Sequential Chain, where every step is executed in a fixed order, or a Parallel Chain, where multiple independent chains execute together, a Conditional Chain **chooses which sub-chain to execute based on the input**.

The basic idea is:

```
Input
  ↓
Condition Check
  ↓
 ┌───────────────┐
 │               │
Yes             No
 ↓               ↓
Chain 1        Chain 2
 ↓               ↓
Output 1       Output 2
  \             /
   \           /
    Final Output
```

LangChain provides the `RunnableBranch` class to create this type of conditional branching.

Each branch is associated with a condition. Depending on which condition evaluates to `True`, the corresponding chain is executed.

> **A Conditional Chain evaluates a condition and executes the appropriate sub-chain based on the result.**

### Example

Let’s consider a simple example.

Suppose we receive some text and want to handle it differently depending on its length.

- If the text contains more than 50 words, we generate a short summary.
- Otherwise, we extend the idea in the text.

So our workflow becomes:

```
Input Text
    ↓
Condition Check
    ↓
Is word count > 50?
    ↓
 ┌───────┴───────┐
Yes              No
 ↓                ↓
Summary          Extend
Chain            Chain
 ↓                ↓
LLM              LLM
 ↓                ↓
Parser           Parser
  \                /
   \              /
    Final Output
```

In this example, we have two Prompt Templates:

- **summary_prompt** — summarizes the text briefly.
- **extend_prompt** — extends the idea in the text.

The function `is_long_text()` checks whether the input contains more than 50 words. `RunnableBranch` then decides which chain should be executed.

We will implement this Conditional Chain using **Google Gemini** first and then look at another implementation from the project.

### Flow

![Diagram showing user input flowing into a condition check, which routes the input through either Prompt Template 1 or Prompt Template 2 before producing the final output.](https://miro.medium.com/v2/1*uAwNZSYF-jH6DJn6gUMS8A.png)

_Flow of a Conditional Chain where a condition determines which branch is executed._

The flow makes the main idea easy to understand:

```
User Input
    ↓
Condition Check
    ↓
 ┌───────┴───────┐
Yes              No
 ↓                ↓
Prompt 1        Prompt 2
 ↓                ↓
LLM              LLM
 ↓                ↓
Parser           Parser
  \                /
   └──────┬───────┘
           ↓
      Final Output
```

Only **one branch** is selected for a particular input.

### Example

Let’s look at the actual example represented in the project.

The input text is:

> **“Machine learning is a field of artificial intelligence that uses statistical techniques to give computer systems the ability to learn from data.”**

The condition checks whether the text contains more than **50 words**.

The example text contains fewer than 50 words, so the condition evaluates to `False`.

Therefore, the **Extend Chain** is selected.

```
Input Text
    ↓
Condition Check
    ↓
22 > 50?
    ↓
   No
    ↓
Extend Chain
    ↓
Gemini 2.5 Flash
    ↓
StrOutputParser
    ↓
Extended Text
```

If we replace the input with a longer text containing more than 50 words, the condition becomes `True` and the **Summary Chain** is selected instead.

### Example

![Diagram showing a machine learning text input with a word count of 22, a condition checking whether the count is greater than 50, the No branch selecting the Extend Prompt, and the resulting extended text.](https://miro.medium.com/v2/1*sPOLjEyHdHbYpohE2oB_Hg.png)

_Example of a Conditional Chain selecting a branch based on the input text length._

### Why Use a Conditional Chain?

Conditional Chains are useful when the same input needs to be handled **differently depending on some condition**.

For example:

- Short vs. long text — summarize long text and extend shorter text.
- Positive vs. negative feedback — send positive feedback to one response chain and negative feedback to another.
- Different types of requests — route different inputs to specialized chains.

The important idea is that we don’t execute every possible chain.

Instead:

```
Input
  ↓
Condition
  ↓
Choose one branch
  ↓
Execute selected chain
  ↓
Output
```

This makes the workflow more flexible than a fixed Sequential Chain.

### Google Gemini Example

Let’s implement the Conditional Chain using **Google Gemini**.

The project code is:

```python
from langchain_google_genai import GoogleGenerativeAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnableBranch
from dotenv import load_dotenv

load_dotenv()

llm = GoogleGenerativeAI(model="gemini-2.5-flash")

parser = StrOutputParser()

# Prompt 1 : Summary
summary_prompt = PromptTemplate(
    input_variables=["text"],
    template="Summarize the following text briefly:\n\n{text}"
)

# Prompt 2 : Extend
extend_prompt = PromptTemplate(
    input_variables=["text"],
    template="Extend the idea in the following long text:\n\n{text}"
)

# Chain 1 : Summary
summary_chain = summary_prompt | llm | parser

# Chain 2 : Extend
extend_chain = extend_prompt | llm | parser

def is_long_text(input: dict) -> bool:
    return len(input["text"].split()) > 50

conditional_chain = RunnableBranch(
    (lambda x: is_long_text(x), summary_chain),
    extend_chain
)

text_input = {
    "text": "Machine learning is a field of artificial intelligence that uses statistical techniques to give computer systems the ability to learn from data."
}

result = conditional_chain.invoke(text_input)

# print("\nOutput:\n")
# print(result)

conditional_chain.get_graph().print_ascii()
```

This implementation creates two chains — `summary_chain` and `extend_chain` — and uses `RunnableBranch` to choose between them based on the word count of the input text.

### Understanding the Code

**1. Create the LLM**

```
llm = GoogleGenerativeAI(model="gemini-2.5-flash")
```

We use **Gemini 2.5 Flash** as the language model.

**2. Create the Output Parser**

```
parser = StrOutputParser()
```

The parser converts the model response into a string.

**3. Create the Summary Prompt**

```
summary_prompt = PromptTemplate(
    input_variables=["text"],
    template="Summarize the following text briefly:\n\n{text}"
)
```

This prompt is responsible for generating a short summary.

**4. Create the Extend Prompt**

```
extend_prompt = PromptTemplate(
    input_variables=["text"],
    template="Extend the idea in the following long text:\n\n{text}"
)
```

This prompt is used when the other branch is selected.

**5. Create the Two Chains**

```
summary_chain = summary_prompt | llm | parser

extend_chain = extend_prompt | llm | parser
```

We now have two independent chains:

```
Summary Prompt → Gemini → Parser

Extend Prompt  → Gemini → Parser
```

The Conditional Chain will decide which one to execute.

**6. Define the Condition**

```python
def is_long_text(input: dict) -> bool:
    return len(input["text"].split()) > 50
```

This function counts the number of words in `input["text"]`.

It returns:

```
True  → if word count > 50
False → otherwise
```

This condition determines which branch will be selected.

**7. Create the Conditional Chain**

Now we use `RunnableBranch`:

```
conditional_chain = RunnableBranch(
    (lambda x: is_long_text(x), summary_chain),
    extend_chain
)
```

The first branch says:

```
If is_long_text(x) is True
        ↓
Execute summary_chain
```

The second chain is the default branch:

```
Otherwise
        ↓
Execute extend_chain
```

So the workflow becomes:

```
                    Input
                      ↓
              is_long_text()
                 /        \
              True        False
               ↓            ↓
        summary_chain   extend_chain
               ↓            ↓
             Gemini       Gemini
               ↓            ↓
             Parser       Parser
                \          /
                 \        /
                  Output
```

**8. Invoke the Chain**

```
result = conditional_chain.invoke(text_input)
```

The input text is passed to the Conditional Chain.

The condition is evaluated first, and then only the appropriate branch is executed.

### Output

For the input used in the project, the text is shorter than 50 words.

Therefore:

```
is_long_text() → False
```

So the `extend_chain` is executed.

Conceptually:

```
Input Text
    ↓
Word Count Check
    ↓
False
    ↓
extend_chain
    ↓
Gemini 2.5 Flash
    ↓
StrOutputParser
    ↓
Extended Text
```

If we instead provide a text containing more than 50 words:

```
is_long_text() → True
```

the workflow changes to:

```
Input Text
    ↓
Word Count Check
    ↓
True
    ↓
summary_chain
    ↓
Gemini 2.5 Flash
    ↓
StrOutputParser
    ↓
Short Summary
```

This demonstrates the main purpose of a Conditional Chain: **the same workflow can take different paths depending on the input.**

### OpenAI Example

Now let’s implement the **same Conditional Chain using OpenAI**.

The overall workflow remains the same. We only replace the Gemini model with `ChatOpenAI`.

The complete implementation is:

```python
from langchain_openai import ChatOpenAI
from langchain_core.prompts import PromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_core.runnables import RunnableBranch
from dotenv import load_dotenv

load_dotenv()
llm = ChatOpenAI(model="gpt-4o-mini")
parser = StrOutputParser()
# Prompt 1 : Summary
summary_prompt = PromptTemplate(
    input_variables=["text"],
    template="Summarize the following text briefly:\n\n{text}"
)
# Prompt 2 : Extend
extend_prompt = PromptTemplate(
    input_variables=["text"],
    template="Extend the idea in the following long text:\n\n{text}"
)
# Chain 1 : Summary
summary_chain = summary_prompt | llm | parser
# Chain 2 : Extend
extend_chain = extend_prompt | llm | parser
def is_long_text(input: dict) -> bool:
    return len(input["text"].split()) > 50
conditional_chain = RunnableBranch(
    (lambda x: is_long_text(x), summary_chain),
    extend_chain
)
text_input = {
    "text": "Machine learning is a field of artificial intelligence that uses statistical techniques to give computer systems the ability to learn from data."
}
result = conditional_chain.invoke(text_input)
print(result)
conditional_chain.get_graph().print_ascii()
```

The structure is the same as our Gemini implementation: two independent chains are created, and `RunnableBranch` selects the appropriate chain based on the result of `is_long_text()`.

### Understanding the Code

The main difference from the Gemini implementation is the LLM.

**1. Create the OpenAI Model**

```
llm = ChatOpenAI(model="gpt-4o-mini")
```

Here, we use OpenAI’s `gpt-4o-mini` model instead of Gemini.

**2. Create the Prompt Templates**

The two Prompt Templates remain unchanged:

```
summary_prompt = PromptTemplate(
    input_variables=["text"],
    template="Summarize the following text briefly:\n\n{text}"
)

extend_prompt = PromptTemplate(
    input_variables=["text"],
    template="Extend the idea in the following long text:\n\n{text}"
)
```

One prompt generates a summary, while the other extends the input text.

**3. Create the Two Chains**

```
summary_chain = summary_prompt | llm | parser

extend_chain = extend_prompt | llm | parser
```

Both chains now use OpenAI:

```
Summary Prompt → OpenAI → StrOutputParser

Extend Prompt → OpenAI → StrOutputParser
```

**4. Define the Condition**

```python
def is_long_text(input: dict) -> bool:
    return len(input["text"].split()) > 50
```

The condition remains exactly the same.

It checks whether the input contains more than 50 words.

**5. Create the Conditional Chain**

```
conditional_chain = RunnableBranch(
    (lambda x: is_long_text(x), summary_chain),
    extend_chain
)
```

If the condition is `True`, `summary_chain` is executed.

Otherwise, `extend_chain` is executed.

**6. Invoke the Chain**

```python
result = conditional_chain.invoke(text_input)
print(result)
```

The input is passed to the Conditional Chain, which evaluates the condition and executes the appropriate branch.

### Output

For the example input, the text contains fewer than 50 words.

Therefore:

```
is_long_text() → False
```

So the **Extend Chain** is executed.

The output will be an extended explanation of the input text.

For example:

```
Machine learning enables computer systems to learn patterns
from data and improve their performance without being explicitly
programmed for every task. It is widely used in applications
such as recommendation systems, image recognition, and predictive
analytics.
```

The exact wording will vary because the response is generated by the OpenAI model.

### Visualizing the Chain

Just like the other Chain types, we can visualize the Conditional Chain using:

```
conditional_chain.get_graph().print_ascii()
```

The project also includes a graph visualization showing the branching structure.

![ASCII-style graph showing PromptInput flowing into a Branch node and then producing BranchOutput.](https://miro.medium.com/v2/1*VEW2-xtJQqv-44mgprLauw.png)

_Graph representation of a Conditional Chain showing the input, branch, and final branch output._

The important part of this graph is the **Branch** node.

It represents the decision point where LangChain determines which chain should handle the input.

### Comparing the Branches

The two branches in our example have different responsibilities:

**Summary Chain**

```
summary_prompt
      ↓
Gemini
      ↓
StrOutputParser
      ↓
Short Summary
```

Extend Chain

```
extend_prompt
      ↓
Gemini
      ↓
StrOutputParser
      ↓
Extended Text
```

The condition determines which of these two workflows gets executed.

```
                 Input
                   ↓
            is_long_text()
              /         \
           True         False
            ↓             ↓
       Summary Chain   Extend Chain
```

This is different from a Parallel Chain because we **do not execute both branches**.

Only the branch whose condition is satisfied is executed.

### Another Conditional Chain Example

The project also contains another Conditional Chain implementation based on **sentiment classification**.

In that workflow, the input feedback is first classified as either:

```
positive
negative
```

Then `RunnableBranch` routes the result to the appropriate response chain.

Conceptually:

```
Feedback
   ↓
Sentiment Classifier
   ↓
 ┌───────────────┐
 │               │
Positive       Negative
 │               │
 ↓               ↓
Positive       Negative
Response       Response
 │               │
 └───────┬───────┘
         ↓
      Output
```

The project implementation uses a Pydantic model for the sentiment classification and then uses `RunnableBranch` to select the response chain.

This shows that Conditional Chains are not limited to simple conditions such as word counts. The condition can also be based on **information produced by an earlier chain**.

### Understanding the Complete Flow

Let’s put everything together.

A Conditional Chain follows this general pattern:

```
                       Input
                         ↓
                  Condition Check
                         ↓
                 ┌───────┴───────┐
                 ↓               ↓
              Condition       Condition
               True            False
                 ↓               ↓
             Chain 1          Chain 2
                 ↓               ↓
                LLM             LLM
                 ↓               ↓
              Parser          Parser
                 \               /
                  \             /
                   └─────┬───────┘
                         ↓
                       Output
```

For our text-length example:

```
Machine Learning Text
          ↓
   is_long_text()
          ↓
     Word Count > 50?
        /       \
      Yes       No
       ↓         ↓
   Summary     Extend
    Chain       Chain
       ↓         ↓
    Gemini     Gemini
       ↓         ↓
    Parser     Parser
        \       /
         \     /
          Output
```

If the input is short:

```
Word Count ≤ 50
       ↓
Extend Chain
```

If the input is long:

```
Word Count > 50
       ↓
Summary Chain
```

So, the key difference between the Chain types we have seen so far is:

```
Simple Chain
A → B → C

Sequential Chain
A → B → C → D → E

Parallel Chain
      ┌→ B ─┐
A ────┼→ C ─┼→ Output
      └→ D ─┘

Conditional Chain
       ↓
      A
       ↓
   Condition
    /     \
   B       C
```

> **A Conditional Chain allows an LLM workflow to make decisions and execute different chains based on the input or an evaluated condition.**

## Key Takeaways

- Chains — connect multiple components to create automated LLM workflows and pipelines.
- Simple Chains — execute components in a straightforward, linear sequence.
- Sequential Chains — connect multiple steps where the output of one step becomes the input to the next.
- Parallel Chains — execute multiple independent sub-chains simultaneously and combine their results.
- Conditional Chains — use conditions to decide which chain or branch should be executed.
- RunnableBranch — enables conditional branching by associating different chains with specific conditions.
- Model Flexibility — the same chain structure can be used with different LLM providers such as Google Gemini and OpenAI.
- Chain Visualization — chain.get_graph().print_ascii() can be used to visualize the structure of a chain.

> **Chains allow us to connect different LangChain components into automated workflows, making it easier to build simple, sequential, parallel, and conditional LLM applications.**

## Conclusion

Chains are one of the core building blocks of LangChain for creating **structured and automated LLM workflows**.

In this part, we explored four important types of Chains:

- Simple Chains — connect components in a straightforward, linear sequence.
- Sequential Chains — execute multiple steps one after another, where the output of one step becomes the input to the next.
- Parallel Chains — execute independent sub-chains simultaneously and combine their outputs.
- Conditional Chains — use conditions to dynamically decide which chain should be executed.

We also implemented these workflows using **Google Gemini and OpenAI**, showing how LangChain allows us to change the underlying model while keeping the overall chain structure similar.

As LLM applications become more complex, these patterns help us move from individual model calls to **well-organized, reusable, and automated AI pipelines**.

> **In the next part, we will go one step further and explore Runnables, which provide the foundation for composing and executing these kinds of workflows in LangChain.**

### What’s Next?

So far, we have seen how **Chains** help us connect multiple LangChain components into simple, sequential, parallel, and conditional workflows.

But this raises an important question:

**What actually makes these components composable?**

This is where **Runnables** come in.

In the next part, we will explore **Runnables in LangChain** and understand how they provide a standardized and modular way to connect components such as **Prompt Templates, LLMs, Output Parsers, Retrievers, and custom logic**.

We will start by understanding the **need for Runnables**, look at a simple LLM application, see the limitations of manually connecting components and traditional Chains, and then learn how Runnables provide a more flexible way to compose these workflows. The project also covers how Runnables support different workflow patterns such as **sequential, parallel, and conditional execution**.

We will then build our first Runnable-based workflow and understand how these components can be connected together as reusable building blocks.

**In the next part, we’ll start with the fundamentals of Runnables and understand why they are needed in LangChain.**

> **Series:** Generative AI using LangChain — Part 7 of 18

## Connect with me

**_Connect with me on_**[**_LinkedIn_**](https://www.linkedin.com/in/shubhamnagar234/)**_,_**[**_GitHub_**](https://github.com/shubhamnagar234)**_,_**[**_X (Twitter)_**](https://x.com/nagarshubham234)**_, or explore my_**[**_Portfolio_**](https://shubhamnagar234.vercel.app/)**_._**
