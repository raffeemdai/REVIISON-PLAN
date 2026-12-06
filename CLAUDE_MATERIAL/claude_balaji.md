<img width="1108" height="632" alt="image" src="https://github.com/user-attachments/assets/bc26987f-a69f-4eb2-a6f8-47149c794892" />
<img width="1058" height="568" alt="image" src="https://github.com/user-attachments/assets/ba9dd025-b721-481c-9e0d-58cc87cdafa9" />

<img width="1408" height="768" alt="image" src="https://github.com/user-attachments/assets/6e239ef2-e9e3-4f50-bdbc-589e506313aa" />
<img width="1448" height="720" alt="image" src="https://github.com/user-attachments/assets/dfc13b06-4493-48bc-857a-c2e088f7643a" />
<img width="1467" height="631" alt="image" src="https://github.com/user-attachments/assets/2f1c4cba-82ad-4d3b-a6b8-f4ac23b5bc36" />
<img width="1390" height="553" alt="image" src="https://github.com/user-attachments/assets/b512fdf0-457e-4329-93cf-6bbd58f330f8" />
<img width="1521" height="704" alt="image" src="https://github.com/user-attachments/assets/8bad7791-2218-4c73-a573-d49faca1a15d" />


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
