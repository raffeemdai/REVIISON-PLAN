---
title: "Building an AI Agent in LangChain: ReAct, Tools, and AgentExecutor — Part 18"
author: Shubham Nagar
author_url: "https://medium.com/@shubhamnagar234"
published: 2026-10-04
source: Medium
source_url: "https://medium.com/@shubhamnagar234/building-an-ai-agent-in-langchain-react-tools-and-agentexecutor-part-18-74768a239f11"
reading_time: 25 min read
---

# Building an AI Agent in LangChain: ReAct, Tools, and AgentExecutor — Part 18

> A beginner-friendly guide to AI agents, ReAct, agent executors, tool usage, and building an end-to-end agent with LangChain.

In the previous part, we explored **Tool Calling in LangChain** and learned how an LLM can select tools and generate the arguments required to call them.

But there is still an important limitation.

Tool calling allows an LLM to decide **which tool to call**, but real-world tasks often require **multiple steps**.

For example, imagine asking an AI system:

> **“Find the capital of India, then find its current weather condition.”**

The system needs to:

1. Understand the request.
2. Determine that it needs external information.
3. Search for the capital of India.
4. Use the result from that search.
5. Call a weather tool using the city it discovered.
6. Observe the weather result.
7. Produce the final answer.

This is more than a single tool call.

We need a system that can **reason about the task, decide what action to take, execute that action, observe the result, and continue until the task is complete**.

This is where **AI Agents** come in.

An AI agent combines an LLM’s reasoning and decision-making capabilities with tools that allow it to interact with external systems. The Part 18 project demonstrates this using a **ReAct agent**, `AgentExecutor`, a DuckDuckGo search tool, and a custom weather tool.

### What We Will Build

In this part, we will build an agent that can work through a multi-step task using multiple tools.

The overall idea is:

```sql
User Query
    ↓
AI Agent
    ↓
Reasoning
    ↓
Select Tool
    ↓
Execute Tool
    ↓
Observation
    ↓
Reason Again
    ↓
Select Next Tool
    ↓
Execute Tool
    ↓
Final Answer
```

We will explore the **ReAct (Reasoning + Acting)** pattern and see how LangChain’s `AgentExecutor` manages this iterative process.

## Overview

- _AI Agent Demo_
- _What is an AI Agent?_
- _Characteristics of AI Agents_
- _ReAct_
- _Agent & AgentExecutor_
- _Creating an Agent_
- _Creating an AgentExecutor_
- _Complete Agent Flow_
- _Agent Example_
- _Building an End-to-End AI Agent_
- _Key Takeaways_
- _Conclusion_
- _What’s Next?_

## AI Agent Demo

Before diving into the implementation details, let’s look at the kind of problem an AI Agent can solve.

### AI-Powered End-to-End Travel Booking Agent

Travel planning often requires users to move between multiple platforms for transportation, accommodation, local travel, and activities.

For example, a single trip may involve:

- Train or flight booking
- Hotel booking
- Cab or local transportation
- Activity planning
- Return journey planning
- Budget calculation
- Booking confirmations

Manually coordinating all these steps can be time-consuming and repetitive.

An AI Agent can instead receive a **high-level travel goal** and coordinate the required steps.

### Problem Statement

The goal is to design an AI Agent that can understand a user’s travel requirements in natural language and autonomously coordinate a sequence of travel-planning and booking tasks.

The agent should be able to work with:

- Train/Flight Booking
- Hotel Booking
- Cab Booking
- Travel preferences
- Budget constraints
- Itinerary planning

The agent should collect user preferences, make decisions, coordinate the required actions in the appropriate order, and produce a complete travel itinerary.

![AI travel agent interface showing train, hotel, and cab booking workflows.](https://miro.medium.com/v2/1*qF0CMBydfldsF_1MfaX_BA.png)

_AI Agent Demo — an end-to-end travel booking scenario involving transportation, accommodation, and local travel._

### Solution

Let’s walk through how the AI Travel Agent handles the request.

### Step 1 — User Request

The user asks the AI Travel Agent to create a **budget-friendly travel itinerary from Delhi to Goa**, including transportation, accommodation, local travel, sightseeing, and overall trip planning.

### Step 2 — Understanding Intent

The agent extracts important travel details such as:

- Origin
- Destination
- Travel dates
- Trip duration
- Budget preference
- Overall travel objective

This gives the agent the information required to plan the trip.

### Step 3 — Research Transport Options

The agent researches available train and flight options and compares factors such as:

- Ticket price
- Travel duration
- Availability
- Convenience

It can then identify suitable transportation options based on the user’s requirements.

### Step 4 — Search for Affordable Stay

The agent searches for suitable accommodation and applies constraints such as:

- Maximum price
- Location
- Ratings
- Reviews

It presents suitable options for the user to review and approve.

### Step 5 — Plan Local Travel

After reaching Goa, the agent evaluates local transportation options such as:

- Scooters
- Cabs
- Public transportation

It recommends an option based on the user’s travel requirements and budget.

### Step 6 — Plan Activities

The agent creates a draft, day-wise itinerary containing activities such as:

- Beaches
- Attractions
- Food spots
- Cultural locations
- Leisure activities

The itinerary can be adjusted based on the user’s preferences.

### Step 7 — Return Journey Planning

The agent also analyzes return transportation options.

It compares available trains and flights based on:

- Schedule
- Cost
- Travel duration
- Comfort

The user can then select the preferred option.

### Step 8 — Budget Summary

The agent consolidates the estimated expenses into a single budget summary.

This can include:

- Transportation
- Accommodation
- Local travel
- Food
- Sightseeing
- Miscellaneous expenses

This gives the user a complete view of the expected trip cost.

### Step 9 — Confirm Bookings

The agent waits for user approval before proceeding with the selected bookings.

After confirmation, it can coordinate the required booking actions and provide reservation details.

### Step 10 — Final Itinerary Ready

Finally, the agent produces a complete travel package containing:

- Transportation details
- Accommodation
- Local travel
- Day-wise itinerary
- Budget breakdown
- Booking confirmations
- Travel reminders
- Personalized recommendations

![Ten-step AI travel agent workflow showing intent understanding, transport research, hotel search, local travel, activities, return journey, budget summary, booking confirmation, and final itinerary.](https://miro.medium.com/v2/1*TGzCuFsLtGCH6ExzQICRGw.png)

_AI Travel Agent solution flow, from understanding the user’s request to preparing the final itinerary._

> **An AI Agent transforms a high-level user goal into a sequence of decisions and actions by combining an LLM with tools, external systems, and context.**

Now that we have seen what an end-to-end AI Agent can accomplish, let’s understand **what an AI Agent actually is** and what makes it different from a traditional LLM application.

## What is an AI Agent?

An **AI Agent** is an intelligent system that receives a **high-level goal** from a user and can autonomously plan, make decisions, and execute a sequence of actions using external **tools, APIs, or knowledge sources**.

Unlike a traditional LLM application that may simply generate a response, an agent can determine **what actions are required to accomplish the user’s goal**, execute those actions, observe the results, and continue with the next step.

For example, in our travel-booking scenario, the user does not need to explicitly tell the system:

1. Search trains.
2. Compare prices.
3. Search hotels.
4. Check local transportation.
5. Plan activities.
6. Calculate the total budget.

Instead, the user can provide a high-level request such as:

> **“Plan a budget-friendly trip from Delhi to Goa.”**

The agent can then determine the sequence of steps required to work toward that goal.

### Agent = LLM + Tools

At a high level, an AI Agent can be viewed as:

```
                AI Agent
                   │
        ┌──────────┴──────────┐
        │                     │
       LLM                  Tools
        │                     │
  Reasoning &             APIs / Search
   Decisions              Databases
                          Calculators
                          External Services
```

The **LLM** provides the reasoning and decision-making capability, while **tools** allow the agent to interact with external systems and perform actions.

For example:

- The LLM can decide that it needs train availability.
- A train API can provide the available trains.
- The LLM can compare the returned options.
- The agent can then decide what information or action is needed next.

The agent can also maintain context throughout these steps so that earlier information can influence later decisions.

![An AI Agent combines an LLM with external tools to reason about a goal and perform actions.](https://miro.medium.com/v2/1*CIYWdtzSWanMGyVDUeWtqw.png)

_An AI Agent combines an LLM with external tools to reason about a goal and perform actions._

### Why Do We Need AI Agents?

A traditional LLM interaction often looks like:

```
User
  ↓
Prompt
  ↓
LLM
  ↓
Response
```

An AI Agent can involve multiple steps:

```
User Goal
    ↓
   Agent
    ↓
Understand Goal
    ↓
Decide Next Action
    ↓
   Tool
    ↓
Observe Result
    ↓
Decide Next Action
    ↓
   Tool
    ↓
   ...
    ↓
Final Result
```

This makes agents particularly useful for **multi-step tasks** where the required actions cannot be known completely in advance.

For our travel example, the agent may need to research transportation first, use those results while planning accommodation, calculate the overall budget, and then wait for the user’s approval before proceeding with bookings.

> **An AI Agent is not just an LLM generating text. It is an LLM-driven system that can decide what to do next and interact with external tools to accomplish a goal.**

Now that we understand what an AI Agent is, let’s look at the **key characteristics that make an agent different from a simple LLM application**.

## Characteristics of an AI Agent

An AI Agent is different from a simple LLM-based application because it can **work toward a goal, decide what actions are needed, use external tools, maintain context, and adapt when circumstances change**.

Let’s understand these characteristics one by one.

### 1. Goal-Driven

An agent is given a **goal or desired outcome**, rather than a detailed list of instructions for every individual step.

For example, instead of telling the agent:

```
1. Search for trains.
2. Compare prices.
3. Search for hotels.
4. Calculate the total cost.
```

we can simply say:

> **“Plan a budget-friendly trip from Delhi to Goa.”**

The agent determines the actions required to work toward that goal.

### 2. Autonomous Planning

An agent can **break a larger problem into smaller tasks** and determine the sequence in which those tasks should be performed.

For our travel agent, the plan might involve:

```
Travel Goal
    ↓
Understand Requirements
    ↓
Research Transportation
    ↓
Find Accommodation
    ↓
Plan Local Travel
    ↓
Plan Activities
    ↓
Calculate Budget
    ↓
Prepare Itinerary
```

The important idea is that the user provides the **goal**, while the agent determines the sequence of tasks needed to accomplish it.

### 3. Tool-Using

Agents can interact with external tools to perform actions or obtain information that an LLM cannot obtain directly.

Examples include:

- APIs — retrieve information from external services
- Search tools — find relevant information
- Calculators — perform calculations
- Databases — retrieve or update stored information
- External services — perform application-specific operations

For example, a travel agent might use a train API to retrieve available trains and a hotel API to find accommodation.

```
Agent
  │
  ├── Train API
  ├── Hotel API
  ├── Maps API
  └── Calculator
```

The agent decides **when and which tool to use** based on the task.

### 4. Context-Aware

An agent can maintain context across multiple steps so that information obtained earlier can influence later decisions.

For example:

```
User: Budget-friendly trip from Delhi to Goa
                    ↓
Agent remembers:
- Origin: Delhi
- Destination: Goa
- Preference: Budget
                    ↓
Uses this information
while searching and planning
```

This allows the agent to use information from previous steps instead of treating every action as an isolated interaction.

### 5. Adaptive

Real-world tasks do not always go according to plan.

An API may fail, information may be unavailable, or the preferred option may no longer exist.

An adaptive agent can **rethink its plan when circumstances change**.

For example:

```
Search Train
     ↓
No suitable train found
     ↓
Reconsider Plan
     ↓
Search Flight
     ↓
Continue Planning
```

Instead of simply stopping when one step fails, the agent can consider another approach based on the available information.

> **An AI Agent combines goal-driven behavior, autonomous planning, tool use, context awareness, and adaptation to handle multi-step tasks.**

Now that we understand the characteristics of an AI Agent, the next question is: **how does an agent actually reason about what to do and when to use a tool?**

This leads us to the **ReAct pattern — Reasoning + Acting**.

## ReAct

**ReAct** is a design pattern used in AI agents that stands for **Reasoning + Acting**.

It allows an LLM to combine **reasoning with external actions**, such as calling tools, APIs, calculators, search systems, or databases, as part of a multi-step workflow.

Instead of trying to produce the final answer in a single step, the agent can determine **what information it needs, choose an appropriate tool, observe the result, and decide what to do next**.

![Diagram illustrating the ReAct pattern where an AI agent alternates between reasoning and taking actions through external tools.](https://miro.medium.com/v2/1*CiMmK4jB7L1YYDpmJIC51w.png)

_ReAct pattern showing an AI agent combining reasoning with tool-based actions._

### Example

Suppose a user asks:

> **“What is the capital of India and what is its population?”**

A ReAct-style agent could follow a process like:

```
Goal:
Find the capital of India and its population.

Reasoning:
I need to find the capital of India.

Action:
search_tool("capital of India")

Observation:
New Delhi

Reasoning:
Now I need information about the population of New Delhi.

Action:
search_tool("population of New Delhi")

Observation:
2.1 million

Final Answer:
New Delhi is the capital of India and has a population of approximately 36 million.
```

The important idea is that the agent **does not need to know everything beforehand**. It can use tools, observe their results, and continue working toward the user’s goal.

### Why Is ReAct Useful?

- Multi-step problems — Useful when a task requires several actions before reaching an answer.
- Tool-augmented tasks — Allows agents to work with web search, APIs, databases, calculators, and other tools.
- Adaptive execution — The agent can use the result of one action to determine what to do next.
- Structured decision-making — Separates the process of deciding what to do from actually performing an action.

> **ReAct combines reasoning and acting so an AI agent can use external tools and iteratively work toward a goal.**

The ReAct approach was introduced in the paper **“ReAct: Synergizing Reasoning and Acting in Language Models”** by Yao et al. (2022).

**Transition:** Now that we understand ReAct, the next step is to see how an AI agent can use **tools** to interact with external systems and perform real-world actions.

## Agent & Agent Executor

In a ReAct-style agent, the **Agent** decides what should happen next, while the **AgentExecutor** manages the execution loop that connects the agent with its tools.

The `AgentExecutor` orchestrates the entire process by repeatedly passing the current inputs and previous results to the agent, executing the action selected by the agent, and feeding the resulting observation back into the next iteration.

![Diagram showing an agent selecting an action, AgentExecutor executing a tool, returning an observation, and repeating the loop until a final answer is produced.](https://miro.medium.com/v2/1*ZuL8MchydAlikLAiogR2bQ.png)

_Agent and AgentExecutor working together in an iterative tool-calling loop._

### How the AgentExecutor Loop Works

The execution follows these steps:

1. Send Inputs and Previous Messages The AgentExecutor provides the user's input along with the previous messages and observations to the agent.
2. Get the Next Action The agent determines what it should do next and produces an action, such as calling a particular tool with specific input.
3. Execute the Tool The AgentExecutor executes the selected tool using the input provided by the agent.
4. Add the Observation The result returned by the tool becomes an observation and is added back to the execution history.
5. Repeat the Loop The updated history is sent back to the agent. The agent can then decide whether another action is required.
6. Return the Final Answer The loop continues until the agent determines that it has enough information and produces a Final Answer.

### Complete Flow

```
User Input
    ↓
Agent
    ↓
Next Action
    ↓
AgentExecutor
    ↓
Execute Tool
    ↓
Observation
    ↓
Updated History
    ↓
Agent
    ↓
Next Action
    ↓
   ...
    ↓
Final Answer
```

> **The Agent decides what to do, while the AgentExecutor manages the loop that executes actions, collects observations, and continues until the final answer is produced.**

This execution loop is what allows an agent to perform **multi-step tasks** instead of simply generating a single response.

## Creating an Agent

Now that we understand how an **Agent** and **AgentExecutor** work together, let’s see how we can create an agent in LangChain.

LangChain provides `create_react_agent()` to create a ReAct-style agent by connecting an **LLM**, a set of **tools**, and a **prompt**.

The basic structure is:

```
agent = create_react_agent(
    llm=llm,
    tools=[search_tool],
    prompt=prompt
)
```

Here:

- **llm** — The language model responsible for reasoning about the task and deciding what action to take.
- **tools** — The external tools available to the agent. In this example, the agent has access to search_tool.
- **prompt** — Defines the instructions and structure that guide the agent's behavior.

![Diagram showing an LLM, tools, and a prompt being combined to create a ReAct agent.](https://miro.medium.com/v2/1*DFIANmpV78xKFLipWx2wAQ.png)

_Creating a ReAct agent by combining an LLM, tools, and a prompt._

### Example

A simple agent can be created by first defining an LLM and a tool, and then passing them to `create_react_agent()`:

```
# Initialize the language model
llm = ...

# Define the tool available to the agent
search_tool = ...

# Define the agent prompt
prompt = ...

# Create the ReAct agent
agent = create_react_agent(
    llm=llm,
    tools=[search_tool],
    prompt=prompt
)
```

![Example diagram showing an LLM, search tool, and prompt being passed to create_react_agent() to create an agent.](https://miro.medium.com/v2/1*PZhSJCKUtFLaAQzBVYg2RA.png)

_Example of creating a ReAct agent with an LLM, search tool, and prompt._

### Understanding the Code

The important part is the relationship between these components:

```
                 ┌─────────────┐
                 │     LLM     │
                 └──────┬──────┘
                        │
                        │
┌─────────────┐         ▼
│    Tools    │ ──→ create_react_agent()
└─────────────┘         ▲
                        │
                 ┌──────┴──────┐
                 │    Prompt   │
                 └─────────────┘
                        │
                        ▼
                   ┌─────────┐
                   │  Agent  │
                   └─────────┘
```

The resulting `agent` contains the logic needed to determine the next action based on the user's request, available tools, and instructions provided by the prompt.

However, **creating the agent does not by itself execute the agent loop**. The agent still needs an execution mechanism to repeatedly call tools and process their observations.

That’s where the **AgentExecutor** we discussed earlier comes into the picture.

> **Creating an agent connects the LLM, available tools, and prompt into a ReAct-style decision-making component. The AgentExecutor then runs that agent through the action–observation loop.**

**Transition:** Now that we know how to create an agent, let’s see how we can connect it to an **AgentExecutor** and actually execute the agent.

## Creating an Agent Executor

After creating the agent, we need a component that can **execute the agent’s decisions and manage the interaction between the agent and its tools**.

LangChain provides `AgentExecutor` for this purpose.

The basic structure is:

```
agent_executor = AgentExecutor(
    agent=agent,
    tools=[search_tool],
    verbose=True
)
```

![Diagram showing an agent and search tool connected to an AgentExecutor that manages the execution process.](https://miro.medium.com/v2/1*-qgqB8J1KbLTX3Y9XSe9Kw.png)

_Connecting an agent and its tools with `AgentExecutor` to execute the agent loop._

### Understanding the Code

Let’s understand each argument.

### 1. `agent=agent`

```
agent=agent
```

This provides the **agent we created in the previous section**.

The agent is responsible for deciding what action should be taken based on the user’s request.

```
User Input
     ↓
   Agent
     ↓
Next Action
```

### 2. `tools=[search_tool]`

```
tools=[search_tool]
```

This provides the tools that the `AgentExecutor` is allowed to execute.

In this example, the agent has access to:

```
search_tool
```

When the agent decides to use the search tool, the `AgentExecutor` handles its execution.

```
Agent
  │
  │ Action: search_tool
  ▼
AgentExecutor
  │
  ▼
search_tool
  │
  ▼
Observation
```

### 3. `verbose=True`

```
verbose=True
```

This enables detailed execution information while the agent is running.

It can be useful for understanding the sequence of actions taken by the agent during development and debugging.

### Complete Setup

Putting the agent and executor together:

```
agent = create_react_agent(
    llm=llm,
    tools=[search_tool],
    prompt=prompt
)

agent_executor = AgentExecutor(
    agent=agent,
    tools=[search_tool],
    verbose=True
)
```

The relationship is:

```
             LLM
              │
              ▼
        ┌───────────┐
        │   Agent   │
        └─────┬─────┘
              │
         Next Action
              │
              ▼
      ┌───────────────┐
      │ AgentExecutor │
      └───────┬───────┘
              │
              ▼
         Search Tool
              │
              ▼
          Observation
              │
              └──────────→ Agent
```

The `AgentExecutor` therefore acts as the **orchestrator** between the agent and the tools.

> **The Agent decides what action to take, while the AgentExecutor executes that action, collects the observation, and feeds it back into the agent loop.**

Creating the executor prepares the agent for actual execution. The next step is to **invoke the AgentExecutor with a user query and observe the complete agent loop in action**.

## Complete Agent Flow

Now that we understand **AI Agents, ReAct, Agents, and AgentExecutor**, let’s put everything together and look at the complete execution flow of an AI Agent.

The **AgentExecutor** manages the complete loop between the user query, the agent, tool execution, observations, and the final response.

At a high level, the flow looks like this:

```sql
User Query
    ↓
AgentExecutor
    ↓
User Query + Agent Scratchpad
    ↓
Agent
    ↓
Agent Response
    ↓
 ┌───────────────┬──────────────────┐
 │               │                  │
Action / Continue                Finish
 │                                  │
 ↓                                  ↓
Agent Action                    Agent Finish
 │                                  │
 ↓                                  ↓
Execute Tool                   Return Final Output
 │
 ↓
Collect Observation
 │
 ↓
Update Scratchpad
 │
 └──────────────→ Agent
                    ↓
               Continue Loop
```

The important part of this flow is that the agent can **continue the loop when another action is required**, or **finish the process when it has enough information to provide a final answer**.

### Step-by-Step Flow

**1. AgentExecutor receives the user query**

The process starts when the user provides a request to the `AgentExecutor`.

For example:

```
"Find the capital of India and tell me its current weather."
```

The `AgentExecutor` passes the user query along with the current **agent scratchpad** to the agent.

**2. The Agent decides what to do**

The agent analyzes the available tools and determines the next action required to accomplish the user’s goal.

For example, it may decide that it needs to search for the capital of India first.

```
Agent Action:
Search for the capital of India
```

**3. The AgentExecutor executes the tool**

The `AgentExecutor` takes the action selected by the agent and executes the corresponding tool.

```
Agent Action
     ↓
Execute Tool
```

The tool performs the requested operation and produces a result.

**4. The observation is collected**

The result returned by the tool becomes an **observation**.

For example:

```
Observation:
The capital of India is New Delhi.
```

This observation is then added to the agent’s scratchpad.

**5. The scratchpad is updated**

The updated information is passed back into the agent loop.

```sql
Execute Tool
     ↓
Collect Observation
     ↓
Update Scratchpad
     ↓
Agent
```

The agent can now use the previous result when deciding what to do next.

**6. The Agent decides whether to continue or finish**

At this point, the agent has two possible paths.

### Action / Continue

If more work is required, the agent produces another action.

For example:

```
Agent Action:
Search for the current weather in New Delhi.
```

The `AgentExecutor` executes the tool again, collects the observation, updates the scratchpad, and sends the updated information back to the agent.

This creates the **agent loop**:

```
Agent
  ↓
Action
  ↓
Tool
  ↓
Observation
  ↓
Scratchpad
  ↓
Agent
  ↓
...
```

### Finish / Final Answer

If the agent has enough information to answer the user’s request, it finishes the process.

```
Agent Finish
     ↓
Return Final Output
```

The final response is then returned to the user.

### Complete AgentExecutor Loop

The complete process can therefore be understood as:

```sql
User Query
    ↓
AgentExecutor
    ↓
Agent
    ↓
Decide Next Action
    ↓
Execute Tool
    ↓
Collect Observation
    ↓
Update Scratchpad
    ↓
Agent
    ↓
Decide:
 ┌───────────────┴───────────────┐
 │                               │
Continue                       Finish
 │                               │
 └──────→ Execute Tool           ↓
                              Final Answer
```

The key idea is that **AgentExecutor does not simply execute one tool call**. It manages the repeated **action → observation → update → action** cycle until the agent decides that the task is complete.

> **The Agent decides what to do next, while the AgentExecutor manages the complete action–observation loop until a final answer can be returned.**

### Flow Chart

The complete flow can be visualized as follows:

![Flow chart showing AgentExecutor receiving a user query, passing the query and agent scratchpad to the agent, choosing between continuing with a tool action or finishing with a final answer, and looping through tool execution, observation collection, and scratchpad updates.](https://miro.medium.com/v2/1*wCbM7buz39TtwLfVDMmxdA.png)

_Complete execution flow of an AI Agent managed by AgentExecutor, showing the action–observation loop and final response path._

Now that we understand the complete flow, let’s look at how these concepts come together in an **actual AI Agent implementation**.

## Agent Example

Now that we understand how the **AgentExecutor** manages the action–observation loop, let’s look at a simple example of how an agent can use a tool to answer a question.

In this example, the user asks:

> “What is the capital of India and what is its population?”

The agent has access to a `search_tool` that can query a search API for general knowledge questions.

### Agent Prompt

The agent is instructed to follow a ReAct-style interaction format:

```
Question: the input question you must answer

Thought: decide what needs to be done

Action: the tool to use

Action Input: the input provided to the tool

Observation: the result returned by the tool

...

Thought: determine whether enough information is available

Final Answer: the answer to the original question
```

The **Thought → Action → Action Input → Observation** cycle can repeat multiple times if the agent needs additional information before producing the final answer.

### Understanding the Example

The process can be understood step by step:

**1. User provides the question**

```
What is the capital of India and what is its population?
```

The `AgentExecutor` passes this request to the agent.

**2. Agent determines the required action**

The agent recognizes that it needs external information and selects the available `search_tool`.

```
Action: search_tool
Action Input: capital of India and population
```

**3. The tool is executed**

The `AgentExecutor` executes the selected search tool with the generated input.

The search tool returns information that becomes the **observation**.

```
Observation:
New Delhi is the capital of India.
[Population information returned by the search]
```

**4. Agent evaluates the observation**

The returned information is added to the agent’s context through the agent scratchpad.

If more information is required, the agent can request another tool action.

**5. Agent finishes**

Once the required information has been collected, the agent produces a final answer based on the available observations.

```
Final Answer:
New Delhi is the capital of India, and its population is approximately
[population value from the retrieved information].
```

The exact population value can vary depending on the source and date of the retrieved information, so it should come from the search result rather than being hard-coded into the example.

### How the Example Fits into the Agent Loop

The complete interaction can be represented as:

```sql
User Question
      ↓
AgentExecutor
      ↓
Agent
      ↓
Select search_tool
      ↓
Execute search_tool
      ↓
Observation
      ↓
Update Agent Scratchpad
      ↓
Agent
      ↓
Enough information?
   ↙          ↘
 No            Yes
 ↓              ↓
Another       Final Answer
Action
```

The important point is that the **agent chooses the action**, while the **AgentExecutor handles execution and feeds the result back into the loop**.

> **An AI Agent becomes useful for multi-step tasks because it can select tools, observe their results, and continue the process until it has enough information to produce a final response.**

### Image

**Agent Example**

![ReAct-style agent prompt showing a user question about the capital and population of France, the available search tool, the Thought, Action, Action Input, Observation sequence, and the final answer.](https://miro.medium.com/v2/1*FI8S8pY-AoYR7_vPYURXjg.png)

_ReAct-style agent example showing how an agent uses a search tool to answer a user question._

## **Building an End-to-End AI Agent**

Now that we have seen how an AI Agent works conceptually, let’s build the complete agent from the project.

In this example, the agent has access to **two tools**:

- DuckDuckGoSearchRun — searches for general information.
- get_weather_data — fetches current weather information for a city.

The agent will receive the following request:

> **“Find the capital of India, then find its current weather condition.”**

This is a useful example because the agent needs to perform **multiple steps**: first discover the capital, and then use that information to obtain the weather.

### Complete Code Example

The following implementation follows the project source: it creates the search tool and weather tool, initializes the LLM, pulls the ReAct prompt, creates the agent, wraps it in `AgentExecutor`, and invokes the agent.

```python
# If using ChatOpenAI
# from langchain_openai import ChatOpenAI

from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_core.tools import tool
import requests

from langchain_community.tools import DuckDuckGoSearchRun
from langchain.agents import create_react_agent, AgentExecutor
from langchain import hub

# Search Tool
search_tool = DuckDuckGoSearchRun()

# Step 1: Creating Weather Tool
@tool
def get_weather_data(city: str) -> str:
    """
    This function fetches the current weather data for a given city.
    """
    url = (
        f"https://api.weatherstack.com/current"
        f"?access_key=<YOUR_WEATHERSTACK_API_KEY>&query={city}"
    )

    response = requests.get(url)

    return response.json()

# Initialize LLM

# If using ChatOpenAI
# llm = ChatOpenAI()

# If using ChatGoogleGenerativeAI
llm = ChatGoogleGenerativeAI()

# Step 2: Pull the ReAct prompt from LangChain Hub
prompt = hub.pull("hwchase17/react")

# Step 3: Create the ReAct agent
agent = create_react_agent(
    llm=llm,
    tools=[search_tool, get_weather_data],
    prompt=prompt
)

# Step 4: Wrap the agent with AgentExecutor
agent_executor = AgentExecutor(
    agent=agent,
    tools=[search_tool, get_weather_data],
    verbose=True
)

# Step 5: Invoke the Agent
response = agent_executor.invoke(
    {
        "input": (
            "Find the capital of India, "
            "then find its current weather condition"
        )
    }
)

print(response)
print(response["output"])
```

> **Note:** The project source contains a Weatherstack API key directly in the URL. For a published article or real application, use an environment variable such as `WEATHERSTACK_API_KEY` instead of exposing the key in source code. The code above uses a placeholder for that value.

### Understanding the Code

Let’s understand the implementation step by step.

**1. Import the Required Components**

```python
# If using ChatOpenAI
# from langchain_openai import ChatOpenAI

from langchain_google_genai import ChatGoogleGenerativeAI
from langchain_core.tools import tool
import requests

from langchain_community.tools import DuckDuckGoSearchRun
from langchain.agents import create_react_agent, AgentExecutor
from langchain import hub
```

These imports provide the main components required to build the agent:

- **ChatGoogleGenerativeAI** — provides the LLM used by the agent.
- **tool** — converts the Python weather function into a LangChain tool.
- **requests** — sends the HTTP request to the weather API.
- **DuckDuckGoSearchRun** — provides the search tool.
- **create_react_agent** — creates the ReAct agent.
- **AgentExecutor** — manages the agent execution loop.
- **hub** — allows us to retrieve the ReAct prompt from LangChain Hub.

**2. Create the Search Tool**

```
search_tool = DuckDuckGoSearchRun()
```

Here we create a search tool using `DuckDuckGoSearchRun`.

The agent can use this tool when it needs external information.

For our example, the agent can use it to determine the capital of India.

**3. Create the Weather Tool**

```python
@tool
def get_weather_data(city: str) -> str:
    """
    This function fetches the current weather data for a given city.
    """
    url = (
        f"https://api.weatherstack.com/current"
        f"?access_key=<YOUR_WEATHERSTACK_API_KEY>&query={city}"
    )

    response = requests.get(url)

    return response.json()
```

The `@tool` decorator converts the Python function into a LangChain tool.

The tool accepts one argument:

```
city
```

The function then sends that city to the Weatherstack API and returns the API response.

This means the agent now has another capability:

```
get_weather_data(city)
```

The original project defines this weather function using `@tool`, sends a request with `requests.get()`, and returns the JSON response from the API.

**4. Initialize the LLM**

```
llm = ChatGoogleGenerativeAI()
```

The LLM acts as the **decision-making component** of the agent.

It determines:

- which tool should be used,
- what input should be provided to the tool,
- whether another action is required,
- and when the task is complete.

The project also includes a commented `ChatOpenAI` alternative.

**5. Pull the ReAct Prompt**

```
prompt = hub.pull("hwchase17/react")
```

Instead of writing the entire ReAct prompt manually, the project retrieves the standard ReAct prompt from **LangChain Hub**.

This prompt provides the structure that allows the agent to work with the available tools and follow the ReAct-style workflow.

**6. Create the ReAct Agent**

```
agent = create_react_agent(
    llm=llm,
    tools=[search_tool, get_weather_data],
    prompt=prompt
)
```

Here we connect three important components:

```
LLM
 +
Tools
 +
ReAct Prompt
 =
Agent
```

The agent receives:

- **llm=llm** — the model used for decision-making.
- **tools=[...]** — the tools available to the agent.
- **prompt=prompt** — the ReAct instructions.

The project passes both the search tool and weather tool to `create_react_agent`.

**7. Create the AgentExecutor**

```
agent_executor = AgentExecutor(
    agent=agent,
    tools=[search_tool, get_weather_data],
    verbose=True
)
```

The `AgentExecutor` connects the agent with the execution loop.

It receives:

- **agent=agent** — the ReAct agent.
- **tools=[...]** — the tools that can actually be executed.
- **verbose=True** — enables detailed execution information in the console.

The `AgentExecutor` is responsible for repeatedly executing the agent's selected actions and feeding the resulting observations back into the process.

**8. Invoke the Agent**

```
response = agent_executor.invoke(
    {
        "input": (
            "Find the capital of India, "
            "then find its current weather condition"
        )
    }
)
```

This starts the complete agent workflow.

The important part is that we don’t explicitly tell the program:

```
First call search_tool
Then call get_weather_data
```

Instead, we give the agent a **high-level goal**.

The agent determines the sequence of actions required to complete that goal.

**9. Print the Response**

```python
print(response)
print(response["output"])
```

The first statement prints the complete response object, while the second extracts the final generated answer from the `"output"` field.

### Output

Because the search and weather information are retrieved dynamically, the exact output can vary.

With:

```
Find the capital of India, then find its current weather condition
```

the agent’s execution follows the general pattern:

```
User Query
    ↓
AgentExecutor
    ↓
Agent
    ↓
Search Tool
    ↓
Observation
    ↓
Agent
    ↓
Weather Tool
    ↓
Weather Observation
    ↓
Agent
    ↓
Final Answer
```

With `verbose=True`, the console can also display intermediate agent execution information.

The final `response["output"]` contains the agent's final natural-language answer.

### Complete Code Execution

Now let’s follow what happens when the code actually runs.

**Step 1: User Sends the Query**

The application invokes:

```
Find the capital of India,
then find its current weather condition
```

The `AgentExecutor` passes this request to the ReAct agent.

**Step 2: Agent Selects the Search Tool**

The agent identifies that it first needs to determine the capital of India.

Conceptually:

```
Agent
  ↓
Action: search_tool
  ↓
Input: capital of India
```

The `AgentExecutor` executes `search_tool`.

**Step 3: Search Tool Returns an Observation**

The search tool returns information about the capital.

The result becomes an observation available to the agent.

```
Observation
    ↓
Bhopal
```

The agent now has the information needed for the next step.

**Step 4: Agent Selects the Weather Tool**

The original request also asks for the current weather.

The agent can now use the information it obtained from the first tool:

```
Agent
  ↓
Action: get_weather_data
  ↓
Input: Bhopal
```

The `AgentExecutor` executes the weather tool.

**Step 5: Weather Tool Returns the Result**

The weather tool calls the Weatherstack API and returns the weather information for the city.

```
get_weather_data("Bhopal")
          ↓
Weather API
          ↓
Current Weather Data
```

The returned information becomes another observation for the agent.

**Step 6: Agent Decides to Finish**

The agent now has information from both tools:

```
Search Result
     +
Weather Result
     ↓
Agent
     ↓
Final Answer
```

Since the original request has been completed, the agent finishes the execution loop.

**Step 7: Final Response Is Returned**

Finally:

```python
print(response["output"])
```

prints the final answer generated by the agent.

So the complete execution can be summarized as:

```
User Query
     ↓
AgentExecutor
     ↓
ReAct Agent
     ↓
Search Tool
     ↓
Observation
     ↓
ReAct Agent
     ↓
Weather Tool
     ↓
Observation
     ↓
ReAct Agent
     ↓
Final Answer
```

> **The important difference between a normal tool-calling workflow and an agent workflow is that the agent can decide which tool to use next based on the results it has already observed.**

## Key Takeaways

- AI Agents are goal-driven systems that use an LLM to decide what actions are required to accomplish a task.
- ReAct combines reasoning and acting, allowing an agent to select tools, observe their results, and continue the process when additional actions are required.
- AgentExecutor manages the execution loop between the agent, tools, observations, and the final response.
- Tools extend an agent’s capabilities beyond the LLM’s built-in knowledge. In our example, the agent uses a search tool and a custom weather tool.
- Agents can perform multi-step tasks by using the result of one tool as information for a subsequent action.
- Custom tools can be created with **@tool**, allowing Python functions such as get_weather_data() to become available to the agent.
- The agent decides what to do next, while the AgentExecutor executes the selected action, collects the observation, and feeds it back into the agent loop.
- The complete agent workflow can be summarized as:

```sql
User Query
    ↓
AgentExecutor
    ↓
Agent
    ↓
Select Tool
    ↓
Execute Tool
    ↓
Observation
    ↓
Update Context
    ↓
Agent
    ↓
Continue or Finish
    ↓
Final Answer
```

> **An AI Agent combines an LLM, tools, and an execution loop to solve multi-step tasks by deciding what action to take, observing the result, and continuing until the goal is completed.**

## Conclusion

In this part, we explored how to build an **AI Agent in LangChain** and how an agent can use tools to solve multi-step tasks.

We started by understanding what makes an AI Agent different from a traditional LLM application. Instead of simply generating a response, an agent can **decide what action to take, use available tools, observe their results, and continue the process until the task is completed**.

We then explored **ReAct**, which provides the action–observation workflow used by the agent. We also learned the roles of the **Agent** and **AgentExecutor**:

- The Agent decides what action should be taken next.
- The AgentExecutor manages the execution loop.
- Tools allow the agent to interact with external systems and obtain additional information.
- Observations provide the results of those tool executions back to the agent.
- The scratchpad maintains the information needed as the agent continues through the task.

Finally, we built an end-to-end example where the agent used a **search tool** to find the capital of India and then used a **custom weather tool** to retrieve its current weather information.

The overall architecture can be summarized as:

```sql
User Goal
    ↓
AI Agent
    ↓
Select Action
    ↓
Execute Tool
    ↓
Observe Result
    ↓
Continue / Finish
    ↓
Final Answer
```

> **AI Agents extend LLM applications from generating responses to taking actions, using tools, and completing multi-step tasks.**

With this, we have reached the end of this LangChain series — from understanding **Generative AI and LangChain fundamentals** to building **RAG systems, working with tools and tool calling, and finally creating AI Agents**.

### What’s Next?

With this, we have reached the end of the **LangChain** series. Throughout this series, we explored the foundations of LangChain and gradually moved toward building **RAG systems, working with tools and tool calling, and creating AI Agents**.

But building an AI Agent is only one part of the larger **Agentic AI** ecosystem.

The next step is to understand how we can build more structured, controllable, and stateful agentic systems using **LangGraph**.

In the next series, **Agentic AI using LangGraph**, we will move from individual agent concepts to building complete agentic workflows with LangGraph.

The curriculum is divided into six major stages:

- Foundations of Agentic AI — Understand the core concepts and foundations behind Agentic AI systems.
- LangGraph Fundamentals — Learn the fundamental concepts and building blocks of LangGraph.
- Advanced LangGraph — Explore more advanced LangGraph concepts and workflows.
- AI Agents — Build AI Agents using LangGraph.
- Agentic RAG — Extend RAG systems with agentic workflows and decision-making.
- Productionization — Learn how to take agentic systems toward production-ready applications.

We will start with the **Foundations of Agentic AI**, build our understanding step by step, and eventually progress toward **productionizing agentic systems**.

> **The LangChain series introduced the building blocks. The next series will use LangGraph to connect those building blocks into structured Agentic AI systems.**

**_Next Series:_**_Agentic AI using LangGraph_

> **Series:** Generative AI using LangChain — Part 18 of 18

## Connect with me

**_Connect with me on_**[**_LinkedIn_**](https://www.linkedin.com/in/shubhamnagar234/)**_,_**[**_GitHub_**](https://github.com/shubhamnagar234)**_,_**[**_X (Twitter)_**](https://x.com/nagarshubham234)**_, or explore my_**[**_Portfolio_**](https://shubhamnagar234.vercel.app/)**_._**
