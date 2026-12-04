---
title: "Tools in LangChain: How LLMs Interact with the Outside World — Part 16"
author: Shubham Nagar
author_url: "https://medium.com/@shubhamnagar234"
published: 2026-10-01
source: Medium
source_url: "https://medium.com/@shubhamnagar234/tools-in-langchain-how-llms-interact-with-the-outside-world-part-16-1a89f0f81c59"
reading_time: 23 min read
---

# Tools in LangChain: How LLMs Interact with the Outside World — Part 16

> A beginner-friendly guide to built-in tools, custom tools, structured tools, BaseTool, toolkits, and how tools fit into AI agents.

In the previous part, we built a complete **YouTube RAG chatbot** using LangChain.

We learned how to extract a transcript, split it into chunks, generate embeddings, store them in FAISS, retrieve relevant information, augment the prompt, and use an LLM to generate an answer.

But there is an important limitation.

An LLM is very good at **reasoning and generating language**, but it cannot directly perform every action that a real application may require.

For example, an LLM cannot reliably:

- Access live information such as weather or news
- Perform calculations
- Call external APIs
- Run code
- Interact directly with a database

So, how can we give an LLM the ability to interact with external systems?

> This is where **Tools** come in.

A tool can be thought of as a Python function or API packaged in a way that an LLM can understand and call when needed.

The basic idea is:

```
        LLM
         ↓
Reasoning & Decision Making
         ↓
       Tool
         ↓
   External Action
         ↓
      Result
         ↓
        LLM
```

Tools become especially important when building **AI agents**. An agent can use an LLM for reasoning and decision-making while using tools to perform actions in the outside world.

In this part, we’ll start with the fundamentals of tools and gradually build our own custom tools.

We will explore **built-in tools**, **custom tools**, different ways to create custom tools, and finally how tools fit into the broader **agent ecosystem**.

## Overview

- _What is a Tool?_
- _How Tools Fit into the Agent Ecosystem_
- _Types of Tools_
- _Built-in Tools_
- _Custom Tools_
- _Creating Custom Tools with_**_@tool_**
- _Structured Tools_
- _BaseTool_
- _Toolkits_
- _Key Takeaways_
- _Conclusion_
- _What’s Next?_

## What is a Tool?

A **tool** is a Python function or API that is packaged in a way that an LLM can understand and call when needed.

LLMs are powerful at understanding language and generating responses, but they have limitations when they need to interact with the outside world.

### What LLMs Are Good At

LLMs are particularly useful for:

- Reasoning — understanding information and making decisions based on the provided input.
- Language Generation — generating natural-language responses, explanations, summaries, and other text.

However, these capabilities alone do not give an LLM direct access to external systems.

### What LLMs Cannot Do Directly

For example, an LLM cannot directly and reliably:

- Access live data — such as current weather or news.
- Perform reliable mathematical calculations — especially when exact computation is required.
- Call external APIs — to interact with services outside the model.
- Run code — such as executing Python or shell commands.
- Interact with a database — such as querying or modifying application data.

This is where tools become useful.

A tool acts as a **bridge between the LLM and an external capability**.

```
              LLM
               │
               │ decides
               ↓
             Tool
               │
               ↓
      External Capability
               │
               ↓
            Result
               │
               ↓
              LLM
```

For example, if an LLM needs to search for current information, it can use a **search tool**. If it needs to perform a calculation, it can use a **calculation tool**.

The LLM does not perform the external operation itself. Instead, it determines that a tool is needed and the tool performs the corresponding action.

### Tool + LLM

This relationship is important when building AI agents.

```
       Tool + LLM
           ↓
     Tool Calling
           ↓
        Agent
```

The LLM provides the **reasoning and language generation**, while tools provide the ability to **perform actions and interact with external systems**.

This is the foundation for the agent ecosystem we’ll explore later in this part.

![Tools extend an LLM by providing access to external capabilities and actions.](https://miro.medium.com/v2/1*P51iBFlzCNXkqP0ZojTMXg.png)

_Tools extend an LLM by providing access to external capabilities and actions._

> **A tool gives an LLM a way to interact with capabilities that are outside the model itself.**

## How Tools Fit into the Agent Ecosystem

Tools become especially important when we move from a simple LLM application to an **AI agent**.

An **AI agent** is an LLM-powered system that can autonomously **think, make decisions, and take actions using external tools or APIs to achieve a goal**.

The LLM provides the **reasoning and decision-making**, while tools provide the ability to **perform actions**.

The relationship can be visualized as:

```
┌─────────────────────────────────────────────────┐
│                         Agent                   │
│                                                 │
│   ┌─────────────────────┐  ┌─────────────────┐  │
│   │     Reasoning &     │  │     Action      │  │
│   │   Decision Making   │  │                 │  │
│   │                     │  │      Tools      │  │
│   │         LLM         │  │                 │  │
│   └─────────────────────┘  └─────────────────┘  │
│                                                 │
└─────────────────────────────────────────────────┘
```

The LLM can decide **what needs to be done**, while a tool can perform the corresponding action.

For example, an agent might receive a request that requires external information. Instead of trying to answer from its existing knowledge, the agent can decide to use an appropriate tool, receive the tool’s result, and then continue processing that information.

```sql
User Request
     ↓
    Agent
     ↓
LLM: Reason & Decide
     ↓
Select a Tool
     ↓
Tool Executes Action
     ↓
Tool Result
     ↓
LLM Processes Result
     ↓
Final Response
```

This is why **tools and tool calling are important building blocks for agents**.

![Diagram showing an agent containing an LLM for reasoning and decision-making and tools for performing actions.](https://miro.medium.com/v2/1*cey8jXE-nu0Us4TDwTIAHQ.png)

_An agent combines an LLM for reasoning and decision-making with tools for taking actions._

> **An agent combines an LLM’s reasoning and decision-making capabilities with tools that allow it to take actions and interact with external systems.**

Now that we understand how tools fit into an agent, let’s look at the **two main types of tools in LangChain: Built-in Tools and Custom Tools**.

## Types of Tools

Now that we understand what a tool is and why tools are important for LLM-powered systems, let’s look at the two main types of tools available in LangChain.

LangChain broadly divides tools into two categories:

- Built-in Tools — Tools that are already provided by LangChain and can be imported and used with minimal setup.
- Custom Tools — Tools that we define ourselves for our own APIs, business logic, databases, or applications.

The distinction is simple:

```
                  Tools
                    │
          ┌─────────┴─────────┐
          ↓                   ↓
    Built-in Tools       Custom Tools
          │                   │
   Already provided      Created by us
```

![Diagram showing Tools divided into two categories: Built-in Tools and Custom Tools.](https://miro.medium.com/v2/1*-qLFJdlO-yx9Pf650QPgoA.png)

_LangChain tools can be broadly divided into built-in tools and custom tools._

We’ll explore each category separately in the following sections, starting with **Built-in Tools**.

## Built-in Tools

A **built-in tool** is a tool that LangChain already provides. These tools are pre-built and can be imported and used without writing the underlying function logic yourself.

Instead of implementing common functionality from scratch, we can use the tools provided by LangChain.

Some examples include:

- **DuckDuckGoSearchRun** — Web search via DuckDuckGo
- **WikipediaQueryRun** — Wikipedia summaries
- **PythonREPLTool** — Run Python code
- **ShellTool** — Run shell commands
- **RequestsGetTool** — Make HTTP GET requests
- **GmailSendMessageTool** — Send emails through Gmail
- **SlackSendMessageTool** — Post messages to Slack
- **SQLDatabaseQueryTool** — Run SQL queries

In this section, we’ll look at two simple examples from the project:

1. DuckDuckGo Search Tool
2. Shell Tool

### 1. DuckDuckGo Search Tool

The `DuckDuckGoSearchRun` tool allows us to perform a web search using DuckDuckGo.

Instead of writing our own search function, we can import the built-in tool and invoke it directly.

### Code Example

```python
from langchain_community.tools import DuckDuckGoSearchRun

# Create the search tool
search_tool = DuckDuckGoSearchRun()

# Search the web
results = search_tool.invoke("Top news in India today")

print(results)

# Inspect the tool
print(search_tool.name)
print(search_tool.description)
print(search_tool.args)
```

This follows the actual implementation in the project: the tool is created with `DuckDuckGoSearchRun()`, invoked with a search query, and its metadata is then inspected.

### Understanding the Code

1. Import the tool

```python
from langchain_community.tools import DuckDuckGoSearchRun
```

We import the built-in `DuckDuckGoSearchRun` tool from LangChain's community tools package.

**2. Create the tool**

```
search_tool = DuckDuckGoSearchRun()
```

This creates an instance of the search tool.

At this point, we have a LangChain tool that can perform DuckDuckGo searches.

**3. Invoke the tool**

```
results = search_tool.invoke("Top news in India today")
```

The query is passed to the tool using `.invoke()`.

The tool performs the search and returns the search results.

**4. Inspect the tool**

```python
print(search_tool.name)
print(search_tool.description)
print(search_tool.args)
```

LangChain tools expose metadata that describes the tool.

We can inspect:

- **name** — the name of the tool.
- **description** — what the tool does.
- **args** — the arguments accepted by the tool.

### Output

The first `print()` displays the search results returned by DuckDuckGo.

Because the query asks for current news, the exact search results will change over time. Therefore, we should not expect one fixed output.

The remaining statements print information about the tool itself:

```
Search Results...

<tool name>
<tool description>
<tool arguments>
```

### **How the Code Executes**

```
Create DuckDuckGo Tool
        ↓
search_tool = DuckDuckGoSearchRun()
        ↓
Provide Search Query
        ↓
search_tool.invoke(query)
        ↓
DuckDuckGo Search
        ↓
Search Results
        ↓
Return Results
```

The important point is that **we did not implement the web-search logic ourselves**. We simply imported the built-in tool and invoked it.

### 2. Shell Tool

Another example of a built-in LangChain tool is `ShellTool`.

The `ShellTool` allows us to execute shell commands through a LangChain tool interface.

In the project example, we use it to execute the `ls` command.

### Code Example

```python
from langchain_community.tools import ShellTool

# Create the shell tool
shell_tool = ShellTool()

# Execute a shell command
results = shell_tool.invoke("ls")

print(results)
```

This is the same basic implementation used in the project.

### Understanding the Code

1. Import **ShellTool**

```python
from langchain_community.tools import ShellTool
```

We import the built-in shell tool from LangChain.

**2. Create the tool**

```
shell_tool = ShellTool()
```

This creates the shell tool instance.

**3. Invoke the tool**

```
results = shell_tool.invoke("ls")
```

The command `"ls"` is passed to the tool.

The tool executes the command and returns its result.

**4. Print the result**

```python
print(results)
```

The result contains the output produced by the shell command.

### Output

If the command is executed in a directory containing files such as:

```
README.md
app.py
src
requirements.txt
```

the output will contain the directory listing.

The exact output depends on the environment where the tool is executed.

### How the Code Executes

```
Create Shell Tool
       ↓
shell_tool = ShellTool()
       ↓
Provide Shell Command
       ↓
shell_tool.invoke("ls")
       ↓
Shell Executes Command
       ↓
Command Output
       ↓
Return Result
```

Again, the important part is that we don’t need to implement the shell execution mechanism ourselves. LangChain provides the tool interface for us.

### Built-in Tools: Complete Flow

Both examples follow the same basic pattern:

```
          Built-in Tool
               ↓
      Create Tool Instance
               ↓
        tool.invoke(input)
               ↓
       Tool Performs Action
               ↓
          Tool Result
```

For example:

```
DuckDuckGoSearchRun
        ↓
   Search Query
        ↓
   Web Search
        ↓
   Search Results
```

And:

```
ShellTool
    ↓
"ls"
    ↓
Execute Shell Command
    ↓
Directory Listing
```

> **Built-in tools let us use capabilities that LangChain has already packaged as tools, so we can focus on using those capabilities instead of implementing their underlying logic ourselves.**

However, built-in tools cannot cover every application’s requirements.

What if we need a tool for **our own business logic**, **our own API**, or **our own application functionality**?

That’s where **Custom Tools** come in.

## Custom Tools

Built-in tools are useful when LangChain already provides the functionality we need. But real-world applications often require capabilities that are specific to our own system.

This is where **Custom Tools** come in.

A **custom tool** is a tool that we define ourselves.

Instead of relying only on tools provided by LangChain, we can create tools around the functionality of our own application.

### When Do We Need Custom Tools?

Custom tools are useful when:

- Calling our own APIs — We can expose an application’s API as a tool.
- Encapsulating business logic — We can package application-specific logic into a tool.
- Interacting with our database, product, or application — We can give an LLM access to specific functionality of our system.

For example, imagine we have an e-commerce application. We could create custom tools such as:

```
get_product_details()
        ↓
check_inventory()
        ↓
create_order()
        ↓
track_order()
```

An LLM-powered application could then use these tools when it needs to interact with the e-commerce system.

The basic idea is:

```
              LLM
               ↓
        Decides to use a tool
               ↓
          Custom Tool
               ↓
      Our API / Database /
       Business Logic / App
               ↓
            Result
               ↓
              LLM
```

Unlike a built-in tool, where the functionality is already provided, **we control the implementation of a custom tool**.

### Creating Custom Tools in LangChain

LangChain provides several ways to create custom tools. In this part, we’ll explore three approaches:

```
             Custom Tools
                  │
       ┌──────────┼──────────┐
       ↓          ↓          ↓
   @tool      StructuredTool  BaseTool
 decorator     + Pydantic      class
```

![Diagram showing three approaches to creating custom tools in LangChain: using the @tool decorator, StructuredTool with Pydantic, and the BaseTool class.](https://miro.medium.com/v2/1*Q-rg-bR0bL63q1qKhZ5nlg.png)

_Three approaches for creating custom tools in LangChain: the `@tool` decorator, `StructuredTool` with Pydantic, and the `BaseTool` class._

We’ll use a simple **mathematical multiplication function** throughout these examples so that we can focus on understanding how each tool-creation approach works.

> **Custom tools allow us to expose our own application capabilities to an LLM in a form that LangChain can understand and use.**

Next, we’ll create our first custom tool using the `@tool`**decorator**.

## Creating Custom Tools with `@tool`

One of the simplest ways to create a custom tool in LangChain is by using the `@tool`**decorator**.

Instead of creating a tool class manually, we can take a regular Python function and decorate it with `@tool`. LangChain then converts that function into a tool that exposes information such as its **name, description, and input schema**.

Let’s build this step by step using a simple multiplication function.

### Step 1: Create a Regular Python Function

We start with a normal Python function:

```python
def multiply(a, b):
    """Multiply two numbers"""
    return a * b
```

At this point, `multiply()` is simply a Python function. It is not yet a LangChain tool.

### Step 2: Add Type Hints

Next, we add type hints to describe the expected inputs and output:

```python
def multiply(a: int, b: int) -> int:
    """Multiply two numbers"""
    return a * b
```

Now it is clear that:

- **a** should be an integer.
- **b** should be an integer.
- The function returns an integer.

### Step 3: Add the `@tool` Decorator

Now we convert the function into a LangChain tool:

```python
from langchain_core.tools import tool

@tool
def multiply(a: int, b: int) -> int:
    """Multiply two numbers"""
    return a * b
```

The `@tool` decorator transforms the Python function into a LangChain tool. The project's implementation follows these same three steps: create the function, add type hints, and then apply the decorator.

### Complete Code Example

Here is the complete example from the project:

```python
from langchain_core.tools import tool

@tool
def multiply(a: int, b: int) -> int:
    """Multiply two numbers"""
    return a * b

# Invoke the tool
result = multiply.invoke({"a": 3, "b": 5})

print(result)

# Inspect the tool
print(multiply.name)
print(multiply.description)
print(multiply.args)
print(multiply.args_schema.model_json_schema())
```

The project invokes the tool with a dictionary containing the arguments and then inspects its metadata and generated argument schema.

### Understanding the Code

### 1. Import `tool`

```python
from langchain_core.tools import tool
```

We import the `tool` decorator from LangChain.

### 2. Define the function

```python
@tool
def multiply(a: int, b: int) -> int:
    """Multiply two numbers"""
    return a * b
```

The `@tool` decorator tells LangChain to treat this function as a tool.

The function’s **name**, **type hints**, and **docstring** provide information that can be used to describe the tool.

### 3. Invoke the tool

```
result = multiply.invoke({"a": 3, "b": 5})
```

Once the function has been converted into a tool, we can use LangChain’s `.invoke()` interface.

The inputs are passed as a dictionary:

```json
{
    "a": 3,
    "b": 5
}
```

The tool then executes the underlying `multiply()` function.

### 4. Inspect the tool

We can also inspect the information LangChain created for the tool:

```python
print(multiply.name)
print(multiply.description)
print(multiply.args)
print(multiply.args_schema.model_json_schema())
```

These allow us to inspect:

- **name** — the tool's name.
- **description** — the description taken from the function's docstring.
- **args** — information about the tool's arguments.
- **args_schema.model_json_schema()** — the generated schema describing the tool's input structure.

### Output

The execution produces:

```
15
multiply
Multiply two numbers
<argument information>
<generated input schema>
```

The first output is deterministic for this example because `3 × 5 = 15`.

The exact formatting of the argument information and generated schema can depend on the LangChain/Pydantic versions used in the environment, so it is better to understand them conceptually rather than rely on one fixed printed representation.

### How the Code Executes

The complete execution can be visualized as:

```
Python Function
     ↓
Add Type Hints
     ↓
Apply @tool
     ↓
LangChain Tool
     ↓
multiply.invoke({"a": 3, "b": 5})
     ↓
Underlying Function Executes
     ↓
3 × 5
     ↓
15
```

At the same time, LangChain can expose information about the tool:

```
       @tool
         ↓
    LangChain Tool
         │
    ┌────┼──────────────┐
    ↓    ↓              ↓
  Name  Description   Arguments
                         ↓
                    Input Schema
```

### Complete Flow

Putting everything together:

```python
                 Python Function
                       ↓
              def multiply(a, b)
                       ↓
                  Type Hints
                       ↓
                  @tool Decorator
                       ↓
               LangChain Tool
                 /          \
                /            \
               ↓              ↓
         Tool Metadata      Tool Invocation
               ↓              ↓
      Name / Description   Input Arguments
                              ↓
                         Function Executes
                              ↓
                              15
```

The important idea is that `@tool`**provides a simple way to turn an ordinary Python function into a LangChain tool**.

> **The**`@tool`**decorator is the simplest approach for exposing a Python function as a LangChain tool with a name, description, and structured input information.**

Now that we’ve seen the simplest approach, let’s look at `StructuredTool`**with Pydantic**, which gives us more explicit control over the tool's input schema.

## Structured Tool

A **Structured Tool** in LangChain is a type of tool where the tool’s input follows a **structured schema**, typically defined using a **Pydantic model**.

Compared with the `@tool` approach we saw earlier, `StructuredTool` allows us to explicitly define the structure and description of the arguments that the tool accepts.

For example, our multiplication tool needs two inputs:

```
a → integer
b → integer
```

We can represent these inputs using a Pydantic model.

### Creating a Structured Tool

Let’s build the same multiplication example using `StructuredTool`.

### Step 1: Define the Input Schema

```python
from pydantic import BaseModel, Field

class MultiplyInput(BaseModel):
    a: int = Field(
        required=True,
        description="The first number to add"
    )
    b: int = Field(
        required=True,
        description="The second number to add"
    )
```

The `MultiplyInput` model defines the expected input structure for our tool.

It contains two fields:

- **a** — an integer input.
- **b** — another integer input.

The project uses the same Pydantic schema with `Field` descriptions.

> **Note: The project code uses the descriptions**`"The first number to add"`**and**`"The second number to add"`**even though the function performs multiplication. We'll keep the source code unchanged here.**

### Step 2: Create the Function

Next, we define the actual function that performs the operation:

```python
def multiply_func(a: int, b: int) -> int:
    return a * b
```

This function contains the actual business logic.

The Pydantic model defines **what inputs the tool accepts**, while this function defines **what the tool does with those inputs**.

### Step 3: Create the Structured Tool

Now we combine the function and input schema using `StructuredTool.from_function()`:

```python
from langchain_core.tools import StructuredTool

multiply_tool = StructuredTool.from_function(
    func=multiply_func,
    name="multiply",
    description="Multiply two numbers",
    args_schema=MultiplyInput,
)
```

Here:

- **func** — the function that performs the operation.
- **name** — the name of the tool.
- **description** — describes what the tool does.
- **args_schema** — defines the structure of the tool's inputs.

This is the same structure used in the project.

### Complete Code Example

Putting everything together:

```python
from langchain_core.tools import StructuredTool
from pydantic import BaseModel, Field

class MultiplyInput(BaseModel):
    a: int = Field(
        required=True,
        description="The first number to add"
    )
    b: int = Field(
        required=True,
        description="The second number to add"
    )

def multiply_func(a: int, b: int) -> int:
    return a * b

multiply_tool = StructuredTool.from_function(
    func=multiply_func,
    name="multiply",
    description="Multiply two numbers",
    args_schema=MultiplyInput,
)

result = multiply_tool.invoke({"a": 3, "b": 3})

print(result)
print(multiply_tool.name)
print(multiply_tool.description)
print(multiply_tool.args)
```

The project invokes the structured tool with `{"a": 3, "b": 3}` and then prints the result and tool metadata.

### Understanding the Code

The complete structure can be thought of as three separate pieces:

```
       Pydantic Model
             ↓
       Input Schema
       ┌───────────┐
       │ a: int    │
       │ b: int    │
       └───────────┘
             ↓
      StructuredTool
             ↑
       multiply_func()
             ↓
       a × b = result
```

The **Pydantic model** defines the input contract.

The **Python function** contains the actual operation.

The `StructuredTool` connects the function and the input schema into a LangChain tool.

### Output

For:

```
result = multiply_tool.invoke({"a": 3, "b": 3})
```

the function receives:

```
a = 3
b = 3
```

and performs:

```
3 × 3
```

So the first output is:

```
9
```

The remaining `print()` statements display the tool's metadata:

```
9
multiply
Multiply two numbers
<argument information>
```

The exact representation of the argument information can vary depending on the LangChain and Pydantic versions.

### How the Code Executes

```
Pydantic Model
      ↓
Defines Input Schema
      ↓
multiply_func()
      ↓
StructuredTool.from_function()
      ↓
LangChain Structured Tool
      ↓
invoke({"a": 3, "b": 3})
      ↓
Validate / Parse Structured Input
      ↓
multiply_func(3, 3)
      ↓
9
```

### Complete Flow

```
              Structured Tool
                    │
          ┌─────────┴─────────┐
          ↓                   ↓
    Input Schema          Function
     Pydantic            multiply_func
          │                   │
          └─────────┬─────────┘
                    ↓
          StructuredTool
                    ↓
          Tool Invocation
                    ↓
       {"a": 3, "b": 3}
                    ↓
             Function Executes
                    ↓
                    9
```

> **A Structured Tool separates the tool’s input schema from its implementation, making the expected arguments explicit and structured.**

We’ve now seen two approaches for creating custom tools: the `@tool`**decorator** and `StructuredTool`.

Next, we’ll look at the more customizable approach: creating a tool by extending `BaseTool`.

## Base Tool

So far, we’ve seen two ways to create custom tools:

- Using the **@tool** decorator
- Using **StructuredTool** with Pydantic

Both approaches provide convenient ways to create tools. But LangChain also provides a lower-level approach through `BaseTool`.

A **Base Tool** is the abstract base class for tools in LangChain. It defines the core structure and interface that a tool should follow, whether the implementation is simple or fully customized.

The relationship can be visualized as:

```
                 BaseTool
                    │
        ┌───────────┴───────────┐
        ↓                       ↓
   Tool Interface        Tool Implementation
                                ↓
                         Custom Logic
```

The project also notes that other tool types, such as `@tool` and `StructuredTool`, are built on top of the `BaseTool` abstraction.

### Creating a Tool with `BaseTool`

To understand this approach, we’ll again create a simple multiplication tool.

### Step 1: Define the Input Schema

First, we create a Pydantic model that describes the arguments accepted by our tool:

```python
from pydantic import BaseModel, Field

class MultiplyInput(BaseModel):
    a: int = Field(
        required=True,
        description="The first number to add"
    )
    b: int = Field(
        required=True,
        description="The second number to add"
    )
```

The schema defines two integer inputs:

```
a → int
b → int
```

> **_Note: The project uses the descriptions_**`"The first number to add"`**_and_**`"The second number to add"`**_even though the tool performs multiplication. We are keeping the project code unchanged here._**

### Step 2: Create the `BaseTool` Class

Next, we create our own tool class by inheriting from `BaseTool`:

```python
from langchain.tools import BaseTool
from typing import Type

class MultiplyTool(BaseTool):
    name: str = "multiply"
    description: str = "Multiply two numbers"

    args_schema: Type[BaseModel] = MultiplyInput

    def _run(self, a: int, b: int) -> int:
        return a * b
```

Here:

- **MultiplyTool(BaseTool)** — creates a custom tool based on BaseTool.
- **name** — defines the tool's name.
- **description** — describes what the tool does.
- **args_schema** — connects the tool to the Pydantic input schema.
- **_run()** — contains the actual logic executed by the tool.

This follows the implementation in the project.

### Complete Code Example

Putting everything together:

```python
from langchain.tools import BaseTool
from pydantic import BaseModel, Field
from typing import Type

class MultiplyInput(BaseModel):
    a: int = Field(
        required=True,
        description="The first number to add"
    )
    b: int = Field(
        required=True,
        description="The second number to add"
    )

class MultiplyTool(BaseTool):
    name: str = "multiply"
    description: str = "Multiply two numbers"

    args_schema: Type[BaseModel] = MultiplyInput

    def _run(self, a: int, b: int) -> int:
        return a * b

multiply_tool = MultiplyTool()

result = multiply_tool.invoke({"a": 3, "b": 3})

print(result)

print(multiply_tool.name)
print(multiply_tool.description)
print(multiply_tool.args)
```

The project creates an instance of `MultiplyTool`, invokes it with `{"a": 3, "b": 3}`, and then prints its metadata.

### Understanding the Code

The key difference from the previous approaches is that we are explicitly defining a **tool class**.

```
        BaseTool
           ↑
           │
     MultiplyTool
           │
     ┌─────┼───────────┐
     ↓     ↓           ↓
   name  description  args_schema
                       ↓
                MultiplyInput
                       ↓
                  a: int
                  b: int
```

The `MultiplyTool` class provides the tool's configuration and implementation.

The Pydantic model defines the expected inputs, while `_run()` defines what happens when the tool executes.

### Tool Invocation

We create an instance of our custom tool:

```
multiply_tool = MultiplyTool()
```

Then we invoke it:

```
result = multiply_tool.invoke({"a": 3, "b": 3})
```

The input is passed according to the `MultiplyInput` schema:

```json
{
    "a": 3,
    "b": 3
}
```

The tool then executes its `_run()` method:

```python
def _run(self, a: int, b: int) -> int:
    return a * b
```

So:

```
3 × 3
 ↓
 9
```

### Output

The first output is:

```
9
```

The remaining statements inspect the tool:

```python
print(multiply_tool.name)
print(multiply_tool.description)
print(multiply_tool.args)
```

Conceptually, the output is:

```
9
multiply
Multiply two numbers
<argument information>
```

The exact representation of `args` can depend on the LangChain version being used.

### How the Code Executes

```
Pydantic Input Schema
        ↓
     MultiplyTool
        ↓
     BaseTool
        ↓
Create Tool Instance
        ↓
multiply_tool.invoke(...)
        ↓
    Input Validation
        ↓
       _run()
        ↓
    3 × 3
        ↓
        9
```

### Complete Flow

Now we can compare the three custom-tool approaches we’ve covered:

```
                 Custom Tools
                      │
          ┌───────────┼───────────┐
          ↓           ↓           ↓
       @tool    StructuredTool  BaseTool
          │           │           │
          ↓           ↓           ↓
     Function      Function     Tool Class
                     +           +
                  Pydantic    Pydantic
                     │           │
                     └─────┬─────┘
                           ↓
                    LangChain Tool
                           ↓
                       Invocation
                           ↓
                         Result
```

The `BaseTool` approach gives us more direct control over the **tool class, schema, and execution logic**, while `@tool` provides a much simpler way to turn a function into a tool.

> **BaseTool provides the core abstraction for defining custom tools, giving developers direct control over the tool’s structure and execution logic.**

We’ve now covered the three approaches shown in our custom-tool roadmap: `@tool`, `StructuredTool`, and `BaseTool`.

The next concept is **Toolkits**, where multiple related tools can be grouped together into a reusable collection.

## Toolkits

So far, we’ve learned how to create individual tools using `@tool`, `StructuredTool`, and `BaseTool`.

But what happens when an application needs **multiple related tools**?

Instead of managing every tool separately, we can group related tools together into a **Toolkit**.

A **toolkit** is a collection or bundle of related tools that serve a common purpose. Grouping tools together makes them easier to organize and reuse.

For example, a Google Drive toolkit could contain tools for different Google Drive operations:

```
             GoogleDriveToolkit
                    │
        ┌───────────┼────────────┐
        ↓           ↓            ↓
CreateFileTool  SearchTool   ReadFileTool
     │             │              │
 Upload file   Search files    Read contents
```

It gives this type of example with tools such as `GoogleDriveCreateFileTool`, `GoogleDriveSearchTool`, and `GoogleDriveReadFileTool`.

However, we can also create our **own toolkit**.

For this example, we’ll create a simple `MathToolkit` containing two custom tools:

- add
- multiply

### Creating a Custom Toolkit

First, we create the individual tools using the `@tool` decorator:

```python
from langchain_core.tools import tool

# Custom tools
@tool
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b

@tool
def multiply(a: int, b: int) -> int:
    """Multiply two numbers"""
    return a * b
```

We now have two separate LangChain tools:

```
       Custom Tools
          │
     ┌────┴────┐
     ↓         ↓
    add     multiply
```

### Creating the Toolkit

Next, we create a `MathToolkit` class:

```python
class MathToolkit:
    def get_tools(self):
        return [add, multiply]
```

The `get_tools()` method returns the tools that belong to this toolkit.

So our toolkit contains:

```
MathToolkit
     │
     └── get_tools()
            │
       ┌────┴────┐
       ↓         ↓
      add     multiply
```

### Getting the Tools from the Toolkit

Now we create an instance of the toolkit and retrieve its tools:

```
toolkit = MathToolkit()
tools = toolkit.get_tools()
```

Finally, we can iterate over the tools and inspect their names and descriptions:

```python
for tool in tools:
    print(tool.name, "=>", tool.description)
```

### Complete Code Example

Putting everything together:

```python
from langchain_core.tools import tool

# Custom tools
@tool
def add(a: int, b: int) -> int:
    """Add two numbers"""
    return a + b

@tool
def multiply(a: int, b: int) -> int:
    """Multiply two numbers"""
    return a * b

class MathToolkit:
    def get_tools(self):
        return [add, multiply]

toolkit = MathToolkit()
tools = toolkit.get_tools()
for tool in tools:
    print(tool.name, "=>", tool.description)
```

This is the same toolkit structure provided in the project.

### Understanding the Code

The important part is that the toolkit itself does not implement the mathematical operations.

The operations are already defined by the individual tools:

```
add()       → Addition logic
multiply()  → Multiplication logic
```

The `MathToolkit` simply **groups these related tools together**:

```
              MathToolkit
                   │
              get_tools()
                   │
          ┌────────┴────────┐
          ↓                 ↓
        add()          multiply()
```

This makes it easier to pass or manage a collection of related tools as a single group.

### Output

When the code runs, the loop prints the name and description of each tool.

The output will be:

```
add => Add two numbers
multiply => Multiply two numbers
```

### How the Code Executes

```
Define add tool
       ↓
Define multiply tool
       ↓
Create MathToolkit
       ↓
toolkit.get_tools()
       ↓
Returns [add, multiply]
       ↓
Iterate through tools
       ↓
Print name + description
```

### Complete Toolkit Flow

```
                   Toolkit
                      │
              Collection of Tools
                      │
             ┌────────┴────────┐
             ↓                 ↓
          Add Tool        Multiply Tool
             │                 │
             ↓                 ↓
        Add numbers       Multiply numbers
```

The same concept can be applied to larger applications:

```
                 Application Toolkit
                         │
        ┌────────────────┼────────────────┐
        ↓                ↓                ↓
     Search           Database           API
      Tools             Tools           Tools
        │                │                │
     Search web      Query data      Call services
```

> **A toolkit groups related tools together so they can be organized and reused as a collection.**

With this, we’ve covered the major concepts in this part: **built-in tools, custom tools,**`@tool`**,**`StructuredTool`**,**`BaseTool`**, and toolkits**.

Next, we’ll bring these concepts together in the **Key Takeaways** section.

## Key Takeaways

In this part, we explored **Tools in LangChain** and learned how tools extend the capabilities of an LLM by allowing it to interact with external systems and perform actions.

Here are the key concepts we covered:

- What is a Tool? — A tool is a Python function or API packaged in a way that an LLM can understand and call when needed.
- Tools and Agents — Tools provide the action layer for an LLM-powered agent, allowing the agent to interact with external capabilities and APIs.
- Types of Tools — LangChain tools can broadly be divided into Built-in Tools and Custom Tools.
- Built-in Tools — LangChain provides pre-built tools for capabilities such as web search, shell commands, Python execution, API requests, and database operations.
- Custom Tools — Developers can create their own tools for custom APIs, business logic, databases, products, or applications.
- **@tool** Decorator — Provides a simple way to turn a Python function into a LangChain tool.
- **StructuredTool** — Allows a tool to use a structured input schema, typically defined using Pydantic.
- **BaseTool** — Provides the core abstraction for defining custom tools and gives developers more direct control over the tool's structure and execution.
- Toolkits — Related tools can be grouped together into a reusable collection called a toolkit.

The overall concept can be summarized as:

```
                     Tools
                       │
          ┌────────────┴────────────┐
          ↓                         ↓
    Built-in Tools            Custom Tools
          │                         │
     Pre-built              ┌───────┼────────┐
                            ↓       ↓        ↓
                         @tool  Structured  BaseTool
                                    Tool
                                     
                       ↓
                   Toolkits
                       ↓
               Group of Tools
                       ↓
                    Agents
                       ↓
              External Actions
```

> **Tools extend LLM capabilities by giving AI systems a structured way to interact with external data, APIs, applications, and other capabilities.**

We also saw that tools are an important building block for **AI agents**, where an LLM can reason about a task and use appropriate tools to take actions.

With these foundations in place, we can now summarize what we learned about tools and their role in building more capable LangChain applications.

## Conclusion

In this part, we explored **Tools in LangChain** and learned how they extend the capabilities of LLM-powered applications.

We started by understanding that an LLM is powerful at **reasoning and language generation**, but it cannot directly perform actions such as accessing live data, calling APIs, running code, or interacting with databases. Tools provide a way to connect the LLM with these external capabilities.

We then explored the two major categories of tools:

- Built-in Tools — pre-built tools provided by LangChain.
- Custom Tools — tools that we define for our own APIs, business logic, databases, products, or applications.

For custom tools, we explored three different approaches:

```
Custom Tools
     │
     ├── @tool
     │
     ├── StructuredTool
     │
     └── BaseTool
```

We also learned about **Toolkits**, which allow related tools to be grouped together into a reusable collection.

Finally, we saw how tools fit into the **agent ecosystem**:

```sql
User Goal
    ↓
   Agent
    ↓
    LLM
    ↓
Reason & Decide
    ↓
 Select Tool
    ↓
Execute Action
    ↓
 Tool Result
    ↓
    LLM
    ↓
Final Response
```

The key idea is that **tools provide the action capabilities that complement an LLM’s reasoning and language-generation abilities**.

> **Tools are an important building block for AI agents because they allow LLM-powered systems to move beyond generating text and interact with external capabilities.**

With tools understood, we are now ready to move toward the next concepts in LangChain and continue building our understanding of how individual components come together to create more capable AI applications.

### What’s Next?

In this part, we explored **Tools in LangChain** and learned how tools extend the capabilities of LLM-powered applications by allowing them to interact with external systems and perform actions.

We started by understanding what a tool is and how tools fit into the **agent ecosystem**. We then explored the two major categories of tools:

- Built-in Tools — pre-built tools provided by LangChain.
- Custom Tools — tools that we define for our own APIs, business logic, databases, products, or applications.

We also explored different ways to create custom tools using:

- **@tool** decorator
- **StructuredTool** with Pydantic
- **BaseTool** class

Finally, we learned about **Toolkits**, which allow related tools to be grouped together into reusable collections.

But creating tools is only one part of the process.

An important question still remains:

> **How does an LLM actually know which tool to use and what arguments to provide?**

This is where **Tool Calling** comes in.

In **Part 17**, we will explore **Tool Calling in LangChain** and understand how an LLM can be connected to tools and generate structured tool calls when it determines that a tool is required.

We will cover:

- Tool Binding — Register tools with an LLM so it knows which tools are available, what they do, and what input format they expect.
- Tool Calling — Understand how an LLM selects a tool and generates the tool name and arguments without actually executing the tool itself.
- Tool Execution — Learn how the selected tool is actually executed using the arguments generated during tool calling.
- Currency Conversion Tool — Build a practical example where the LLM first obtains a currency conversion rate and then uses that result to perform the conversion.
- Multi-step Tool Calling — Understand how the result of one tool can be used as an input for another tool.

The currency conversion example can be visualized as:

```
User
"Convert 80 USD to INR"
        ↓
       LLM
        ↓
get_conversion_factor
        ↓
 Exchange Rate
        ↓
       LLM
        ↓
      convert
        ↓
   Converted Value
        ↓
   Final Response
```

This example will help us understand the complete distinction between **tool binding**, **tool calling**, and **tool execution**.

The overall flow is:

```
        Tools
          ↓
    Tool Binding
          ↓
         LLM
          ↓
    Tool Calling
          ↓
  Tool Name + Arguments
          ↓
   Tool Execution
          ↓
     Tool Result
          ↓
         LLM
          ↓
    Final Response
```

This will take us one step further from simply **creating tools** to understanding how an LLM can **select and use those tools**, which is a fundamental mechanism behind tool-using AI agents.

> **Series**: Generative AI using LangChain — Part 16 of 18

## Connect with me

**_Connect with me on_**[**_LinkedIn_**](https://www.linkedin.com/in/shubhamnagar234/)**_,_**[**_GitHub_**](https://github.com/shubhamnagar234)**_,_**[**_X (Twitter)_**](https://x.com/nagarshubham234)**_, or explore my_**[**_Portfolio_**](https://shubhamnagar234.vercel.app/)**_._**
