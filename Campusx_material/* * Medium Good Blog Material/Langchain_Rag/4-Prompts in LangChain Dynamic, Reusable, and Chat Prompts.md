---
title: "Prompts in LangChain: Dynamic, Reusable, and Chat Prompts — Part 4"
author: Shubham Nagar
author_url: "https://medium.com/@shubhamnagar234"
published: 2026-09-19
source: Medium
source_url: "https://medium.com/@shubhamnagar234/prompts-in-langchain-dynamic-reusable-and-chat-prompts-part-4-23261e197619"
reading_time: 29 min read
---

# Prompts in LangChain: Dynamic, Reusable, and Chat Prompts — Part 4

> A beginner-friendly guide to prompts, PromptTemplates, role-based prompting, few-shot prompting, and conversation-aware prompts in LangChain.

A model can be powerful, but **how we communicate with it matters**.

When building an AI application, we need to provide instructions and context that guide the model toward the response we want. These instructions are called **prompts**.

LangChain provides several abstractions for creating and managing prompts, from simple reusable templates to structured chat prompts and dynamically injected conversation history.

Let’s understand how prompts work and how LangChain helps us build them.

> You ask an AI assistant:
>
> _“Explain LangChain in simple terms.”_
>
> You get an answer.
>
> Now imagine changing the request:
>
> _“Explain LangChain as a Data Scientist.”_

Or:

> _“Explain LangChain with a technical explanation.”_
>
> Instead of manually rewriting the entire prompt every time, we can create a **reusable prompt template** and provide different values when needed.
>
> We can also give the AI a specific role, provide examples of the expected output, or include previous messages from a conversation.
>
> **This is where prompts become more than just a simple question.**

## Overview

- _What are Prompts?_
- _Dynamic & Reusable Prompts_
- _Role-Based Prompting_
- _Few-Shot Prompting_
- _PromptTemplate_
- _Why use PromptTemplate over f-strings?_
- _Prompt Template with JSON_
- _ChatPromptTemplates_
- _Messages in LangChain_
- _Building a Simple Chatbot_
- _Message Placeholders_
- _Building a Prompt-Based UI with Streamlit_
- _Temperature_
- _Key Takeaways_
- _Conclusion_
- _What’s Next?_

## What are Prompts?

In LangChain, a **prompt** is the set of instructions or context provided to a Large Language Model (LLM) to guide its response.

A prompt tells the model **what to do, how to respond, or what information to consider** when generating an answer.

For example, a simple prompt could be:

```
Explain LangChain in simple terms.
```

The model receives this instruction and generates a response based on it.

As AI applications become more complex, prompts can also become more flexible. Instead of writing the same prompt repeatedly, we can use **dynamic and reusable prompts**, assign **specific roles** to the AI, or provide **examples** of the expected behavior.

In this part, we’ll explore three common prompting techniques in LangChain:

- Dynamic & Reusable Prompts — Use variables so the same prompt can work with different inputs.
- Role-Based Prompting — Assign a specific role or behavior to the AI.
- Few-Shot Prompting — Provide examples to guide the model toward the desired output.

![Diagram showing a user providing a prompt to a language model, which processes the instructions and generates a response.](https://miro.medium.com/v2/1*C-yGj2dILdQzb6miw1i91Q.png)

_A prompt provides instructions or context to an LLM and guides the model toward generating a response._

> **A prompt is the bridge between our instructions and the model’s response.**

## Dynamic & Reusable Prompts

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

## Role-Based Prompting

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
)Here, the system message establishes the AI's role as an expert Python tutor, while the user message provides the task.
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

## Few-Shot Prompting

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
Ticket: I need a refund for a payment I didn't authorize.
Category: Billing Issue
Ticket: I am unable to connect to the internet using your service.
Category: Technical Problem
```

![Code example showing a FewShotPromptTemplate with customer support ticket examples mapped to Billing Issue, Technical Problem, and General Inquiry categories, followed by a new ticket classification.](https://miro.medium.com/v2/1*UgLuQcBZzww1V6sM8w8JJw.png)

_Few-shot prompting provides examples of customer support tickets and their categories before classifying a new ticket._

> **Few-shot prompting teaches the model the expected pattern by providing examples before the actual task.**

## Prompt Template

A **PromptTemplate** in LangChain is a structured way to create prompts dynamically by inserting variables into a predefined template.

Instead of hardcoding a complete prompt every time, we can define **placeholders** for values that may change and provide those values when using the template.

For example, suppose we want an AI model to greet a person in five different languages. Instead of writing the person’s name directly inside the prompt, we can create a placeholder called `{name}`.

### Creating a PromptTemplate

Let’s look at the complete example from the project:

```python
from langchain_core.prompts import PromptTemplate
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

load_dotenv()

model = ChatOpenAI()

# detailed way
template2 = PromptTemplate(
    template="Greet this person in 5 languages. The name of the person is {name}",
    input_variables=["name"],
)

# fill the values of the placeholders
prompt = template2.invoke({"name": "Alice"})

result = model.invoke(prompt)

print(result.content)
```

This implementation creates a `PromptTemplate`, fills the `{name}` placeholder with `"Alice"`, and then sends the resulting prompt to the OpenAI chat model.

### How the Code Works

Let’s break it down step by step.

### 1. Import `PromptTemplate`

```python
from langchain_core.prompts import PromptTemplate
```

`PromptTemplate` is imported from LangChain's core prompts module.

It allows us to define a prompt containing **variables that can be filled later**.

### 2. Import the Chat Model

```python
from langchain_openai import ChatOpenAI
```

We use `ChatOpenAI` as the model that will receive the generated prompt.

### 3. Load Environment Variables

```python
from dotenv import load_dotenv

load_dotenv()
```

`load_dotenv()` loads environment variables from the `.env` file, allowing the application to access the required configuration such as the OpenAI API key.

### 4. Create the Model

```
model = ChatOpenAI()
```

Here, we create the OpenAI chat model that will process our prompt.

### 5. Create the Prompt Template

```
template2 = PromptTemplate(
    template="Greet this person in 5 languages. The name of the person is {name}",
    input_variables=["name"],
)
```

This is the important part.

The prompt contains a variable:

```
{name}
```

and we declare that variable using:

```
input_variables=["name"]
```

At this point, `{name}` does not contain an actual value. It is simply a **placeholder** waiting for an input.

### 6. Fill the Placeholder

```
prompt = template2.invoke({"name": "Alice"})
```

Here, we provide the value:

```
name = Alice
```

LangChain replaces the `{name}` placeholder with `"Alice"`.

Conceptually, the prompt becomes:

```
Greet this person in 5 languages. The name of the person is Alice
```

The project code uses `.invoke()` to fill the placeholder with the provided value.

### 7. Send the Prompt to the Model

```
result = model.invoke(prompt)
```

The completed prompt is now passed to the chat model.

The model processes the instruction and generates the response.

### 8. Print the Model’s Response

```python
print(result.content)
```

Since `ChatOpenAI` returns a chat message, we access the generated text through:

```
result.content
```

The project uses the same approach to print the final model response.

### Output

The exact wording can vary because the response is generated by the model, but the output will contain greetings for **Alice in five different languages**.

For example:

```
English: Hello, Alice!
Spanish: ¡Hola, Alice!
French: Bonjour, Alice!
German: Hallo, Alice!
Italian: Ciao, Alice!
```

### What Did We Learn?

The overall flow is:

```
PromptTemplate
      ↓
{name} placeholder
      ↓
Provide {"name": "Alice"}
      ↓
Completed Prompt
      ↓
ChatOpenAI
      ↓
Generated Response
```

The important idea is that **the prompt structure and the actual input value are separated**.

We can reuse the same template with another person simply by changing the value:

```
prompt = template2.invoke({"name": "Bob"})
```

The template itself does not need to be rewritten.

> **PromptTemplate allows us to define a reusable prompt structure with placeholders and provide the actual values when the prompt is used.**

## Why use PromptTemplate over f-strings?

Python **f-strings** are a simple way to insert variables into strings. For example:

```python
name = "Alice"

prompt = f"Greet this person in 5 languages. The name of the person is {name}"

print(prompt)
```

This works perfectly well for simple cases.

However, when building **LangChain applications**, `PromptTemplate` provides additional features that make prompts easier to validate, reuse, and integrate into LangChain workflows.

There are three main reasons to prefer `PromptTemplate`:

- Default Validation
- Reusable
- LangChain Ecosystem

### 1. Default Validation

With `PromptTemplate`, we explicitly define the variables that the prompt expects:

```
template2 = PromptTemplate(
    template="Greet this person in 5 languages. The name of the person is {name}",
    input_variables=["name"],
)
```

Here, `input_variables=["name"]` tells LangChain that the template expects a value for the `{name}` placeholder.

This gives LangChain information about the structure of the prompt instead of treating it as just a regular Python string.

### 2. Reusable

One of the biggest advantages is **reusability**.

We can define the prompt structure once:

```
template2 = PromptTemplate(
    template="Greet this person in 5 languages. The name of the person is {name}",
    input_variables=["name"],
)
```

Then use the same template with different inputs:

```
prompt = template2.invoke({"name": "Alice"})
```

or:

```
prompt = template2.invoke({"name": "Bob"})
```

or:

```
prompt = template2.invoke({"name": "Charlie"})
```

The prompt itself doesn’t need to be rewritten. We only provide a different value for the `{name}` placeholder. This is the same reusable pattern demonstrated in the project code.

### 3. LangChain Ecosystem

`PromptTemplate` is also designed to work naturally with other LangChain components.

For example, the prompt created with `PromptTemplate` can be passed directly to a model:

```python
prompt = template2.invoke({"name": "Alice"})

result = model.invoke(prompt)

print(result.content)
```

So the flow becomes:

```
Input Values
     ↓
PromptTemplate
     ↓
Formatted Prompt
     ↓
Language Model
     ↓
Generated Response
```

This makes `PromptTemplate` useful when building larger LangChain workflows where prompts need to connect with models and other components.

### PromptTemplate vs f-strings

The difference can be summarized simply:

**f-string:**

```
name = "Alice"

prompt = f"Greet this person in 5 languages. The name of the person is {name}"
```

**PromptTemplate:**

```
template2 = PromptTemplate(
    template="Greet this person in 5 languages. The name of the person is {name}",
    input_variables=["name"],
)

prompt = template2.invoke({"name": "Alice"})
```

Both can produce a prompt with the same final text. The advantage of `PromptTemplate` is that the prompt becomes a **LangChain-aware, reusable component** rather than just a Python string.

> **f-strings are useful for simple string formatting, while PromptTemplate provides validation, reusability, and integration with the LangChain ecosystem.**

## Prompt Template with JSON

A `PromptTemplate` does not have to remain only inside our Python code. LangChain also allows us to **save a prompt template as a JSON file** and load it later when we need it.

This can be useful when we want to **separate prompt design from application code**. Instead of keeping a long prompt directly inside a Python file, we can store the template in a JSON file and load it into our application.

For this example, we’ll create a prompt that summarizes a research paper based on three inputs:

- **paper_input** — The research paper to summarize.
- **style_input** — The explanation style.
- **length_input** — The desired explanation length.

### 1. Creating the Prompt Template

Let’s start by creating a `PromptTemplate` with these three variables.

The project uses the following implementation:

```python
from langchain_core.prompts import PromptTemplate

# template
template = PromptTemplate(
    template="""
Please summarize the research paper titled "{paper_input}" with the following specifications:
Explanation Style: {style_input}  
Explanation Length: {length_input}  
1. Mathematical Details:  
   - Include relevant mathematical equations if present in the paper.  
   - Explain the mathematical concepts using simple, intuitive code snippets where applicable.  
2. Analogies:  
   - Use relatable analogies to simplify complex ideas.  
If certain information is not available in the paper, respond with: "Insufficient information available" instead of guessing.  
Ensure the summary is clear, accurate, and aligned with the provided style and length.
""",
    input_variables=["paper_input", "style_input", "length_input"],
    validate_template=True,
)

template.save("template.json")
```

This is the actual implementation from the project’s `prompt_generator.py` file. It defines the three input variables, validates the template, and saves it as `template.json`.

### 2. Understanding the Prompt Variables

The template contains three placeholders:

```
{paper_input}
{style_input}
{length_input}
```

These placeholders allow the same prompt structure to be reused with different inputs.

For example:

```
Please summarize the research paper titled "{paper_input}"
```

can later become:

```
Please summarize the research paper titled "Attention Is All You Need"
```

The same idea applies to the explanation style and length.

The variables are declared explicitly using:

```
input_variables=["paper_input", "style_input", "length_input"]
```

This tells LangChain which values the template expects. The project also uses `validate_template=True` to validate the template.

### 3. Saving the Prompt Template as JSON

The final line of the Python implementation is:

```
template.save("template.json")
```

When this code is executed, LangChain saves the prompt configuration into a file named:

```
template.json
```

So the relationship is:

```
prompt_generator.py
        ↓
  PromptTemplate
        ↓
  template.save()
        ↓
  template.json
```

The generated JSON stores information such as the input variables, prompt template, template format, and validation configuration.

### 4. What Does `template.json` Look Like?

The generated `template.json` contains the prompt configuration.

How generated `template.json` view of the file looks like this:

```json
{
  "name": null,
  "input_variables": ["length_input", "paper_input", "style_input"],
  "optional_variables": [],
  "output_parser": null,
  "partial_variables": {},
  "metadata": null,
  "tags": null,
  "template": "\nPlease summarize the research paper titled \"{paper_input}\" with the following specifications:\nExplanation Style: {style_input}  \nExplanation Length: {length_input}  \n1. Mathematical Details:  \n   - Include relevant mathematical equations if present in the paper.  \n   - Explain the mathematical concepts using simple, intuitive code snippets where applicable.  \n2. Analogies:  \n   - Use relatable analogies to simplify complex ideas.  \nIf certain information is not available in the paper, respond with: \"Insufficient information available\" instead of guessing.  \nEnsure the summary is clear, accurate, and aligned with the provided style and length.\n",
  "template_format": "f-string",
  "validate_template": true,
  "_type": "prompt"
}
```

The actual project-generated JSON contains the complete research-paper summarization prompt along with its configuration.

### 5. Loading the JSON Prompt

Now that `template.json` has been created, we can use it from another Python application.

The project loads the saved template using:

```python
from langchain_core.prompts import PromptTemplate, load_prompt

template = load_prompt("template.json")
```

Here, `load_prompt()` reads the saved JSON file and reconstructs the prompt template so that it can be used by the application. The project's Streamlit application follows this approach.

### 6. Using the Loaded Prompt with a Model

Once the prompt has been loaded, we can connect it to a model:

```
chain = template | model
```

The project then provides values for the three variables:

```
result = chain.invoke(
    {
        "paper_input": paper_input,
        "style_input": style_input,
        "length_input": length_input,
    }
)
```

The model receives the completed prompt and generates the research-paper summary.

### 7. Complete Execution Flow

The complete workflow is:

```
prompt_generator.py
        ↓
  PromptTemplate
        ↓
Define Prompt + Variables
        ↓
template.save("template.json")
        ↓
     template.json
        ↓
   load_prompt()
        ↓
  Loaded PromptTemplate
        ↓
     Chat Model
        ↓
  Generated Respons
```

This demonstrates how prompts can be treated as **reusable configuration** rather than being tightly coupled to application code.

> **LangChain allows us to save PromptTemplates as JSON and load them later, making prompts easier to reuse and manage separately from application code.**

## ChatPromptTemplates

When working with conversational AI applications, prompts are often more than a single piece of text.

A conversation can contain different types of messages, such as:

- System — Defines the role, behavior, or instructions for the AI.
- Human — Contains the user’s input.
- AI — Contains the model’s previous responses.

LangChain provides `ChatPromptTemplate` to help us create and manage these structured messages dynamically. A `ChatPromptTemplate` is particularly useful when building applications that need to work with conversations and multiple messages.

### Creating a ChatPromptTemplate

Let’s look at the implementation from the project:

```python
from langchain_core.prompts import ChatPromptTemplate

chat_template = ChatPromptTemplate(
    [
        ("system", "You are a helpful {domain} expert"),
        ("human", "Explain in simple terms, what is {topic}"),
    ]
)

prompt = chat_template.invoke({
    "domain": "cricket",
    "topic": "Dusra"
})

print(prompt)
```

This example creates a chat prompt containing two messages:

1. A system message that defines the AI’s role.
2. A human message that defines what the user wants to know.

The `{domain}` and `{topic}` values are filled when the template is invoked.

### How the Code Works

### 1. Import `ChatPromptTemplate`

```python
from langchain_core.prompts import ChatPromptTemplate
```

We import `ChatPromptTemplate` from LangChain's core prompts module.

It allows us to define a structured sequence of chat messages.

### 2. Define the Chat Template

```
chat_template = ChatPromptTemplate(
    [
        ("system", "You are a helpful {domain} expert"),
        ("human", "Explain in simple terms, what is {topic}"),
    ]
)
```

Here, we define two message templates.

The **system message** contains:

```
You are a helpful {domain} expert
```

The **human message** contains:

```
Explain in simple terms, what is {topic}
```

Both messages contain variables that can be filled dynamically.

### 3. Provide the Values

```
prompt = chat_template.invoke({
    "domain": "cricket",
    "topic": "Dusra"
})
```

Here, we provide values for both placeholders:

```
domain = cricket
topic = Dusra
```

LangChain replaces the variables with these values.

Conceptually, the resulting messages become:

```
System:
You are a helpful cricket expert

Human:
Explain in simple terms, what is Dusra
```

The project uses `.invoke()` to fill these variables and create the resulting prompt.

### 4. Print the Prompt

```python
print(prompt)
```

This prints the structured prompt created by `ChatPromptTemplate`.

The result represents the messages that can then be passed to a chat model.

### Output

The exact representation printed by LangChain can vary slightly depending on the installed version, but conceptually the output contains:

```
System:
You are a helpful cricket expert

Human:
Explain in simple terms, what is Dusra
```

The important point is that the template has transformed the variables into a **structured list of chat messages**.

### Using the Chat Prompt with a Model

Once the chat prompt has been created, we can pass it to a chat model.

For example:

```python
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

load_dotenv()

model = ChatOpenAI()

chat_template = ChatPromptTemplate(
    [
        ("system", "You are a helpful {domain} expert"),
        ("human", "Explain in simple terms, what is {topic}"),
    ]
)

prompt = chat_template.invoke({
    "domain": "cricket",
    "topic": "Dusra"
})

result = model.invoke(prompt)

print(result.content)
```

The flow is:

```
Input Values
     ↓
ChatPromptTemplate
     ↓
Structured Messages
     ↓
Chat Model
     ↓
AI Response
```

For example, the model could generate an explanation of **Dusra** from the perspective of a cricket expert.

### Why ChatPromptTemplate is Useful

With a normal prompt, we might work with a single block of text.

With `ChatPromptTemplate`, we can explicitly structure the conversation using different message roles.

For example:

```
System → Defines AI behavior
Human  → Provides the task
AI     → Can represent previous AI responses
```

This becomes especially useful when building **chatbots, assistants, customer-support systems, and other conversational applications**.

> **ChatPromptTemplate provides a structured way to create dynamic chat messages and manage the different roles within a conversation.**

## Messages in LangChain

When working with chat models, we don’t always send a single string as the input. Instead, we can represent a conversation as a **sequence of messages**.

LangChain provides different message types to represent the different roles in a conversation. In this example, we’ll work with:

- **SystemMessage** — Defines the behavior or instructions for the AI assistant.
- **HumanMessage** — Represents the message sent by the user.
- **AIMessage** — Represents the response generated by the AI model.

Let’s see how these message types work together.

### 1. Creating Messages

The project uses `SystemMessage`, `HumanMessage`, and `AIMessage` from `langchain_core.messages`.

We first create the model and define our messages:

```python
from langchain_core.messages import SystemMessage, HumanMessage, AIMessage
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

load_dotenv()

model = ChatOpenAI()

messages = [
    SystemMessage(content="You are a helpful assistant"),
    HumanMessage(content="Tell me about LangChain"),
]
```

Here, we create a list containing two messages:

```
SystemMessage(content="You are a helpful assistant")
HumanMessage(content="Tell me about LangChain")
```

The first message provides instructions to the model, while the second contains the user’s actual question.

### 2. Sending Messages to the Model

We can pass the complete list of messages directly to the chat model:

```
result = model.invoke(messages)
```

The chat model processes the messages together and generates an AI response.

Conceptually, the flow looks like this:

```
SystemMessage
      +
HumanMessage
      ↓
  Chat Model
      ↓
   AIMessage
```

### 3. Adding the AI Response

After receiving the response, we can add it back to our `messages` list as an `AIMessage`:

```
messages.append(AIMessage(content=result.content))
```

This means our message list now contains the complete interaction:

```
SystemMessage → Instructions
HumanMessage  → User question
AIMessage     → AI response
```

The project appends the generated response to the existing message list and then prints the complete list.

### 4. Complete Message Flow

The complete execution can be visualized as:

```
SystemMessage
"You are a helpful assistant"
        ↓
HumanMessage
"Tell me about LangChain"
        ↓
      ChatOpenAI
        ↓
    AI Response
        ↓
    AIMessage
        ↓
   messages list
```

This message-based approach becomes especially useful when building **multi-turn conversations**, because we can keep system instructions, user messages, and previous AI responses together.

> **Messages in LangChain provide a structured way to represent different parts of a conversation and pass them to chat models.**

## Building a Simple Chatbot

Now that we understand **messages,**`ChatPromptTemplate`**, and**`MessagesPlaceholder`, we can put these concepts together to build a simple conversational chatbot.

The key idea is simple: instead of sending only the latest user message to the model, we keep the **entire conversation in**`chat_history` and send that history to the model with every new request.

This allows the chatbot to maintain context across multiple turns.

### 1. Setting Up the Chat Model

We start by importing the required classes and creating a `ChatOpenAI` model:

```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import SystemMessage, HumanMessage, AIMessage
from dotenv import load_dotenv

load_dotenv()

model = ChatOpenAI()
```

The `SystemMessage`, `HumanMessage`, and `AIMessage` classes allow us to represent the different parts of the conversation. The project uses `ChatOpenAI` as the chat model.

### 2. Creating the Chat History

Next, we create a `chat_history` list and add an initial system message:

```
chat_history = [
    SystemMessage(content="You are a helpful AI assistant")
]
```

The `chat_history` list will store all the messages exchanged during the conversation.

Initially, it contains only the system instruction:

```
SystemMessage
    ↓
"You are a helpful AI assistant"
```

The project initializes the conversation in exactly this way.

### 3. Taking User Input

We can now continuously accept messages from the user using a `while` loop:

```
while True:
    user_input = input("You: ")
```

Every time the user enters a message, we add it to the conversation as a `HumanMessage`:

```
chat_history.append(HumanMessage(content=user_input))
```

The project follows this approach to add each new user message to the existing conversation history.

### 4. Invoking the Model with Chat History

After adding the user’s message, we send the complete `chat_history` to the model:

```
result = model.invoke(chat_history)
```

The model therefore receives not just the latest question, but all the messages stored in the conversation history.

The flow looks like this:

```
System Message
      ↓
Previous Conversation
      ↓
Current User Message
      ↓
   Chat History
      ↓
   ChatOpenAI
      ↓
   AI Response
```

### 5. Adding the AI Response

Once the model generates a response, we add it back to `chat_history` as an `AIMessage`:

```python
chat_history.append(AIMessage(content=result.content))
print("AI: ", result.content)
```

This is important because the next time the user sends a message, the previous AI response will also be available to the model.

For example, after one interaction, the history could look like:

```
System:
You are a helpful AI assistant

Human:
What is LangChain?

AI:
LangChain is a framework for building applications powered by language models.
```

If the user then asks:

```
How does it help developers?
```

the model receives the previous messages along with the new question.

### 6. Exiting the Chatbot

The chatbot continues accepting messages until the user enters:

```
exit
```

The project checks for this input inside the loop and breaks out of the conversation when it is received.

### Complete Code

Putting everything together, the project uses:

```python
from langchain_openai import ChatOpenAI
from langchain_core.messages import SystemMessage, HumanMessage, AIMessage
from dotenv import load_dotenv

load_dotenv()

model = ChatOpenAI()

chat_history = [
    SystemMessage(content="You are a helpful AI assistant")
]

while True:
    user_input = input("You: ")
    chat_history.append(HumanMessage(content=user_input))

    if user_input == "exit":
        break

    result = model.invoke(chat_history)
    chat_history.append(AIMessage(content=result.content))
    print("AI: ", result.content)

print(chat_history)
```

This is the complete chatbot implementation from the project.

### 7. Understanding the Conversation Flow

Suppose the user enters:

```
You: What is LangChain?
```

The conversation becomes:

```
System → You are a helpful AI assistant
Human  → What is LangChain?
```

The model generates a response, which is added back:

```
System → You are a helpful AI assistant
Human  → What is LangChain?
AI     → [Generated response]
```

If the user asks another question:

```
You: Why is it useful?
```

the model receives the entire history:

```
System → You are a helpful AI assistant
Human  → What is LangChain?
AI     → [Previous response]
Human  → Why is it useful?
```

This is what allows the chatbot to maintain conversational context.

### Complete Execution Flow

```
        User Input
             ↓
      HumanMessage
             ↓
       chat_history
             ↓
        ChatOpenAI
             ↓
        AI Response
             ↓
        AIMessage
             ↓
       chat_history
             ↓
        Next Input
             ↺
```

The important idea is that `chat_history`**keeps growing as the conversation continues**, allowing previous messages to be passed back to the model on each turn.

> **A conversational chatbot can maintain context by storing**`SystemMessage`**,**`HumanMessage`**, and**`AIMessage`**objects in a shared chat history and sending that history to the chat model.**

## Message Placeholders

A `MessagesPlaceholder` in LangChain is a special placeholder used inside a `ChatPromptTemplate` to dynamically insert a chat history or a list of messages at runtime.

This is especially useful when building conversational applications where the model needs access to **previous interactions** to understand the current request.

For example, imagine a customer-support chatbot. A user may have already discussed an issue with the AI, and then ask a follow-up question:

```
User: I requested a refund for my order.

AI: Your refund request has been initiated.

User: When will I receive it?
```

For the AI to understand _“it”_ in the second question, the previous conversation needs to be included in the prompt.

This is where `MessagesPlaceholder` becomes useful.

### Creating a Message Placeholder

Let’s use the implementation from the project:

```python
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

chat_template = ChatPromptTemplate(
    [
        ("system", "You are a helpful customer support agent"),
        MessagesPlaceholder(variable_name="chat_history"),
        ("human", "{query}"),
    ]
)

chat_history = []

# load chat history
with open("chat_history.txt") as f:
    chat_history.extend(f.readlines())

print(chat_history)

# create prompt
prompt = chat_template.invoke(
    {
        "chat_history": chat_history,
        "query": "Where is my refund"
    }
)

print(prompt)
```

The project implementation defines a `ChatPromptTemplate` with a system message, a `MessagesPlaceholder` named `chat_history`, and a human message containing the `{query}` variable. It then loads the chat history from `chat_history.txt` and passes it into the template.

### How the Code Works

### 1. Import the Required Classes

```python
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder

chat_template = ChatPromptTemplate(
    [
        ("system", "You are a helpful customer support agent"),
        MessagesPlaceholder(variable_name="chat_history"),
        ("human", "{query}"),
    ]
)

chat_history = []

# load chat history
with open("chat_history.txt") as f:
    chat_history.extend(f.readlines())

print(chat_history)

# create prompt
prompt = chat_template.invoke(
    {
        "chat_history": chat_history,
        "query": "Where is my refund"
    }
)

print(prompt)
```

Here we import:

- **ChatPromptTemplate** — Used to structure the different messages in the conversation.
- **MessagesPlaceholder** — Used as a placeholder for dynamically inserting messages.

### 2. Create the Chat Prompt Template

```
chat_template = ChatPromptTemplate(
    [
        ("system", "You are a helpful customer support agent"),
        MessagesPlaceholder(variable_name="chat_history"),
        ("human", "{query}"),
    ]
)
```

There are three parts:

**System message**

```
You are a helpful customer support agent
```

This defines how the AI should behave.

**MessagesPlaceholder**

```
MessagesPlaceholder(variable_name="chat_history")
```

This creates a placeholder where the previous conversation can be inserted.

**Human message**

```
{query}
```

This represents the user’s current question.

So the overall structure is:

```
System
   ↓
Chat History
   ↓
Current User Query
```

### 3. Create the Chat History

```
chat_history = []
```

An empty list is created to store the previous conversation.

The project then loads the history from a file:

```
with open("chat_history.txt") as f:
    chat_history.extend(f.readlines())
```

The provided `chat_history.txt` contains a previous customer-support exchange:

```
HumanMessage(content="I want to request a refund for my order #12345.")
AIMessage(content="Your refund request for order #12345 has been initiated. It will be processed in 3-5 business days.")
```

This gives the application some previous conversation context.

### 4. Fill the Message Placeholder

Now we invoke the template:

```
prompt = chat_template.invoke(
    {
        "chat_history": chat_history,
        "query": "Where is my refund"
    }
)
```

Two values are provided:

```
chat_history → Previous conversation
query        → Where is my refund
```

LangChain inserts the chat history into the `MessagesPlaceholder` and places the current question into `{query}`.

Conceptually, the resulting conversation becomes:

```
System:
You are a helpful customer support agent

Human:
I want to request a refund for my order #12345.

AI:
Your refund request for order #12345 has been initiated.
It will be processed in 3-5 business days.

Human:
Where is my refund?
```

Now the model has the previous interaction available as context.

### Output

The first `print()` displays the loaded chat history:

```
[
    "HumanMessage(content='I want to request a refund for my order #12345.')\n",
    "AIMessage(content='Your refund request for order #12345 has been initiated. It will be processed in 3-5 business days.')\n"
]
```

Then:

```python
print(prompt)
```

prints the structured prompt containing:

```
System:
You are a helpful customer support agent

Chat History:
Human: I want to request a refund for my order #12345.
AI: Your refund request for order #12345 has been initiated.
    It will be processed in 3-5 business days.

Human:
Where is my refund
```

The exact printed representation can vary depending on the LangChain version, but the important part is that the **previous messages are dynamically inserted into the prompt**.

### Using the Prompt with a Chat Model

Once the prompt has been created, it can be passed to a chat model:

```python
result = model.invoke(prompt)

print(result.content)
```

The model can now use both the **previous conversation** and the **current question** to generate a context-aware response.

The overall flow becomes:

```
Chat History
     ↓
MessagesPlaceholder
     ↓
ChatPromptTemplate
     ↓
Current User Query
     ↓
Structured Chat Prompt
     ↓
Chat Model
     ↓
Context-Aware Response
```

### Why is MessagesPlaceholder Useful?

Without a message placeholder, we would have to manually construct the prompt every time the conversation changes.

With `MessagesPlaceholder`, we can define the prompt structure once and dynamically insert the entire conversation whenever needed.

This is particularly useful for:

- Customer Support Chatbots
- AI Assistants
- Conversational Applications
- Applications requiring previous interaction context

> **MessagesPlaceholder allows us to dynamically insert chat history into a ChatPromptTemplate, making it possible to build conversation-aware AI applications.**

## Building a Prompt-Based UI with Streamlit

So far, we have created a reusable `PromptTemplate`, saved it as `template.json`, and learned how to load it back into our application.

But instead of asking users to provide these values directly through Python code, we can provide a simple user interface.

For this, the project uses **Streamlit** to build a small research-paper summarization tool.

The user can select:

- Research Paper
- Explanation Style
- Explanation Length

and then click a **Summarize** button to generate the response.

### 1. Setting Up the Application

We first import the required libraries:

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv
import streamlit as st
from langchain_core.prompts import PromptTemplate, load_prompt

load_dotenv()
model = ChatOpenAI()
```

Here, Streamlit is used to build the user interface, while LangChain loads and executes our saved prompt template.

### 2. Creating the Research Paper Selection

The application displays a dropdown where the user can select a research paper:

```
st.header("Reasearch Tool")

paper_input = st.selectbox(
    "Select Research Paper Name",
    [
        "Attention Is All You Need",
        "BERT: Pre-training of Deep Bidirectional Transformers",
        "GPT-3: Language Models are Few-Shot Learners",
        "Diffusion Models Beat GANs on Image Synthesis",
    ],
)
```

The selected value is stored in `paper_input`.

### 3. Selecting the Explanation Style

Next, the user can choose how they want the research paper to be explained:

```
style_input = st.selectbox(
    "Select Explanation Style",
    ["Beginner-Friendly", "Technical", "Code-Oriented", "Mathematical"],
)
```

The selected style is stored in `style_input`.

### 4. Selecting the Explanation Length

We also provide a dropdown for choosing the desired explanation length:

```
length_input = st.selectbox(
    "Select Explanation Length",
    [
        "Short (1-2 paragraphs)",
        "Medium (3-5 paragraphs)",
        "Long (detailed explanation)",
    ],
)
```

The selected value is stored in `length_input`.

### 5. Loading the Saved Prompt

Now we load the `template.json` file that we created earlier:

```
template = load_prompt("template.json")
```

This allows the Streamlit application to use the prompt configuration without defining the entire prompt again inside the Python file.

### 6. Connecting the Prompt to the Model

When the user clicks the **Summarize** button, the application creates a chain:

```
if st.button("Summarize"):
    chain = template | model
```

The loaded prompt is connected to the chat model using LangChain’s pipe operator (`|`).

The selected values are then passed to the prompt:

```
result = chain.invoke(
    {
        "paper_input": paper_input,
        "style_input": style_input,
        "length_input": length_input,
    }
)
```

These values fill the corresponding placeholders in our saved prompt template.

Finally, the generated response is displayed in the Streamlit application:

```
st.write(result.content)
```

### 7. Complete Code

Putting everything together, the project uses:

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv
import streamlit as st
from langchain_core.prompts import PromptTemplate, load_prompt

load_dotenv()
model = ChatOpenAI()

st.header("Reasearch Tool")

paper_input = st.selectbox(
    "Select Research Paper Name",
    [
        "Attention Is All You Need",
        "BERT: Pre-training of Deep Bidirectional Transformers",
        "GPT-3: Language Models are Few-Shot Learners",
        "Diffusion Models Beat GANs on Image Synthesis",
    ],
)

style_input = st.selectbox(
    "Select Explanation Style",
    ["Beginner-Friendly", "Technical", "Code-Oriented", "Mathematical"],
)

length_input = st.selectbox(
    "Select Explanation Length",
    [
        "Short (1-2 paragraphs)",
        "Medium (3-5 paragraphs)",
        "Long (detailed explanation)",
    ],
)

template = load_prompt("template.json")

if st.button("Summarize"):
    chain = template | model
    result = chain.invoke(
        {
            "paper_input": paper_input,
            "style_input": style_input,
            "length_input": length_input,
        }
    )
    st.write(result.content)
```

### 8. Complete Execution Flow

The complete application workflow is:

```sql
User
  ↓
Select Research Paper
  ↓
Select Explanation Style
  ↓
Select Explanation Length
  ↓
Click "Summarize"
  ↓
Load template.json
  ↓
PromptTemplate
  ↓
ChatOpenAI
  ↓
Generated Summary
  ↓
Display in Streamlit
```

This gives us a simple interface on top of the prompt workflow we built earlier.

### Why Build a Prompt-Based UI?

This approach separates three important parts of the application:

- Prompt — stored in template.json
- Application Logic — handled by Python and LangChain
- User Interface — handled by Streamlit

So instead of hardcoding every possible combination of prompt inputs, users can select their preferences through the interface.

> **A prompt-based UI allows users to interact with reusable LangChain prompts through a simple interface without modifying the underlying application code.**

## Temperature

The **temperature** parameter controls how much randomness the model uses when generating a response.

A lower temperature generally produces more predictable and focused responses, while a higher temperature can produce more varied and creative responses.

For example, we can use the same prompt:

> **Write a 5 line poem on cricket**

and change only the temperature value to see how the generated response changes.

### 1. Low Temperature — `0.0`

With a very low temperature, the model tends to produce a more predictable and straightforward response.

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

load_dotenv()

model = ChatOpenAI(
    model="gpt-4",
    temperature=0.0
)

result = model.invoke("Write a 5 line poem on cricket")
print(result.content)
```

**Example output:**

```
Cricket is played beneath the sun,
With bat and ball, the game is won.
The bowler runs and sends the ball,
The batter strikes it through the field,
And cheers arise from one and all.
```

The response is relatively direct and follows the instruction closely.

### 2. Low Temperature — `0.3`

Increasing the temperature slightly can introduce a little more variation while keeping the response relatively focused.

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

load_dotenv()

model = ChatOpenAI(
    model="gpt-4",
    temperature=0.3
)

result = model.invoke("Write a 5 line poem on cricket")
print(result.content)
```

**Example output:**

```
Under the lights, the bat meets ball,
The crowd erupts with every call.
A bowler dreams of one more strike,
A batter races down the crease,
While cricket fills the night with life.
```

The output remains fairly structured, but the wording can be more expressive.

### 3. Balanced Temperature — `0.7`

At a moderate temperature, the model can produce a balance between consistency and creativity.

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

load_dotenv()

model = ChatOpenAI(
    model="gpt-4",
    temperature=0.7
)

result = model.invoke("Write a 5 line poem on cricket")
print(result.content)
```

**Example output:**

```
The willow sings beneath the sky,
As leather and dreams go racing by.
A boundary lights the roaring crowd,
A wicket falls, the cheers grow loud,
And cricket writes its tale with pride.
```

Here, the response becomes more creative while still following the original instruction.

### 4. High Temperature — `1.0`

With a higher temperature, the model has more freedom to generate varied wording and creative ideas.

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

load_dotenv()

model = ChatOpenAI(
    model="gpt-4",
    temperature=1.0
)

result = model.invoke("Write a 5 line poem on cricket")
print(result.content)
```

**Example output:**

```
A crimson ball dances across the green,
While willow dreams chase moments unseen.
The stadium trembles beneath the roar,
A cover drive races toward the shore,
And every heartbeat becomes the score.
```

The response is more imaginative and uses more creative imagery.

### 5. Very High Temperature — `1.5`

At a very high temperature, the output can become even more unpredictable and experimental.

The project uses `temperature=1.5` with `ChatOpenAI` for its temperature example.

```python
from langchain_openai import ChatOpenAI
from dotenv import load_dotenv

load_dotenv()

model = ChatOpenAI(
    model="gpt-4",
    temperature=1.5
)

result = model.invoke("Write a 5 line poem on cricket")
print(result.content)
```

**Example output:**

```
Silver willow whispers where the emerald thunder rolls,
A spinning moon of leather awakens restless souls.
Sixes paint the evening with a comet's fiery flight,
Wickets fall like echoes underneath the stadium light,
And cricket dreams forever beneath the velvet night.
```

The output can be more expressive, unusual, and creative.

### Comparing Different Temperatures

Using the **same prompt** at different temperature values gives us an intuitive idea of how temperature affects generation:

- **0.0** — Very predictable and focused Suitable for factual and highly consistent tasks.
- **0.3** — Slightly varied but controlled Suitable for structured responses where some variation is acceptable.
- **0.7** — Balanced creativity and consistency Suitable for general-purpose tasks.
- **1.0** — More creative and varied Suitable for creative writing and brainstorming.
- **1.5** — Highly varied and experimental Suitable for creative experimentation.

The important thing to remember is that **temperature does not make the model more intelligent**. It changes the randomness of the generation process.

For creative tasks such as writing poems, stories, or brainstorming ideas, a higher temperature can be useful. For tasks where consistency and predictability are more important, a lower temperature is generally preferable.

> **Temperature controls the randomness of model responses: lower values favor predictable outputs, while higher values allow more variation and creativity.**

**Note:** The example outputs above are illustrative. Model responses can vary between runs, even when the temperature value remains the same.

## Key Takeaways

- Prompts — Provide instructions and context that guide a language model toward the desired response.
- Dynamic & Reusable Prompts — Use variables to create a single prompt structure that can be reused with different inputs.
- Role-Based Prompting — Assign a specific role or behavior to guide how the AI responds.
- Few-Shot Prompting — Provide examples before the actual task to help the model understand the expected pattern.
- PromptTemplate — Create structured prompts with placeholders that can be filled with values at runtime.
- PromptTemplate vs f-strings — PromptTemplate provides validation, reusability, and integration with the LangChain ecosystem.
- Prompt Templates with JSON — Save prompt configurations as JSON files and load them later, separating prompt design from application code.
- ChatPromptTemplates — Structure prompts using different message roles, such as system and human messages.
- Messages in LangChain — Use SystemMessage, HumanMessage, and AIMessage to represent different parts of a conversation.
- Building a Simple Chatbot — Maintain a conversation by storing messages in chat_history and passing the history to the chat model.
- Message Placeholders — Dynamically insert chat history or a list of messages into a ChatPromptTemplate.
- Streamlit Prompt UI — Build a simple interface where users can select inputs and interact with a reusable prompt.
- Temperature — Control the randomness and creativity of model responses by adjusting the temperature value.

> **LangChain provides powerful abstractions for creating dynamic, reusable, structured, and conversation-aware prompts, while also making it easier to build practical AI applications around them.**

## Conclusion

In this part, we explored **Prompts in LangChain** and learned how prompts can be designed, structured, reused, and integrated into practical AI applications.

We started with the fundamentals of **prompts** and explored different prompting techniques, including **Dynamic & Reusable Prompts**, **Role-Based Prompting**, and **Few-Shot Prompting**.

We then learned how LangChain’s prompt abstractions help us build more flexible workflows:

- PromptTemplate — Create reusable prompts with dynamic input variables.
- PromptTemplate with JSON — Save and load prompt configurations separately from application code.
- ChatPromptTemplate — Structure prompts using different message roles.
- Messages — Represent system instructions, user inputs, and AI responses in a conversation.
- MessagePlaceholder — Dynamically insert previous messages or chat history into a prompt.
- Simple Chatbot — Maintain conversational context by storing and passing message history.
- Streamlit UI — Provide a user-friendly interface for interacting with our prompt-based application.
- Temperature — Control the level of randomness and creativity in model-generated responses.

Together, these concepts allow us to move beyond hardcoded prompts and build **dynamic, reusable, and conversation-aware AI applications**.

> **Understanding prompts is essential for building effective LangChain applications because prompts define the instructions, context, and structure that guide how language models respond.**

### What’s Next?

Now that we understand how to create **dynamic, reusable, and conversation-aware prompts**, the next step is to learn how to control the **format of the model’s response**.

So far, our models have generally returned responses as free-form text. But in real-world applications, we often need AI responses in a **predictable and machine-readable format**.

In the next part, we’ll explore **Structured Output in LangChain** and learn how to make model responses follow a predefined structure.

We’ll cover:

- Structured Output — Understand what structured output is and why it is useful.
- Why Structured Output? — See how structured responses help with data extraction, APIs, and AI agents.
- **with_structured_output()** — Learn how LangChain provides a unified way to request structured responses from models.
- TypedDict — Define lightweight output structures using Python type hints.
- Pydantic — Add validation, default values, optional fields, and type conversion.
- JSON Schema — Define structured outputs using a standard, language-independent schema.
- When to Use What? — Understand when TypedDict, Pydantic, or JSON Schema is the right choice.
- JSON Mode & Function Calling — Understand the common approaches used to produce structured model outputs.

**In Part 5, we’ll move from controlling what we ask the model to controlling how the model returns the answer.**

> **Series:** Generative AI using LangChain — Part 4 of 18

## Connect with me

**_Connect with me on_**[**_LinkedIn_**](https://www.linkedin.com/in/shubhamnagar234/)**_,_**[**_GitHub_**](https://github.com/shubhamnagar234)**_,_**[**_X (Twitter)_**](https://x.com/nagarshubham234)**_, or explore my_**[**_Portfolio_**](https://shubhamnagar234.vercel.app/)**_._**
