---
title: "Tool Calling in LangChain: How LLMs Use Tools to Take Action — Part 17"
author: Shubham Nagar
author_url: "https://medium.com/@shubhamnagar234"
published: 2026-12-03
source: Medium
source_url: "https://medium.com/@shubhamnagar234/tool-calling-in-langchain-how-llms-use-tools-to-take-action-part-17-361a4ffdce5d"
reading_time: 21 min read
---

# Tool Calling in LangChain: How LLMs Use Tools to Take Action — Part 17

> A beginner-friendly guide to tool binding, tool calling, tool execution, and multi-step tool workflows in LangChain.

In the previous part, we explored **Tools in LangChain** and learned how tools give LLMs access to capabilities outside their normal language-generation abilities.

We created **custom tools** using `@tool`, explored `StructuredTool` and `BaseTool`, and saw how related tools can be grouped together into **Toolkits**.

But creating a tool is only the beginning.

We now need to answer an important question:

> **How does an LLM actually use a tool?**

In this part, we’ll first understand **Tool Binding**, then see how **Tool Calling** works, followed by **Tool Execution**.

Finally, we’ll build a more practical **currency conversion workflow**, where one tool retrieves the conversion rate and another tool uses that rate to calculate the converted amount. The attached implementation uses `get_conversion_factor` and `convert` as the two tools in this workflow.

By the end, we’ll understand how multiple tool calls can work together to complete a single user request.

## Overview

- _Tool Structure_
- _Tool Binding_
- _Tool Calling_
- _Tool Execution_
- _Currency Conversion Tool_
- _Key Takeaways_
- _Conclusion_
- _What’s Next?_

![An overview of how LLMs can interact with external capabilities through tools.](https://miro.medium.com/v2/1*Ks_Bf5p_SWNIwmHoUmzJuQ.png)

_An overview of how LLMs can interact with external capabilities through tools._

## Tool Structure

Before understanding **Tool Binding** and **Tool Calling**, we first need to understand what information a tool exposes to an LLM.

A tool is not just a Python function that can be executed. It also contains information that helps the LLM understand **what the tool does** and **what inputs it expects**.

A tool can be thought of as having the following basic structure:

```
              Tool
                │
        ┌───────┼────────┐
        ↓       ↓        ↓
      Input    Name   Description
     Schema
```

The important parts are:

- Input → The arguments that the tool receives.
- Name → The name used to identify the tool.
- Description → Explains what the tool does.
- Input Schema → Defines the expected structure and types of the arguments.

For example, our `multiply` tool can be represented as:

```
Tool: multiply

Description:
Multiply two numbers
Input Schema:
{
    "a": integer,
    "b": integer
}
```

This information becomes important when we connect a tool to an LLM.

The LLM needs to know:

> **Which tools are available?**
>
> **What does each tool do?**
>
> **What arguments does each tool require?**

This leads to the next concept: **Tool Binding**.

Once tools are bound to an LLM, the model can determine whether a tool is relevant to a user’s request and generate a structured **tool call**.

> **A tool provides the information and interface needed to perform an action, while tool binding makes that tool available to the LLM for tool calling.**

Now that we understand the structure of a tool, let’s see how we **bind tools to an LLM**.

## Tool Binding

After defining a tool, the LLM still needs to know that the tool exists and understand how it can use it.

**Tool Binding** is the step where we **register tools with a Language Model (LLM)** so that:

- The LLM knows what tools are available
- The LLM knows what each tool does, through the tool’s description
- The LLM knows what input format to use, through the tool’s input schema

In other words, tool binding connects the **LLM** with the **tools** it is allowed to use.

![Tool binding connects an LLM with available tools, their descriptions, and their input schemas.](https://miro.medium.com/v2/1*ukhjeRneWpB5NGrJ-1qQkw.png)

_Tool binding connects an LLM with available tools, their descriptions, and their input schemas._

## Tool Structure vs Tool Binding

It is useful to distinguish these two concepts:

**Tool Structure**

A tool contains information such as:

- Name — identifies the tool.
- Description — explains what the tool does.
- Input — represents the arguments provided to the tool.
- Input Schema — defines the expected structure and types of those arguments.

```
Tool Structure
     ↓
What the tool contains
     ↓
Name + Description + Input Schema
```

**Tool Binding**

Tool binding makes this information available to the LLM:

```
Tool
 ├── Name
 ├── Description
 ├── Input
 └── Input Schema
        │
        ▼
   Tool Binding
        │
        ▼
       LLM
```

```
Tool Binding
     ↓
Connect tools to the LLM
     ↓
LLM becomes aware of available tools
```

Once tools are bound, the LLM can determine **which available tool is relevant to a user’s request and what arguments that tool expects**.

> **Tool binding does not execute the tool. It makes the tool available to the LLM for potential tool calls.**

### Code Example: Binding a Tool to an LLM

Now let’s see how we can bind a custom tool to a Language Model.

In this example, we will create a simple `multiply` tool and then bind it to a `ChatGoogleGenerativeAI` model.

```python
# If using ChatOpenAI
# from langchain_openai import ChatOpenAI

from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_core.tools import tool
from langchain_core.messages import HumanMessage

# Create a custom tool
@tool
def multiply(a: int, b: int) -> int:
    """Given 2 numbers a and b this tool returns their product"""
    return a * b

# Test the tool directly
print(multiply.invoke({"a": 3, "b": 4}))

# Tool binding

# If using ChatOpenAI
# llm = ChatOpenAI()

# If using ChatGoogleGenerativeAI
# Initialize ChatGoogleGenerativeAI
llm = ChatGoogleGenerativeAI()

# Test the LLM
print(llm.invoke("hi"))

# Bind the tool to the LLM
llm_with_tools = llm.bind_tools([multiply])

# Invoke the LLM with the bound tool
print(llm_with_tools.invoke("Hi how are you"))
```

The `multiply` tool and its direct invocation are shown in the uploaded implementation, followed by `llm.bind_tools([multiply])`.

### Understanding the Code

Let’s break the code down step by step.

**1. Creating the Tool**

```python
@tool
def multiply(a: int, b: int) -> int:
    """Given 2 numbers a and b this tool returns their product"""
    return a * b
```

The `@tool` decorator converts the Python function into a LangChain tool.

The function accepts two integer inputs:

- a
- b

and returns their product.

The docstring describes what the tool does. This description becomes important when the tool is provided to an LLM.

**2. Testing the Tool Directly**

```python
print(multiply.invoke({"a": 3, "b": 4}))
```

Here, we invoke the tool directly with the required inputs.

The input is provided as a dictionary:

```json
{"a": 3, "b": 4}
```

The tool executes:

```
3 × 4
```

and returns:

```
12
```

### 3. Initializing the LLM

```
llm = ChatGoogleGenerativeAI()
```

This creates the chat model that we will connect with our tool.

The uploaded implementation also shows an alternative `ChatOpenAI` import/commented setup.

### 4. Invoking the LLM Directly

```python
print(llm.invoke("hi"))
```

Before binding any tools, we can invoke the LLM normally.

At this stage, the model is simply receiving the user’s message and generating a response.

There is no tool available to the model yet.

### 5. Binding the Tool

This is the important step:

```
llm_with_tools = llm.bind_tools([multiply])
```

`bind_tools()` connects the `multiply` tool to the LLM.

After this step, the model receives information about the available tool, including its:

- Name
- Description
- Input schema

Conceptually:

```
multiply
   │
   ├── name
   ├── description
   └── input schema
          │
          ▼
     bind_tools()
          │
          ▼
         LLM
```

The uploaded source uses exactly this binding operation: `llm.bind_tools([multiply])`.

### 6. Invoking the LLM with the Bound Tool

```python
print(llm_with_tools.invoke("Hi how are you"))
```

Now we invoke the LLM that has the tool available.

Notice an important distinction:

> **Binding a tool does not mean that the tool is automatically executed.**

It only makes the tool available to the model.

The model can decide whether a tool is relevant based on the user’s request.

For example, a request such as:

```
What is 3 multiplied by 4?
```

could lead the model to produce a tool call for:

```
multiply(a=3, b=4)
```

But a conversational request such as:

```
Hi, how are you?
```

does not require the `multiply` tool.

### Output

The first output is deterministic:

```
12
```

because:

```
multiply.invoke({"a": 3, "b": 4})
```

directly executes the multiplication function.

The LLM outputs are model-dependent. For:

```python
print(llm.invoke("hi"))
```

the model returns an AI message containing its response.

For:

```python
print(llm_with_tools.invoke("Hi how are you"))
```

the model can respond normally because the question does not require the `multiply` tool.

A tool-related request can instead produce an AI message containing a tool call, whose structure is conceptually similar to:

```
AIMessage
    └── tool_calls
          └── multiply
                ├── a: 3
                └── b: 4
```

The exact message representation can vary depending on the model and LangChain/provider version.

### How the Code Executes

Let’s follow the complete execution step by step.

### Step 1 — Create the Tool

```
multiply()
```

The Python function is converted into a LangChain tool using `@tool`.

### Step 2 — Test the Tool

```json
{"a": 3, "b": 4}
        ↓
    multiply
        ↓
       12
```

The tool can execute independently.

### Step 3 — Create the LLM

```
ChatGoogleGenerativeAI
```

We initialize the Language Model.

### Step 4 — Bind the Tool

```
LLM + multiply
       ↓
llm_with_tools
```

The tool’s name, description, and input schema are made available to the LLM.

### Step 5 — User Sends a Request

For example:

```
"What is 3 multiplied by 4?"
```

### Step 6 — LLM Determines Whether a Tool Is Needed

The model sees that `multiply` is available and determines that the request can be handled using that tool.

### Step 7 — Tool Call Is Generated

Conceptually:

```
multiply
a = 3
b = 4
```

### Step 8 — Tool Executes

```
3 × 4 = 12
```

### Step 9 — Result Can Be Used by the LLM

The tool result can then be passed back into the model as part of a tool-calling workflow so that the model can produce the final response.

### Complete Flow

```
                 User Query
                     │
                     ▼
              ┌─────────────┐
              │     LLM     │
              └──────┬──────┘
                     │
              Tool is bound
                     │
                     ▼
              ┌─────────────┐
              │   multiply  │
              │    Tool     │
              └──────┬──────┘
                     │
               Tool Call
              a = 3, b = 4
                     │
                     ▼
              ┌─────────────┐
              │   Python    │
              │   Function  │
              └──────┬──────┘
                     │
                   3 × 4
                     │
                     ▼
                    12
```

> **Tool binding connects an LLM with available tools by providing the tool’s name, description, and input schema. Binding makes tools available to the model, but the actual tool execution happens only when a tool call is made.**

**Transition:** Now that we understand how tools are bound to an LLM, the next step is to see how an LLM actually **decides to call a tool and how that tool call is executed**. This leads us directly to **Tool Calling**.

## Tool Calling

Now that we understand **Tool Binding**, we can move to the next step: **Tool Calling**.

**Tool Calling** is the process where the **LLM (Large Language Model)** decides, during a conversation or task, that it needs to **use a specific tool** and generates a structured tool call containing:

- Tool name — the tool the model wants to use.
- Arguments — the input values that should be passed to that tool.

An important distinction is that the **LLM does not actually execute the tool**. It only generates the tool call. The actual execution is handled by the application or tool-calling workflow.

For example, suppose we have already bound the `multiply` tool to the LLM and ask:

```
What's 8 multiplied by 7?
```

The LLM can generate a structured tool call conceptually like:

```json
{
  "tool": "multiply",
  "args": {
    "a": 8,
    "b": 7
  }
}
```

The important idea is:

```
LLM
 │
 │ decides which tool to use
 ▼
Tool Call
 │
 ├── tool: multiply
 └── args: a=8, b=7
 │
 ▼
Application executes the tool
 │
 ▼
56
```

### Code Example

The project code first creates the `multiply` tool, binds it to the LLM, and then accesses the model's generated `tool_calls`.

```python
# If using ChatOpenAI
# from langchain_openai import ChatOpenAI

from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_core.tools import tool
from langchain_core.messages import HumanMessage

# Create a custom tool
@tool
def multiply(a: int, b: int) -> int:
    """Given 2 numbers a and b this tool returns their product"""
    return a * b

# Test the tool directly
print(multiply.invoke({"a": 3, "b": 4}))

# Initialize the LLM

# If using ChatOpenAI
# llm = ChatOpenAI()

# If using ChatGoogleGenerativeAI
llm = ChatGoogleGenerativeAI()

# Bind the tool to the LLM
llm_with_tools = llm.bind_tools([multiply])

# Tool calling
print(llm_with_tools.invoke("Hi how are you").tool_calls[0])
```

### Understanding the Code

Let’s understand the tool-calling part step by step.

### 1. Create the Tool

```python
@tool
def multiply(a: int, b: int) -> int:
    """Given 2 numbers a and b this tool returns their product"""
    return a * b
```

The `@tool` decorator converts the Python function into a LangChain tool.

The tool expects two arguments:

```
a → integer
b → integer
```

and returns:

```
a × b
```

For example:

```
3 × 4 = 12
```

### 2. Bind the Tool to the LLM

```
llm_with_tools = llm.bind_tools([multiply]
```

This is the step we discussed in the previous section.

The LLM now knows that the `multiply` tool is available and has information about its schema and description.

Conceptually:

```
                 LLM
                  │
                  │ bind_tools()
                  ▼
             ┌──────────┐
             │ multiply │
             └──────────┘
```

### 3. Send a User Request

The source code then invokes the tool-enabled LLM:

```
llm_with_tools.invoke("Hi how are you")
```

The model receives the user’s message and can determine whether a tool is required.

**Important:** the exact source code uses `"Hi how are you"`. That message does not ask for multiplication, so whether a `tool_calls` entry is returned depends on the model/provider. Therefore, `tool_calls[0]` is not guaranteed to exist for that exact input.

For a clear tool-calling demonstration, use the type of request described above:

```python
response = llm_with_tools.invoke("What's 8 multiplied by 7?")
print(response.tool_calls)
```

Now the model has a clear reason to select the `multiply` tool.

### 4. Inspect the Tool Call

The important property is:

```
response.tool_calls
```

This contains the tool calls generated by the model.

Conceptually, the result can look like:

```
[
    {
        "name": "multiply",
        "args": {
            "a": 8,
            "b": 7
        }
    }
]
```

The model has **not calculated**`8 × 7`**itself through the Python function** at this point.

It has only said:

```
I want to call:
multiply(a=8, b=7)
```

### Output

For a multiplication request such as:

```python
response = llm_with_tools.invoke(
    "What's 8 multiplied by 7?"
)

print(response.tool_calls)
```

the tool-call structure can look conceptually like:

```
[
    {
        'name': 'multiply',
        'args': {
            'a': 8,
            'b': 7
        }
    }
]
```

The exact representation can vary depending on the model provider and LangChain version.

The important information is:

```
Tool Name → multiply
Arguments → a=8, b=7
```

The final value `56` is **not the tool-call output yet**. It is the result that the `multiply` Python function would produce when the application executes the generated call.

### How the Code Executes

Let’s follow the complete execution.

### Step 1 — Define the Tool

```
multiply(a, b)
```

### Step 2 — Bind the Tool

```
LLM
 │
 └── multiply
```

### Step 3 — User Asks a Question

```
What's 8 multiplied by 7?
```

### Step 4 — LLM Determines That a Tool Is Needed

The model identifies that the `multiply` tool can handle the request.

### Step 5 — LLM Generates a Tool Call

```
Tool: multiply
Arguments:
    a = 8
    b = 7
```

### Step 6 — Application Receives the Tool Call

The application can inspect:

```
response.tool_calls
```

### Step 7 — Application Executes the Tool

The tool receives:

```json
{
    "a": 8,
    "b": 7
}
```

and executes:

```
8 * 7
```

### Step 8 — Tool Returns the Result

```
56
```

### Complete Tool Calling Flow

```
                  User
                   │
                   ▼
          "What's 8 × 7?"
                   │
                   ▼
            ┌─────────────┐
            │     LLM     │
            └──────┬──────┘
                   │
             Tool Decision
                   │
                   ▼
          ┌─────────────────┐
          │   Tool Call     │
          │                 │
          │ name: multiply  │
          │ a: 8            │
          │ b: 7            │
          └────────┬────────┘
                   │
                   ▼
          Application executes
                   │
                   ▼
          ┌─────────────────┐
          │    multiply     │
          │     8 × 7       │
          └────────┬────────┘
                   │
                   ▼
                  56
```

This gives us an important distinction:

```
Tool Binding
     ↓
Makes tools available to the LLM

Tool Calling
     ↓
LLM selects a tool and generates its arguments
Tool Execution
     ↓
Application actually runs the tool
```

> **Tool calling is the bridge between an LLM’s decision and the actual execution of an external function. The LLM generates the tool name and arguments, while the application executes the tool.**

## Tool Execution

Tool Calling only tells us **which tool should be used and with which arguments**. The tool itself is not executed by the LLM.

The next step is **Tool Execution**, where the application or LangChain takes the tool call generated by the LLM and actually runs the corresponding Python function.

For example, if the user asks:

> **Can you multiply 3 with 1000?**

The LLM can generate a tool call such as:

```
Tool: multiply
Arguments:
{
    "a": 3,
    "b": 1000
}
```

LangChain can then use those arguments to execute:

```
multiply(a=3, b=1000)
```

and the tool returns:

```
3000
```

### Complete Code

The following example follows the tool-calling flow from the project code: create a tool, bind it to the model, invoke the model, execute the returned tool call, and add the result back to the message history.

```python
# If using ChatOpenAI
# # from langchain_openai import ChatOpenAI
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_core.tools import tool
from langchain_core.messages import HumanMessage

# tool create

@tool
def multiply(a: int, b: int) -> int:
    """Given 2 numbers a and b this tool returns their product"""
    return a * b

print(multiply.invoke({"a": 3, "b": 4}))

# tool binding
# If using ChatOpenAI
# llm = ChatOpenAI()

# If using GoogleGenerativeAIEmbeddings
# Initialize ChatGoogleGenerativeAI
llm = ChatGoogleGenerativeAI()

# print(llm.invoke("hi"))

llm_with_tools = llm.bind_tools([multiply])

# tool calling
print(llm_with_tools.invoke("Hi how are you").tool_calls[0])

query = HumanMessage("can you multiply 3 with 1000")

messages = [query]
# print(messages)

result = llm_with_tools.invoke(messages)

messages.append(result)
print(messages)

tool_result = multiply.invoke(result.tool_calls[0])
print(tool_result)

messages.append(tool_result)
print(messages)

print(llm_with_tools.invoke(messages).content)
```

### Understanding the Code

Let’s break the execution into smaller steps.

**1. Create the tool**

```python
@tool
def multiply(a: int, b: int) -> int:
    """Given 2 numbers a and b this tool returns their product"""
    return a * b
```

The `@tool` decorator converts the Python function into a LangChain tool.

The tool accepts two arguments:

```
a → integer
b → integer
```

and returns their product.

**2. Bind the tool to the LLM**

```
llm_with_tools = llm.bind_tools([multiply])
```

This makes the `multiply` tool available to the LLM.

The model can now recognize that it has access to a tool named `multiply`, along with its description and input schema.

**3. Send the user’s request**

```
query = HumanMessage(
    "Can you multiply 3 with 1000?"
)

messages = [query]
result = llm_with_tools.invoke(messages)
```

The LLM receives the user’s request and determines that the `multiply` tool is appropriate.

Importantly, **the LLM does not execute the Python function at this point**.

Instead, it produces a tool call containing the tool name and arguments.

**4. Access the generated tool call**

```
result.tool_calls[0]
```

This retrieves the first tool call generated by the model.

Conceptually, it contains information similar to:

```json
{
    "name": "multiply",
    "args": {
        "a": 3,
        "b": 1000
    }
}
```

The exact metadata can vary by model/provider.

**5. Execute the tool**

```
tool_result = multiply.invoke(
    result.tool_calls[0]
)
```

This is the actual **Tool Execution** step.

LangChain takes the tool call arguments and invokes the `multiply` tool.

Conceptually:

```
LLM Tool Call
     ↓
multiply
     ↓
a = 3
b = 1000
     ↓
3 × 1000
     ↓
3000
```

**6. Add the result back to the messages**

```
messages.append(tool_result)
```

The tool result is added to the conversation history.

This is important because the LLM needs to see the result of the tool execution before producing the final response.

**7. Generate the final response**

```
llm_with_tools.invoke(messages).content
```

Now the LLM has access to:

```
User request
      ↓
LLM tool call
      ↓
Tool result: 3000
```

It can use that result to produce the final natural-language response.

### Output

The direct tool test:

```python
print(multiply.invoke({"a": 3, "b": 4}))
```

produces:

```
12
```

For the actual tool-calling flow, the model generates a tool call for:

```
multiply
a = 3
b = 1000
```

The tool then executes:

```
3000
```

The final response is generated by the LLM after receiving the tool result. The exact wording of that response can vary depending on the model.

### How the Code Executes

The complete process can be visualized as:

```
User
 │
 │ "Can you multiply 3 with 1000?"
 ↓
LLM
 │
 │ Tool Call
 │ multiply(a=3, b=1000)
 ↓
Application / LangChain
 │
 │ Execute Tool
 ↓
multiply()
 │
 │ 3 × 1000
 ↓
3000
 │
 │ Add result to messages
 ↓
LLM
 │
 │ Generate final response
 ↓
"3 × 1000 = 3000"
```

The important distinction is:

> **Tool Calling is the LLM deciding what tool to call and providing its arguments. Tool Execution is the application actually running that tool and obtaining the result.**

This separation is fundamental to building tool-using LLM applications in LangChain.

## Currency Conversion Tool

Now that we understand **Tool Calling** and **Tool Execution**, let’s look at a more realistic example where an LLM needs to use **multiple tools in sequence**.

Consider the user query:

> **“Convert 80 USD to INR.”**

The LLM does not necessarily know the current exchange rate. Instead, it can use one tool to fetch the conversion rate and another tool to perform the calculation.

![Diagram showing a user asking to convert 80 USD to INR, followed by a tool calling a conversion function, an exchange-rate API returning the rate, and a second conversion step producing the INR value.](https://miro.medium.com/v2/1*POk6xNBVAwsrw1yaMaUBTw.png)

_Currency conversion workflow where the LLM calls tools to retrieve an exchange rate and calculate the converted amount._

### How an AI Agent Converts Currency

The workflow can be understood as a sequence of tool calls:

1. User says: “Convert 80 USD to INR.”
2. LLM decides: “I don’t know the current exchange rate. First, I should call _get_conversion_factor_."
3. Tool executes: The get_conversion_factor tool calls the exchange-rate API and returns the current conversion rate.
4. LLM receives the result: For example, if the API returns a rate of 95, the LLM now has the information required for the calculation.
5. LLM decides to call the next tool: “Now I should call _convert_ with _80_ and the conversion rate _95_."
6. Tool executes: 80 × 95 = 7600
7. LLM summarizes the result: “80 USD is 7600 INR at the current exchange rate.”

So the important idea is that **one tool call can provide information required by another tool**.

### Complete Code

The project implements this workflow using two custom tools: `get_conversion_factor` and `convert`.

```python
# If using ChatOpenAI
# # from langchain_openai import ChatOpenAI
from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_core.tools import tool
from langchain_core.messages import HumanMessage
import requests

# tool create
from langchain_core.tools import InjectedToolArg
from typing import Annotated
from langchain.agents import initialize_agent, AgentType

@tool
def get_conversion_factor(base_currency: str, target_currency: str) -> float:
    """
    This function fetches the currency conversion factor between a given base currency and a target currency
    """
    url = f"https://v6.exchangerate-api.com/v6/c754eab14ffab33112e380ca/pair/{base_currency}/{target_currency}"

    response = requests.get(url)

    return response.json()

@tool
def convert(
    base_currency_value: int, conversion_rate: Annotated[float, InjectedToolArg]
) -> float:
    """
    given a currency conversion rate this function calculates the target currency value from a given base currency value
    """

    return base_currency_value * conversion_rate

# print(convert.args)

print(get_conversion_factor.invoke({"base_currency": "USD", "target_currency": "INR"}))

print(convert.invoke({"base_currency_value": 10, "conversion_rate": 85.16}))

# tool binding
# If using ChatOpenAI
# llm = ChatOpenAI()

# If using GoogleGenerativeAIEmbeddings
# Initialize ChatGoogleGenerativeAI 
llm = ChatGoogleGenerativeAI()

llm_with_tools = llm.bind_tools([get_conversion_factor, convert])

messages = [
    HumanMessage(
        "What is the conversion factor between INR and USD, and based on that can you convert 10 inr to usd"
    )
]

# print(messages)

ai_message = llm_with_tools.invoke(messages)

messages.append(ai_message)

ai_message.tool_calls

import json

for tool_call in ai_message.tool_calls:
    # execute the 1st tool and get the value of conversion rate
    if tool_call["name"] == "get_conversion_factor":
        tool_message1 = get_conversion_factor.invoke(tool_call)
        # fetch this conversion rate
        conversion_rate = json.loads(tool_message1.content)["conversion_rate"]
        # append this tool message to messages list
        messages.append(tool_message1)
    # execute the 2nd tool using the conversion rate from tool 1
    if tool_call["name"] == "convert":
        # fetch the current arg
        tool_call["args"]["conversion_rate"] = conversion_rate
        tool_message2 = convert.invoke(tool_call)
        messages.append(tool_message2)

# print(messages)

llm_with_tools.invoke(messages).content

# Initialize the Agent
agent_executor = initialize_agent(
    tools=[get_conversion_factor, convert],
    llm=llm,
    agent=AgentType.STRUCTURED_CHAT_ZERO_SHOT_REACT_DESCRIPTION,  # using ReAct pattern
    verbose=True,  # shows internal thinking
)

# Run the Agent
user_query = "Hi how are you?"

response = agent_executor.invoke({"input": user_query})

print(response)
```

The project source follows this same two-tool workflow, including the use of `InjectedToolArg` for the conversion rate and sequential processing of the tool calls.

> **Security note:** The project source contains an API key directly inside the exchange-rate URL. For a published article or production application, replace it with an environment variable or another secret-management mechanism rather than exposing the key in source code.

### Understanding the Code

### 1. Creating the `get_conversion_factor` Tool

```python
@tool
def get_conversion_factor(
    base_currency: str,
    target_currency: str
) -> float:
```

This tool accepts two inputs:

- base_currency — the currency we are converting from.
- target_currency — the currency we are converting to.

For example:

```
base_currency = "USD"
target_currency = "INR"
```

The function then calls an exchange-rate API and returns its response.

### 2. Creating the `convert` Tool

```python
@tool
def convert(
    base_currency_value: int,
    conversion_rate: Annotated[float, InjectedToolArg]
) -> float:
```

This tool performs the actual mathematical conversion:

```
return base_currency_value * conversion_rate
```

The interesting part here is:

```
Annotated[float, InjectedToolArg]
```

The conversion rate is not intended to be something the LLM independently supplies. Instead, the application obtains it from the first tool and injects it before executing the second tool.

This is important because it creates a dependency between the two tool calls:

```
get_conversion_factor
        ↓
conversion_rate
        ↓
convert
```

### 3. Binding Both Tools

```
llm_with_tools = llm.bind_tools(
    [get_conversion_factor, convert]
)
```

Now the LLM knows that these two tools are available.

It can decide which tool to call based on the user’s request.

The project binds both tools to the model before sending the user query.

### 4. Sending the User Query

```
messages = [
    HumanMessage(
        "What is the conversion factor between INR and USD, "
        "and based on that can you convert 10 INR to USD?"
    )
]
```

The user asks for both:

1. the conversion factor
2. the converted amount

The LLM therefore needs information from the first tool before the second calculation can be completed.

### 5. Getting the LLM’s Tool Calls

```python
ai_message = llm_with_tools.invoke(messages)

messages.append(ai_message)

print(ai_message.tool_calls)
```

The LLM generates one or more tool calls.

Conceptually, the first call may look like:

```
get_conversion_factor(
    base_currency="INR",
    target_currency="USD"
)
```

The important point is that the LLM is **requesting tool execution**. It is not executing the Python function itself.

### 6. Executing the First Tool

```
tool_message1 = get_conversion_factor.invoke(
    tool_call
)
```

The application executes the `get_conversion_factor` tool.

The API returns information containing the conversion rate.

The code then extracts that value:

```
conversion_rate = json.loads(
    tool_message1.content
)["conversion_rate"]
```

For example:

```
conversion_rate = 0.0105
```

The exact value depends on the exchange rate returned by the API at runtime.

### 7. Passing the Result to the Next Tool

The second tool requires the conversion rate.

The code injects the value obtained from the first tool:

```
tool_call["args"]["conversion_rate"] = conversion_rate
```

Now the second tool has everything it needs:

```
base_currency_value
        +
conversion_rate
        ↓
      convert
```

### 8. Executing the Second Tool

```
tool_message2 = convert.invoke(
    tool_call
)
```

The `convert` function performs:

```
base_currency_value * conversion_rate
```

and returns the converted amount.

The result is then appended to the message history:

```
messages.append(tool_message2)
```

The project follows this exact pattern of executing the first tool, extracting its conversion rate, injecting that value into the second tool, and executing the second tool.

### 9. Generating the Final Response

Finally:

```
final_response = llm_with_tools.invoke(
    messages
)
```

At this point, the conversation contains:

```
User Question
      ↓
First Tool Call
      ↓
Exchange Rate
      ↓
Second Tool Call
      ↓
Converted Amount
```

The LLM can now use the tool results to generate the final natural-language response.

### Output

The intermediate results can look conceptually like:

```
Tool Call:
get_conversion_factor
base_currency = INR
target_currency = USD

Tool Result:
conversion_rate = <current API value>

Tool Call:
convert
base_currency_value = 10
conversion_rate = <value from first tool>

Tool Result:
<converted amount>
```

The exact exchange rate and final amount are **dynamic** because the first tool retrieves the current rate from an external API.

### How the Code Executes

The complete multi-tool workflow is:

```
                    User
                      │
                      │ "Convert 80 USD to INR"
                      ↓
                     LLM
                      │
                      │ Tool Call #1
                      ↓
          get_conversion_factor
                      │
                      │ Exchange-rate API
                      ↓
                Conversion Rate
                      │
                      ↓
                     LLM
                      │
                      │ Tool Call #2
                      ↓
                   convert
                      │
                      │ amount × rate
                      ↓
                Converted Amount
                      │
                      ↓
                     LLM
                      │
                      ↓
               Final Response
```

The key idea is that **tool calls can form a sequence where the output of one tool becomes an input to another tool**.

> **Tool Calling allows the LLM to decide which tools are needed, while Tool Execution allows the application to actually run those tools and pass their results through the workflow.**

## Key Takeaways

- Tools extend the capabilities of LLMs by allowing them to interact with external functions, APIs, and other systems.
- Tool Binding registers tools with an LLM so the model knows which tools are available, what they do, and what input schema they expect.
- Tool Calling is the process where the LLM decides which tool should be used and generates the tool name and arguments. The LLM does not execute the tool itself.
- Tool Execution is the actual execution of the Python tool using the arguments generated by the LLM.
- Multiple tools can work together in sequence, where the result from one tool can become an input for another tool.
- **InjectedToolArg** can be used when an argument should be supplied by the application or runtime rather than generated by the LLM.
- The currency conversion example demonstrates this workflow: retrieve the exchange rate with get_conversion_factor, inject the rate into convert, execute the conversion, and provide the result back to the LLM.

> **Tool Calling connects an LLM’s decision-making with real tool execution, allowing applications to perform actions and use information beyond the model’s built-in knowledge.**

## Conclusion

In this part, we explored **Tool Calling in LangChain** and how it allows an LLM to interact with external tools and functions.

We started by understanding the difference between **Tool Binding**, **Tool Calling**, and **Tool Execution**. Tool binding makes tools available to the LLM, tool calling allows the LLM to select a tool and generate its arguments, and tool execution actually runs the corresponding Python function.

We then explored a **currency conversion workflow** using two tools:

- get_conversion_factor — retrieves the exchange rate from an external API.
- convert — uses the exchange rate to calculate the converted currency value.

The example also demonstrated how the result of one tool can be used as an input to another tool, with `InjectedToolArg` allowing the application to provide the conversion rate rather than requiring the LLM to generate it.

The overall workflow can be summarized as:

```
User Request
     ↓
LLM
     ↓
Tool Call
     ↓
Tool Execution
     ↓
Tool Result
     ↓
LLM
     ↓
Final Response
```

This is an important building block for creating **AI agents and tool-using LLM applications**, because the model can decide when external functionality is needed while the application remains responsible for executing the tools.

> **Tool Calling bridges the gap between an LLM’s reasoning and real-world actions by allowing the model to request tools and the application to execute them.**

### What’s Next?

In this part, we explored **Tool Calling in LangChain** and learned how an LLM can be connected to tools and generate structured tool calls when it determines that an external action is required.

We started by understanding the difference between **Tool Binding**, **Tool Calling**, and **Tool Execution**. We also built a practical currency conversion example where the result of one tool could be used as input for another tool.

The overall flow was:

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

But there is still an important question:

> **What happens when we want the LLM to decide which tools to use, perform multiple actions, observe the results, and continue working toward a final answer?**

This is where **AI Agents** come in.

In **Part 18**, we will explore **AI Agents in LangChain** and understand how an agent combines an LLM with tools, reasoning, and an execution loop to accomplish multi-step tasks. The Part 18 project demonstrates this using a **ReAct agent**, `AgentExecutor`, a search tool, and a custom weather tool.

We will cover:

- What is an AI Agent? — Understand how an agent receives a high-level goal and determines the actions required to accomplish it.
- Characteristics of AI Agents — Explore goal-driven behavior, autonomous planning, tool usage, context awareness, and adaptation.
- ReAct — Learn how the Reasoning + Acting pattern allows an agent to alternate between reasoning and tool actions.
- Agent & Agent Executor — Understand how AgentExecutor manages the agent loop, executes tools, collects observations, and continues until a final answer is produced.
- Creating an Agent — Build an agent using create_react_agent, an LLM, tools, and a prompt.
- Creating an Agent Executor — Connect the agent with its tools using AgentExecutor.
- Complete Agent Flow — Follow the complete cycle from user query → agent reasoning → tool execution → observation → final response.
- Practical Example — Build an agent that can first search for information and then use that information to retrieve current weather data.

The complete agent loop can be visualized as:

```sql
              User Query
                   ↓
                Agent
                   ↓
            LLM Reasoning
                   ↓
             Select Action
                   ↓
             Execute Tool
                   ↓
              Observation
                   ↓
          Update Agent Context
                   ↓
            LLM Reasoning
                   ↓
        ┌──────────┴──────────┐
        ↓                     ↓
   Another Action         Final Answer
        ↓                     ↓
   Execute Tool             Output
        │
        └──────→ Loop
```

This will take us one step further from **using tools individually** to building systems where an LLM can **reason about a goal, choose appropriate tools, execute multiple actions, observe their results, and continue until the task is complete**.

**Tools give an LLM the ability to act. An agent adds the reasoning and orchestration needed to decide how and when those tools should be used.**

> **Series:** Generative AI using LangChain — Part 17 of 18

## Connect with me

**_Connect with me on_**[**_LinkedIn_**](https://www.linkedin.com/in/shubhamnagar234/)**_,_**[**_GitHub_**](https://github.com/shubhamnagar234)**_,_**[**_X (Twitter)_**](https://x.com/nagarshubham234)**_, or explore my_**[**_Portfolio_**](https://shubhamnagar234.vercel.app/)**_._**
