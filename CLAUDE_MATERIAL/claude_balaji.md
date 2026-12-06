<img width="1108" height="632" alt="image" src="https://github.com/user-attachments/assets/bc26987f-a69f-4eb2-a6f8-47149c794892" />
<img width="1058" height="568" alt="image" src="https://github.com/user-attachments/assets/ba9dd025-b721-481c-9e0d-58cc87cdafa9" />

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/6e239ef2-e9e3-4f50-bdbc-589e506313aa" />
<img width="1448" height="720" alt="image" src="https://github.com/user-attachments/assets/dfc13b06-4493-48bc-857a-c2e088f7643a" />
<img width="1467" height="631" alt="image" src="https://github.com/user-attachments/assets/2f1c4cba-82ad-4d3b-a6b8-f4ac23b5bc36" />
<img width="1390" height="553" alt="image" src="https://github.com/user-attachments/assets/b512fdf0-457e-4329-93cf-6bbd58f330f8" />
<img width="1521" height="704" alt="image" src="https://github.com/user-attachments/assets/8bad7791-2218-4c73-a573-d49faca1a15d" />
<img width="1456" height="731" alt="image" src="https://github.com/user-attachments/assets/48efecf8-0bc5-4f55-aef6-576cf5f9a0bd" />


# Claude Code – Understanding CLAUDE.md Files and Their Scope

Claude Code uses `CLAUDE.md` files to understand instructions and guidelines before working on your code.

Think of these files as **instruction manuals for Claude**. They tell Claude how to work, which coding standards to follow, and what rules to remember.

Different `CLAUDE.md` files have different scopes depending on where you create them.

## 🎯 1. Types of CLAUDE.md Files

| File | Scope | What should you put here? |
|---|---|---|
| `~/.claude/CLAUDE.md` | Personal – All projects | 🟣 Your common working preferences across all projects |
| `./CLAUDE.md` | Project team | 🟠 Project architecture, coding standards, commands, and shared rules |
| `./CLAUDE.local.md` | Personal – Current project | 🟢 Personal workflow, local file paths, and temporary notes |
| Nested `CLAUDE.md` | Specific subdirectory | 🔵 Instructions for a particular package, module, or specialized area |

## 🟣 2. Global Personal Instructions

### `~/.claude/CLAUDE.md`

<Badge>Personal – All Projects</Badge>

**Purpose:** Applies to all your projects.

This file contains your personal preferences that you want Claude to follow everywhere.

**Examples:**
- 🟣 Always explain code in simple English.
- 🟣 Prefer Python for AI/ML application development.
- 🟣 Write clean, reusable, production-ready code.
- 🟣 Explain the purpose of functions and important code blocks.
- 🟣 Follow proper error handling and logging practices.

<text>🟣 **Remember:** These are your personal preferences, not project-specific instructions.</text>

## 🟠 3. Project-Level Instructions

### `./CLAUDE.md`

**Purpose:** Applies to the current project and is suitable for instructions shared with your team.

This file tells Claude how the project is designed and how developers should work within it.

**Examples:**
- 🟠 Project architecture and folder structure.
- 🟠 Technologies used (Python, FastAPI, LangChain, LangGraph, etc.).
- 🟠 How to install dependencies and run the application.
- 🟠 Coding conventions and naming standards.
- 🟠 Testing commands and deployment instructions.
- 🟠 Security rules and shared project guardrails.

<text>🟠 **Remember:** This file should contain instructions that every developer working on the project can follow.</text>

## 🟢 4. Personal Project Instructions

### `./CLAUDE.local.md`

**Purpose:** Applies only to your current project, but contains your personal instructions.

Use this file for information that is useful to you but should not be shared with the entire team.

**Examples:**
- 🟢 Your local project directory paths.
- 🟢 Personal development workflow.
- 🟢 Temporary debugging notes.
- 🟢 Your local environment-specific instructions.

<text>🟢 **Remember:** Keep personal or machine-specific information here instead of putting it in the shared project instructions.</text>

## 🔵 5. Nested CLAUDE.md – Subdirectory-Level Instructions

**Purpose:** Applies to a specific subdirectory or specialized area of your project.

Useful when your project contains multiple modules, packages, or components that need different instructions.

**Example project structure:**

```text
my-ai-project/
│
├── CLAUDE.md
│
├── backend/
│   ├── CLAUDE.md
│   ├── main.py
│   └── api/
│
├── rag/
│   ├── CLAUDE.md
│   ├── retriever.py
│   └── embeddings.py
│
└── frontend/
    ├── CLAUDE.md
    └── app.py
```

**How to organize instructions:**

- 🟠 Root `CLAUDE.md`: Overall project architecture and common coding standards.
- 🔵 `backend/CLAUDE.md`: Backend API development instructions.
- 🔵 `rag/CLAUDE.md`: RAG-specific instructions, retrieval strategies, and embedding conventions.
- 🔵 `frontend/CLAUDE.md`: Frontend development instructions.

<text>🔵 **Remember:** Nested instructions help Claude understand the rules for a particular part of your application.</text>

## 🚀 6. Real-Time AI Project Example

Suppose you are developing an enterprise RAG application using Python, FastAPI, LangChain, and a vector database.

You can organize your instructions like this:

| File | Example instructions |
|---|---|
| 🟣 Global `CLAUDE.md` | Explain code simply and follow production coding practices |
| 🟠 Project `CLAUDE.md` | Define RAG architecture, technologies, coding standards, and project commands |
| 🟢 Project `CLAUDE.local.md` | Store your local development paths and personal debugging notes |
| 🔵 `rag/CLAUDE.md` | Define chunking, embeddings, retrieval, reranking, and RAG evaluation conventions |

## 🧠 7. Easy Way to Remember

- 🟣 **Global** = My preferences everywhere.
- 🟠 **Project** = Rules for the entire team.
- 🟢 **Local** = My personal project settings.
- 🔵 **Nested** = Rules for a specific module.

## 🎤 8. Interview Answer

"Claude Code supports instruction files at different levels. I use the global CLAUDE.md for my personal coding preferences across projects, the root CLAUDE.md for shared project architecture and coding standards, CLAUDE.local.md for my personal project-specific settings, and nested CLAUDE.md files for specialized instructions within individual modules.

This helps Claude understand the correct context and follow the right development guidelines."

---

## ⚠️ Important Points

- 🔴 Keep instructions organized according to their scope.
- 🔴 Avoid repeating the same instructions in multiple files unnecessarily.
- 🔴 Keep personal settings separate from shared team instructions.
- 🟢 Use nested files when individual modules need specialized guidance.

**Key takeaway:** Organize CLAUDE.md files by scope so Claude receives the right instructions for the right project or module.


# Claude Code – Skills, Hooks, and MCPs

## 🎯 1. What Are Skills? (The Recipe Analogy)

**Simple definition:**

Skills are reusable, step-by-step instructions that teach Claude how to perform a particular task consistently.

Think of an LLM as the **brain** of an AI agent. It can understand questions, reason, and make decisions.

But to perform tasks in a consistent way, it needs instructions and tools.

- 🧠 **LLM (Brain):** Thinks, understands, and makes decisions.
- 🟢 **Skills (Recipe):** Tell the agent how to perform a particular workflow.
- 🟠 **Hooks (Guardrails):** Automatically enforce rules and restrictions.
- 🔵 **MCP (Connections):** Connect the agent to external tools and services.

### 🍳 The Recipe Analogy

Imagine your grandmother has a special recipe for making a dish.

She gives your mother the exact instructions:

1. Which ingredients to use.
2. How much quantity to add.
3. Which steps to follow.
4. How long to cook.
5. When the dish is ready.

If your mother follows the same recipe every time, she can produce a consistent result.

**Skills work in the same way.**

Instead of asking Claude to figure out everything by itself, you provide a documented recipe containing exact steps, rules, and expected results.

<text color="success" weight="semibold">Key idea: Skills reduce guessing and help Claude follow a repeatable workflow.</text>

### 💡 Real-Time Examples

You can create skills for repetitive development tasks:

- `/frontend-design` – Follow your standard frontend design workflow.
- `/ppt-maker` – Create presentations using your preferred structure.
- `/init` – Initialize a project using predefined instructions.

Instead of explaining the complete process every time, you can reuse the skill.

---

## 📁 2. Skills Directory and File Structure

You can create your own skills inside your Claude Code project.

### Example folder structure

```text
my-ai-project/
│
└── .claude/
    │
    └── skills/
        │
        ├── frontend-design/
        │   ├── SKILL.md
        │   └── references/
        │       ├── design-guide.md
        │       └── sample-output.md
        │
        ├── ppt-maker/
        │   ├── SKILL.md
        │   └── references/
        │       └── presentation-template.md
        │
        └── rag-development/
            └── SKILL.md
```

### 🔹 What does each file do?

**1. `.claude/skills/`**

- Main directory where you organize your project skills.
- Each skill gets its own folder.
- You can create multiple skills for different workflows.

**2. `SKILL.md`**

- Main instruction file for the skill.
- Contains the workflow and step-by-step instructions.
- Explains what Claude should do and how it should do it.

**3. `references/` (Optional)**

- Stores additional reference documents.
- Can contain sample outputs, templates, coding standards, and reference scripts.
- Helps Claude understand the expected output.

### 📝 Mandatory Skill Metadata

A skill definition includes two important fields:

- 🟠 **name:** Name of the skill.
- 🟠 **description:** Explains what the skill does and when Claude should use it.

Example:

```yaml
---
name: frontend-design
description: Create responsive frontend pages using reusable components and consistent design standards.
---

# Frontend Design Skill

## Instructions

1. Understand the user's requirements.
2. Review the existing project structure.
3. Follow the project's design conventions.
4. Build reusable components.
5. Make the page responsive.
6. Test the implementation.
7. Report the completed changes.
```

<text color="success" weight="semibold">Remember: The name identifies the skill, while the description helps Claude understand when the skill is relevant.</text>

### 🌍 Global vs Project-Level Skills

You can organize skills in two locations:

| Location | Scope | Purpose |
|---|---|---|
| `.claude/skills/` | Current project | Skills designed for a particular project |
| `~/.claude/skills/` | All projects | Personal skills that can be reused across projects |

**Example:**

- Project skill: A RAG development workflow specific to your enterprise RAG application.
- Global skill: A Python code review workflow that you want to reuse in every project.

---

## 🧠 3. How Claude Code Loads Skills and Saves Tokens

One important concept is that Claude Code does not need to load the complete content of every skill into its context at startup.

### How does it work?

**Step 1 – Skill Discovery**

Claude Code discovers the available skills and their descriptions.

**Step 2 – Description Reading**

It uses the skill name and description to understand what each skill is designed to do.

**Step 3 – User Prompt**

You give Claude a request.

Example:

"Create a responsive frontend dashboard for my RAG application."

**Step 4 – Skill Selection**

Claude checks whether an available skill is relevant to the request.

**Step 5 – Skill Loading**

When a relevant skill is selected, Claude loads its detailed instructions.

**Step 6 – Workflow Execution**

Claude follows the instructions and performs the task.

### 🔄 Simple Workflow Diagram

```text
       Available Skills
              |
              v
     Read Skill Descriptions
              |
              v
       User Gives Prompt
              |
              v
    Is a Skill Relevant?
              |
              v
      Select Relevant Skill
              |
              v
       Load SKILL.md
              |
              v
     Follow Instructions
              |
              v
        Execute Task
```

### 💡 Why is this useful?

- 🟢 Avoids loading every complete skill unnecessarily.
- 🟢 Helps manage context and token usage.
- 🟢 Loads detailed instructions when they are needed.
- 🟢 Makes workflows reusable across different tasks.

**Remember:** Skill descriptions help Claude identify relevant skills. The detailed instructions are loaded when the skill is used.

---

## ⚖️ 4. Difference Between Prompts, Skills, Hooks, and MCPs

This is an important interview topic.

All four concepts help an AI agent perform tasks, but they have different responsibilities.

### A. Prompt – What do you want Claude to do?

A prompt is the instruction or request you give to Claude.

**Example:**

"Build a login page using React and Tailwind CSS."

Claude understands your request and generates the implementation.

**Problem:** If you have many requirements, you may need to explain the same instructions repeatedly.

### B. Skills – How should Claude perform the task?

Skills provide reusable, detailed instructions for completing a workflow.

**Example:**

A frontend skill can instruct Claude to:

1. Review the existing project.
2. Understand the design requirements.
3. Use reusable React components.
4. Follow coding standards.
5. Implement responsive layouts.
6. Run tests.
7. Review the final implementation.

**Purpose:** Make repetitive tasks consistent and structured.

### C. Hooks – When should an automatic action happen?

Hooks are automated actions triggered by specific events during Claude Code's execution.

They help enforce rules and automate checks.

**Examples:**

- 🔴 Block modifications to protected `.env` files.
- 🟠 Run formatting checks after file changes.
- 🟢 Execute tests after code modifications.
- 🔵 Log specific file-editing activities.

**Purpose:** Automate guardrails and actions without relying only on Claude to remember instructions.

### D. MCP – How can Claude connect to external systems?

MCP stands for **Model Context Protocol**.

It provides a standardized way for AI applications to connect to external tools and data sources.

**Examples:**

- 🔵 Database – Read or query database information.
- 🔵 Slack – Access messages and channels.
- 🔵 Gmail – Work with emails.
- 🔵 Google Calendar – Access calendar information.

**Purpose:** Give the agent access to external tools, services, and data.

---

## 📊 5. Prompts vs Skills vs Hooks vs MCPs – Comparison

| Concept | Main responsibility | Simple explanation |
|---|---|---|
| Prompt | Request | What should Claude do? |
| Skills | Workflow | How should Claude do it? |
| Hooks | Automation | When should an automatic action happen? |
| MCP | Connectivity | Which external tools can Claude access? |

### 🧠 Easy Memory Trick

- 🟣 **Prompt = Ask**
- 🟢 **Skill = Follow a recipe**
- 🔴 **Hook = Enforce a rule**
- 🔵 **MCP = Connect to a tool**

---

## 🚀 6. Real-Time Enterprise RAG Project Example

Suppose you are building an enterprise RAG application using:

- Python
- FastAPI
- LangChain
- Vector Database
- LLM

You can use all four concepts together.

| Concept | Example in RAG application |
|---|---|
| Prompt | "Build a document ingestion pipeline." |
| Skill | Follow the predefined workflow for document loading, chunking, embedding, and indexing. |
| Hook | Run Python formatting and tests after code changes. |
| MCP | Connect to a database or external document management system. |

### How they work together

1. **Prompt:** You ask Claude to build a document ingestion pipeline.
2. **Skill:** Claude follows your predefined RAG development workflow.
3. **MCP:** Claude accesses the required external systems and tools.
4. **Hooks:** Automated checks run when configured events occur.

**Result:** You get a more structured development workflow with reusable instructions, external integrations, and automated checks.

---

## 🎤 7. Interview Answer

"Skills in Claude Code are reusable instructions that define how an AI agent should perform a particular task.

I think of skills as recipes. Just like a cooking recipe contains ingredients and step-by-step instructions, a skill contains detailed instructions, rules, and expected outputs for a repetitive development workflow.

For example, I can create a RAG development skill that guides Claude through document loading, chunking, embedding generation, vector database indexing, and retrieval implementation.

The main advantage is that I don't need to explain the complete workflow every time. Claude can reuse the predefined instructions.

Skills are different from hooks and MCPs. Skills define workflows, hooks automate actions and enforce guardrails, and MCP connects Claude to external tools and services."

---

## 🔴 8. Important Interview Points – Quick Revision

- 🟢 Skills are reusable workflow instructions.
- 🟢 The recipe analogy explains why skills improve consistency.
- 🟢 `SKILL.md` contains the main skill instructions.
- 🟢 `name` and `description` are required metadata fields.
- 🟢 `references/` is optional and stores supporting materials.
- 🟢 Project skills live under `.claude/skills/`.
- 🟢 Personal global skills live under `~/.claude/skills/`.
- 🟢 Skill descriptions help Claude identify relevant skills.
- 🔴 Skills do not replace prompts; they complement them.
- 🔴 Hooks and MCPs have different responsibilities.

### Final Memory Trick

**Prompt asks → Skill guides → MCP connects → Hook enforces.**

This is the easiest way to remember the four concepts during a GenAI or Agentic AI interview.
