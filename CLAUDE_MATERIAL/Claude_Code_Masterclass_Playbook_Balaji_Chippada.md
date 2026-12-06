## Claude Code Masterclass

STEP-BY-STEP COMPANION

# Playbook

### YOUR INSTRUCTOR

### Balaji Chippada

9+ years in AI/ML | Production Agentic AI Engineer | 30K+ on YouTube

> I show the agent working first, then explain the mental model \- LLM,
> workflow, and agent. Numbers and artefacts beat adjectives.

I build production-scale agentic applications and teach engineers what matters after systems leave the demo stage: context, reliable workflows, guardrails, evaluation, and deployment.

I have mentored 5,000+ students and working professionals, helping them move from AI concepts to practical systems they can build, review, and ship.

```text
9+ 30K+ 5,000+
```

> Years in AI/ML Subscribers Mentored

### CONNECT + KEEP LEARNING

### LINKEDIN YOUTUBE GITHUB

### COURSES + ROADMAP

> Scan or click to explore the full curriculum and
> enquire about the production Agentic AI
> course.

> balajichippada.com/courses

<img src="images/page-001-image-01.png" alt="Page 1 image" width="385" />

### WELCOME

### How to use this playbook

You do not need to memorize Claude Code. Complete the steps in order, then return to the templates and checklists as reference.

### 02 DO 03

01

### READ

Start with the mental models. Copy the prompts and They explain why Claude asks

complete each checkpoint in a

for access, reads files, calls

disposable practice folder

### ADAPT

Turn repeated work into a skill, add hooks for enforcement, and connect external services only

before using a real project. when needed.

tools, and verifies work.

### WHAT YOU WILL BE ABLE TO DO

Install Claude and use Claude Code from VS Code or a terminal.

Choose a safe permission mode and keep a human in the loop for risky actions.

Create a concise CLAUDE.md that gives every session reliable project context.

Build reusable skills for workflows you perform repeatedly.

Use hooks for deterministic checks and MCP for external tools and services.

Manage context, troubleshoot common problems, and develop a repeatable daily workflow.

### IMPORTANT

Product interfaces, model names, limits, and pricing change. This guide emphasizes durable concepts and links to the official pages for current details.

### 02 | START HERE

### THE ECOSYSTEM

### Claude is more than a chat window

Choose the surface that matches the job. All of them use an AI model, but they expose different tools, permissions, and working contexts.

01

### Claude Chat

Ask, reason, write, analyze, and work with uploaded content.

02

### Claude Cowork

Act on approved local folders and complete non-coding computer tasks.

03

### Claude Code

Read projects, edit files, run commands, test, and work in an agentic loop.

04

### VS Code

See files, diffs, prompts, approvals, and project structure in one workspace.

05

### Terminal

Fast, direct access to Claude Code and automation-friendly commands.

### A useful rule

Use Chat to think. Use Cowork for approved file and desktop tasks. Use Claude Code when the job requires a project, tools, verification, and repeatable engineering workflow.

BALAJI CHIPPADA | CLAUDE CODE MASTERCLASS PLAYBOOK

### 03 | OVERVIEW

### BEFORE YOU INSTALL

### Your five-minute preflight

Set up a safe practice area first. The goal is to learn the workflow without risking personal files or an important repository.

Create a folder named claude-practice in Documents.

Do not put passwords, API keys, private client data, or production credentials in the folder.

If you already use Git, initialize a repository so changes can be reviewed and rolled back.

Keep permission mode on Manual or Plan while learning.

Use a supported Claude plan and confirm current availability on the official pricing page.

### RECOMMENDED DOWNLOADS

| Claude download | Google Antigravity |
| --- | --- |
| claude.com/download | antigravity.google/download |
| Visual Studio Code | Cursor |
| code.visualstudio.com/download | cursor.com/download |
| Claude Desktop help | Claude plan page |
| support.claude.com/en/articles/10065433-install-claude- | claude.ai/upgrade?from=menu |

desktop

### SAFETY CHECK

Never learn bypass permissions inside a folder containing secrets or irreplaceable files. A practice project should be disposable.

### 04 | PREPARATION

### INSTALLATION

### Install Claude Desktop

The desktop app provides Chat, Cowork, and Claude Code surfaces in one place. Exact features depend on your plan and platform.

01

### Download

Open claude.com/download and choose the installer for your operating system.

02

### Install

Run the installer. Use your normal applications folder or the default Windows destination.

03

### Sign in

Use the same Claude account you intend to use with Claude Code.

04

### Explore

Locate Chat, Cowork, Claude Code, Projects, Customize, connectors, and previous sessions.

05

### Test safely

Give Cowork access only to the claude-practice folder and ask it to list the files.

### Checkpoint

You can open the app, sign in, and identify the surface you want to use. Do not grant broad folder access yet.

### 05 | SETUP

### IDE AND TERMINAL

### Install Claude Code in VS Code

VS Code is the recommended learning surface because you can see the project tree, changed files, prompts, and approvals together.

Install VS Code and open your claude-practice folder.

Open Extensions and search for Claude Code published by Anthropic.

Install the verified extension and open the Claude Code panel.

Sign in, start a session, and confirm the working folder before allowing edits.

### Optional terminal installation

### OFFICIAL INSTALLER COMMANDS

```text
# macOS / Linux
curl -fsSL https://claude.ai/install.sh | bash
# Windows PowerShell
irm https://claude.ai/install.ps1 | iex
# Start Claude Code inside the current folder
claude
```

WHY START WITH VS CODE?

The terminal is powerful, but a beginner may miss which files changed. VS Code makes the agent's actions visible and easier to review.

### Official terminal guide

code.claude.com/docs/en/terminal-guide

### 06 | SETUP

### CHOOSE YOUR SURFACE

### VS Code, Antigravity, Cursor, terminal, or desktop?

The masterclass demonstrates several surfaces. Start with one; add alternatives only when you know what problem they solve.

<img src="images/page-007-image-01.png" alt="Page 7 image" width="475" />

*Masterclass visual: common surfaces for working with Claude.*

### SURFACE GOOD FOR NOTE

VS Code Best starting point

Free, familiar, visible file changes

Terminal Fast agent work Efficient but less visual

### Claude Desktop Chat and Cowork

Good for files and non-coding tasks

```text
Antigravity Alternative IDE
```

Useful if it already fits your workflow

Cursor AI-first editor Separate product and pricing

### 07 | SETUP

### PERMISSION MODES

### Keep a human in the loop

Permission modes control which actions require approval. Names can vary slightly by surface, but the safety principle remains the same.

<img src="images/page-008-image-01.png" alt="Page 8 image" width="807" />

*Masterclass demonstration: selecting a permission mode in the Claude Code interface.*

Plan Read and propose only

Safest for exploration and design

Manual / Default Ask before tool actions

Recommended while learning

Accept edits Allow common file edits

Review diffs and keep version control

Auto Classifier evaluates risk

Useful after you understand the project

Bypass Skip most prompts Only in isolated, disposable environments

### 08 | SAFETY

### PRACTICE

### Complete one visible, reversible task

A good first task is small enough to review completely. Do not begin with a large application or an important production folder.

### PRACTICE PROMPT

Create a file named welcome.md in this folder. Add a heading named Claude Practice. Add three bullet points explaining what this folder is for. Do not modify any other file. After writing, read the file and verify the result.

01

### Observe

Notice that Claude gathers context and chooses a write tool.

03

### Review

Open welcome.md and compare it with your request.

### Success looks like

02

### Approve

Confirm the exact file path and action before allowing the write.

04

### Verify

Ask Claude to explain what changed and confirm that no other file changed.

One new file, expected content, no unrelated changes, and a clear explanation of the action. This is the core review habit you will reuse everywhere.

### 09 | FIRST TASK

### THE AGENTIC LOOP

### How Claude Code works

Under the hood, Claude Code is an agent \- and every agent runs a loop. Once you see the loop, the rest of the product becomes easier to understand.

### 1 2 3 4 5

PROMPT GATHER CONTEXT TAKE ACTION VALIDATE OUTPUT

You give a task Reads files, Calls tools and MCP Checks output, tests, Returns the verified

> CLAUDE.md, skills servers and diffs result

### FEEDBACK LOOP \- RETRY UNTIL THE RESULT IS GOOD

You give a prompt. Claude decides what context it needs, takes an action \- perhaps reading a file, running a command, editing code, or calling a tool \- and then inspects the result. If the evidence is not good enough, it loops back, gathers more context, and tries again. When the result passes validation, Claude returns the output.

### MINI EXAMPLE

Prompt: Fix the failing checkout test. Claude reads the test and related files, edits the smallest relevant code path, runs the test, reviews the failure, adjusts once more, and returns the passing evidence plus the diff.

### YOU CAN STEER AT ANY POINT

Permissions and review let you interrupt before risky actions, correct assumptions, narrow the scope, request evidence, or stop the task. Human judgment remains part of the loop.

### 10 | MENTAL MODEL

### CLAUDE.MD

### Give every session the right project context

Without durable project instructions, a new session may repeatedly inspect the repository and rediscover the same conventions.

### WITHOUT CLAUDE.MD WITH CLAUDE.MD

Repeated exploration Project purpose is visible

Inconsistent conventions Commands and structure are known More guessing

Rules persist across sessions

Important rules stay in chat Less repeated discovery

### WHAT BELONGS IN THE FILE

A one-paragraph project description and its users.

Tech stack, important folders, and the commands that actually work.

Coding conventions, business constraints, testing expectations, and boundaries.

Short instructions that apply to most sessions, not long procedures or copied documentation.

### KEEP IT CONCISE

Official guidance warns that files over about 200 lines consume more context and may reduce adherence. Move repeatable procedures into skills.

### 11 | PROJECT MEMORY

### EXISTING PROJECT

### Create CLAUDE.md with /init

Let Claude draft the file from an existing repository, but treat the result as a proposal that requires human review.

<img src="images/page-012-image-01.png" alt="Page 12 image" width="807" />

*Masterclass demonstration: Claude proposes a CLAUDE.md file and requests approval.*

### Open the repository root

1

The file should describe the project Claude is actually working in.

### Run /init

2

Claude inspects the project and drafts CLAUDE.md.

### Review every section

3

Remove guesses, secrets, stale commands, and unnecessary detail.

### Correct and save

4

Make the file accurate enough for a teammate to trust.

### Test a new session

5

Ask what the project does and verify the answer without broad exploration.

### 12 | PROJECT MEMORY

### NEW PROJECT

### A compact CLAUDE.md starter

Use this structure before asking Claude to initialize a new application. Replace every placeholder with a concrete decision.

### CLAUDE.MD

```text
# Project overview
Purpose: [What this project does and for whom]
```

\## Tech stack

- Language/runtime: \[version\]

- Frameworks: \[names and versions\]

- Package manager: \[npm, pnpm, uv, etc.\]

\## Important folders

- src/: application code

- tests/: automated tests

- docs/: project documentation

\## Working commands

- Install: \[command\]

- Run locally: \[command\]

- Test: \[command\]

- Lint/format: \[command\]

\## Rules and guardrails

- Follow existing patterns before creating new abstractions.

- Never read, print, edit, or commit secrets.

- Ask before deleting files or changing dependencies.

- Verify behavior before claiming completion.

### GOOD INSTRUCTIONS ARE TESTABLE

'Use pnpm and run pnpm test before completion' is stronger than 'write high-quality code.' Specific rules are easier to follow and review.

### 13 | PROJECT MEMORY

### SCOPE AND HIERARCHY

### Team instructions and personal instructions

Use the narrowest scope that matches the rule. Shared project rules belong in version control; personal preferences usually do not.

### FILE SCOPE PUT THIS HERE

~/.claude/CLAUDE.md Personal, all projects

./CLAUDE.md Project team

./CLAUDE.local.md Personal, this project

Nested CLAUDE.md Subdirectory

### MAINTENANCE ROUTINE

Your stable personal working preferences

Architecture, commands, conventions, shared guardrails

Local paths, personal workflow, temporary notes

Instructions for a package or specialized area

Update instructions when commands, architecture, or business rules change.

Use /memory to see which instruction files are loaded.

Delete outdated rules instead of adding conflicting exceptions.

Move long workflows into skills so they load only when needed.

### 14 | PROJECT MEMORY

### CONTEXT MANAGEMENT

### When features load into context

Context is Claude's active working memory. The useful question is not only what exists, but when its full content enters the model's context window.

### MAIN SESSION CONTEXT WINDOW

### SESSION START ON USE

### SEPARATE / EXTERNAL

```text
CLAUDE.md Full skill instructions SUBAGENTS
```

Project instructions available throughout the session Loaded when invoked or judged Fresh, isolated context.

relevant They still consume tokens.

### Skill index

Names and descriptions help Claude discover a match

### MCP schema + results

Tool details and returned data enter as needed

### MCP tool index

Tool names are visible; details can be deferred

### ACCURACY NOTE

### HOOKS

Usually run outside the main context. Output may be injected.

Hooks are not automatically 'free': command hooks run outside the model, while prompt or agent hooks can call a model. Hook output can also be added to context.

/context /compact /clear /memory /mcp

> inspect summarize reset instructions servers

Keep the session focused: start fresh for unrelated work, compact long histories, and disable unused MCP servers.

### 15 | EFFICIENCY

### THE RECIPE MODEL

### Turn experience into reusable instructions

A skill is a reusable instruction package. Claude sees its description, then loads the full workflow only when the skill is invoked or judged relevant.

<img src="images/page-016-image-01.png" alt="Page 16 image" width="949" />

*Masterclass visual: a task becomes more consistent when the agent follows a defined skill.*

### WITHOUT A SKILL WITH A SKILL

The prompt carries most of the process. Claude must infer missing steps, quality gates, tools, and the expected output. Results may vary between sessions.

### USE A SKILL WHEN

The workflow includes clear triggers, ordered steps, references, scripts, validation, and stop conditions. Claude has less room to guess.

You keep pasting the same instructions, the work has several steps, examples matter, verification is essential, or a long procedure is making CLAUDE.md too large.

### 16 | SKILLS

### ANATOMY

### How a skill is structured

A skill is a folder with one required SKILL.md entry point. Optional scripts and reference files support the workflow without bloating the main instructions.

### PROJECT TREE

### your-project/

### .claude/

### skills/

### frontend-design/

### SKILL.md

### scripts/

### references/

### CLAUDE.md

### NAME + DESCRIPTION + STEPS

> SKILL.md is the required entry point
> OPTIONAL HELPER CODE

> scripts/ keeps deterministic logic reusable
> OPTIONAL EXTRA DOCS

references/ stores templates and examples PROJECT MEMORY

> CLAUDE.md is available across the session

### src/

### WHAT SKILL.MD NEEDS

name What the skill is called and the command users can recognize.

description When Claude should use it. This is the key signal for automatic discovery.

### workflow

The actual recipe: ordered steps, tool guidance, checks, examples, boundaries, and the expected output.

### HEADS-UP

Use uppercase SKILL.md. Claude Code watches existing skill directories and normally detects edits live. If you create the top-level .claude/skills directory after the session started, restart that session once so the new directory can be discovered.

### 17 | SKILLS

### SCOPE

### Project skill or personal skill?

Choose project scope for team-specific workflows. Choose personal scope for a workflow you want across many projects.

### PROJECT SKILL PERSONAL SKILL

.claude/skills/\<name\>/SKILL.md Use for repository

~/.claude/skills/\<name\>/SKILL.md Use for your own

conventions, project-specific deployment, testing,

transcription, presentation, review, research, or

design systems, or team workflows.

content workflows across projects.

### CREATE THE FOLDER

```text
# Personal skill
mkdir -p ~/.claude/skills/my-skill
# Project skill
mkdir -p .claude/skills/my-skill
```

### DISCOVERY AND RELOAD

The directory name becomes the command: /my-skill.

The description helps Claude decide when the skill is relevant.

Claude watches existing skill directories for changes and usually updates them live.

If the top-level skills directory did not exist when the session began, restart once so it can be watched.

Project skills can be shared in version control; personal skills remain local to your account.

### 18 | SKILLS

### BUILD YOUR OWN

### Convert a repeated workflow into a skill

Start from work you already understand. A useful skill captures judgment, evidence, and validation \- not just a large prompt.

01

### Perform the task manually

Complete one high-quality example and note the decisions that mattered.

02

### Define the trigger

Write a description that explains when the skill should and should not run.

03

### Write the workflow

Use ordered steps, checkpoints, stop conditions, and clear outputs.

04

### Add supporting material

Include scripts for deterministic work and references for examples or terminology.

05

### Add verification

State how Claude proves the result is correct before delivery.

06

### Test with new inputs

Try several realistic cases, record failures, and improve the instructions.

### DO NOT BLINDLY COPY A PUBLIC SKILL

Use public skills as references. Read every instruction, script, dependency, and license before allowing it to run in a real project.

BALAJI CHIPPADA | CLAUDE CODE MASTERCLASS PLAYBOOK

### 19 | SKILLS

### CASE STUDY

### The SRT workflow from the masterclass

Balaji's repeated YouTube workflow is a strong skill candidate because the inputs, terminology, quality rules, and validation steps recur for every video.

<img src="images/page-020-image-01.png" alt="Page 20 image" width="978" />

*Masterclass demonstration: asking Claude to turn a completed SRT process into a reusable skill.*

INPUT TRANSCRIBE REFINE VALIDATE DELIVER

MP3 or MP4 source Speech to timed cues One-line captions and Sequence, timestamps, SRT and JSON sidecar

> terminology readability

### WHAT MAKES THIS SKILL VALUABLE

It preserves Balaji's preferred caption style and domain terminology.

Deterministic scripts handle format validation instead of asking the model to guess.

Reference files show acceptable output and common corrections.

The same workflow can be invoked with a short request for every new recording.

### 20 | SKILLS

### DISCOVERY

### Finding and reviewing public skills

Directories are useful for discovery, not automatic trust. Treat every downloaded skill like executable workflow configuration.

| AITMPL Skills | SkillsMP |
| --- | --- |
| www.aitmpl.com/skills | skillsmp.com |

| SkillHub | Tons of Skills |
| --- | --- |
| www.skillhub.club | tonsofskills.com |

### AgentSkill

> agentskill.sh

### SEVEN-POINT SAFETY REVIEW

Read SKILL.md fully before installation.

Inspect every referenced script and dependency.

Check the repository owner, recent activity, license, and issue history.

Look for network calls, destructive commands, secret access, or broad file permissions.

Install at project scope first and test in a disposable repository.

Keep human approvals enabled during testing.

Fork and adapt the skill to your own workflow instead of trusting defaults forever.

### 21 | SKILLS

### DETERMINISTIC AUTOMATION

### Run checks at defined lifecycle moments

Hooks run when specific Claude Code events occur. Use them when a rule must be enforced by a command rather than merely requested in prose.

01

02

### PreToolUse

### PostToolUse

Before a matching tool action. Block or validate risky

After a successful tool action. Log, format, or inspect a

work.

change.

03

04

### SessionStart

### Stop

When a session begins or resumes. Load current

When Claude is ready to finish. Require tests or

branch or issue context. completion checks.

### WHERE HOOKS ARE CONFIGURED

~/.claude/settings.json \- personal hooks across projects..claude/settings.json \- project hooks that can be reviewed and shared..claude/settings.local.json \- personal project hooks, normally gitignored.

There is no standalone .claude/hooks.json file for ordinary project hooks.

A hook is code. Review it, test it, keep it fast, and make failures visible. Hook output that is added to context can still affect token usage.

### 22 | HOOKS

### PRACTICAL RECIPES

### Protect, log, and verify

These patterns mirror the masterclass examples. Implement them carefully and test them in a practice repository before relying on them.

```text
.CLAUDE/SETTINGS.JSON PROTECT.SH
{#!/bin/bash
"hooks": {input=$(cat)
"PreToolUse": [{path=$(printf '%s' "$input" |
"matcher": "Edit|Write", jq -r '.tool_input.file_path // ""')
"hooks": [{case "$path" in
"type": "command",.env|*/.env|*.env.*)
"command": ".claude/hooks/protect.sh" echo "Blocked: protected environment file" >&2
}] exit 2
}];;
} esac
} exit 0
```

### OTHER USEFUL HOOKS

PostToolUse: append changed file paths and timestamps to an audit log.

PostToolUse: run a formatter after edits to supported source files.

Stop: run tests and prevent completion if the required checks fail.

SessionStart: print a short summary of the current branch and active task.

### 23 | HOOKS

### CHOOSE THE RIGHT MECHANISM

### Skills vs Hooks vs MCP

They solve different problems: skills provide reusable know-how, hooks react to lifecycle events, and MCP connects Claude to systems outside the local project.

### SKILLS HOOKS MCP

*HOW*

### WHEN

### WHAT ELSE

How should this task be done?

Step-by-step instructions

Templates, examples, and references

Optional deterministic scripts

### What must happen before or after an

event?

Event-driven automation

Guardrails and policy checks

Formatting, logging, and tests

### Which external capability does Claude

need?

GitHub, browser, database, calendar

Authenticated external tools

Structured requests and responses

Loaded when relevant or invoked

Runs at configured lifecycle points

Permissioned access beyond the repo

| USE CASE | USE CASE | USE CASE |
| --- | --- | --- |
| Example: follow our release | Example: block writes to .env files. | Example: inspect an issue in GitHub. |

checklist.

### THEY COMPOSE

A skill can tell Claude when and how to call an MCP tool. A hook can enforce a safety rule before that tool runs. Together they create a workflow that is repeatable, connected, and controlled.

### SKILL (recipe) + MCP (capability) + HOOK (guardrail) = RELIABLE AGENT WORKFLOW

BALAJI CHIPPADA | CLAUDE CODE MASTERCLASS PLAYBOOK

### 24 | CAPABILITIES

### CONNECTED CAPABILITIES

### How MCP works

MCP is a standard bridge between Claude Code and approved external tools. It turns outside systems into structured capabilities the agent can discover and call.

### GITHUB

> Repos, issues, pull
> requests

### BROWSER / API

> Pages, network, services

### YOU CLAUDE CODE MCP LAYER

Give a task Plans and validates Chooses a tool

### DATABASE

> Approved queries and
> records

### STRUCTURED RESULT RETURNS FOR VALIDATION

### CLOUD / DOCS

> Files, calendars,
> knowledge

### ASK \-\> SELECT TOOL \-\> APPROVE / AUTHENTICATE \-\> EXECUTE \-\> RETURN RESULT \-\> VALIDATE

### PERMISSION BOUNDARY

MCP does not bypass authentication. Use approved servers, least-privilege access, read-only tests first, small result sets, and a clear revocation path.

### DIRECTORIES SHOWN IN THE MASTERCLASS

| MCP.so | MCP Servers | Chrome DevTools MCP |
| --- | --- | --- |
| Click to open resource | Click to open resource | Click to open resource |

### 25 | MCP

### GITHUB

### Connect GitHub without exposing credentials

The live demonstration showed why authentication scope matters. A clean workflow starts with the narrowest access and a supported authentication method.

01

### Choose the server

02

### Add the connection

Use Claude Code's MCP command or connector UI at

Prefer the official GitHub MCP endpoint or an approved organizational integration. the required scope.

03

### Authenticate

04

### Verify with /mcp

Confirm the server is connected and inspect the tools

Prefer OAuth. Follow the browser sign-in and approve only the permissions you need. it exposes.

05

### Test read-only first

06

### Revoke when finished

Disconnect or clear authentication when access is no

List repositories or inspect one issue before creating or modifying anything. longer required.

### OAUTH-FIRST EXAMPLE

```text
# Current official remote GitHub MCP pattern
claude mcp add --transport http github \
  https://api.githubcopilot.com/mcp/
# Then authenticate interactively
/mcp
```

If a personal access token is unavoidable: use minimum scope, store it outside the repository, never paste it into chat or a screenshot, and rotate it immediately if exposed.

### 26 | MCP

### CHROME DEVTOOLS

### Let Claude inspect and test a browser

Chrome DevTools MCP can expose browser inspection and automation tools to coding agents. It is useful for testing websites, collecting runtime evidence, and capturing screenshots.

<img src="images/page-027-image-01.png" alt="Page 27 image" width="894" />

*Masterclass result: the browser workflow captured website screenshots into a local folder. Review the official repository and prerequisites before installation.*

Connect the server at project scope while learning.

Restart or reconnect the Claude Code session if the server was added during the session.

Run /mcp and verify that the Chrome DevTools server is connected.

Begin with a safe prompt that opens a public page and reports its title.

Only then request clicks, form interaction, network inspection, or screenshots.

### ChromeDevTools/chrome-devtools-mcp

> github.com/ChromeDevTools/chrome-devtools-mcp

Do not automate a logged-in site until you understand which account, data, and actions the agent can access.

### 27 | MCP

### A PRACTICAL DAY

### A repeatable Claude Code operating rhythm

The goal is not maximum autonomy. The goal is a clear objective, focused context, visible changes, evidence, and a reliable handoff to your next session.

### START

Open the correct repository. Review git status, active issue, and CLAUDE.md.

### PLAN

Use Plan mode. Confirm scope, files, risks, acceptance criteria, and tests.

### BUILD

Implement in small slices. Review permissions and diffs as work progresses.

### VERIFY

Run tests, inspect runtime output, and ask for evidence \- not a confidence statement.

*LOG*

Update the issue, summarize changed files, decisions, results, and remaining work.

### HAND OFF

Start tomorrow from the issue and session summary instead of rediscovering everything.

### BALAJI'S EXAMPLE

Use a Jira or Confluence MCP to read assigned work at the start, update the ticket after verification, and keep a short local session log for continuity.

### 28 | WORKFLOW

### TROUBLESHOOTING

### When the expected workflow does not

### work

Most problems come from scope, stale sessions, missing authentication, incorrect paths, or instructions that are too vague.

### Claude cannot see a skill

Check the exact path and SKILL.md capitalization. If the top-level skills folder is new, restart the session once.

### CLAUDE.md is ignored

Run /memory, verify its location, remove conflicting rules, and make instructions more specific.

### MCP is not connected

Run /mcp, authenticate, inspect logs, confirm the server starts, and restart after adding it.

### A hook does not block

Confirm the event, matcher, settings file, executable script, JSON input, and blocking exit code 2.

### Context is growing quickly

Clear unrelated tasks, compact the session, disable unused MCP servers, and move procedures into skills.

### Claude changes too much

Return to Plan or Manual mode, reduce scope, name allowed files, and ask for one vertical slice.

### Results are inconsistent

Add examples, validation, and explicit constraints to the relevant skill or project instructions.

### A token or secret appeared

Stop, revoke or rotate it, remove it from history and version control, then review access boundaries.

BALAJI CHIPPADA | CLAUDE CODE MASTERCLASS PLAYBOOK

### 29 | HELP

### COMMAND CHEAT SHEET

### The commands worth remembering

Command availability can vary by version and surface. Type /help in your current session when in doubt.

| /help | /init | /memory |
| --- | --- | --- |
| Show available commands | Draft CLAUDE.md from a project | Inspect loaded project instructions |

| /context | /usage | /compact |
| --- | --- | --- |
| See context composition | Review usage information | Summarize older session context |

| /clear | /model | /mcp |
| --- | --- | --- |
| Start a fresh task context | Choose an available model | Manage MCP servers and login |

| /hooks | /agents | /resume |
| --- | --- | --- |
| Inspect or configure hooks | Review available subagents | Continue a saved session |

Best habit: do not ask Claude to 'just do everything.' Ask for a plan, confirm the scope, approve visible steps, and require verification evidence.

### 30 | REFERENCE

### REPOSITORY FIELD GUIDE

### Five strong starting points

These recommendations include skills, frameworks, and related agent workflow projects. Install only what solves a real problem for you.

### addyosmani/agent-skills

### BEGINNER TO ADVANCED

1

A production-oriented engineering lifecycle with planning, building, testing, review, security, performance, and shipping skills.

github.com/addyosmani/agent-skills

### lfnovo/open-notebook

### INTERMEDIATE

2

A self-hosted NotebookLM-style research application with multiple AI providers, source-based chat, podcasts, APIs, and MCP integration.

github.com/lfnovo/open-notebook

### karpathy/autoresearch

### ADVANCED

3

An autonomous experiment loop for small language-model training. Useful for learning measurable agent research and keep-or-revert feedback loops.

github.com/karpathy/autoresearch

### BuilderIO/skills

### INTERMEDIATE

4

Composable skills for visual plans, visual recaps, orchestration, review, documentation-first work, and long-session discipline.

github.com/BuilderIO/skills

### BuilderIO/agent-native

### ADVANCED

5

A framework for agent-native applications where actions can power the UI, agent, HTTP, MCP, A2A, and CLI surfaces.

github.com/BuilderIO/agent-native

### 31 | RECOMMENDATIONS

### REPOSITORY FIELD GUIDE

### Five specialized workflow projects

These are powerful but opinionated. Review prerequisites and start with the smallest useful component.

### Agents365-ai/drawio-skill

### INTERMEDIATE

6

Creates editable draw.io diagrams from natural-language descriptions and supports exported visuals plus an iterative visual review loop.

github.com/Agents365-ai/drawio-skill

### DietrichGebert/ponytail

### INTERMEDIATE

7

A minimalism-oriented workflow that pushes agents to reuse existing capabilities and avoid unnecessary code or over-engineering.

github.com/DietrichGebert/ponytail

### Forward-Future/loopy

### INTERMEDIATE

8

A library and skill for discovering, adapting, and designing bounded agent loops with evidence, next-step rules, and stop conditions.

github.com/Forward-Future/loopy

### ruvnet/ruflo

### ADVANCED

9

A large agent meta-harness with orchestration, memory, workflows, plugins, and multi-agent capabilities. Start small because it is heavyweight.

github.com/ruvnet/ruflo

### obra/superpowers

### INTERMEDIATE TO ADVANCED

10

A disciplined software-development methodology for agents: brainstorming, planning, worktrees, TDD, reviews, and verified branch completion.

github.com/obra/superpowers

### 32 | RECOMMENDATIONS

### THE NEXT STEP

## You learned to use the tool. Now learn to build the system.

In two-and-a-half hours, you learned to use a powerful tool that someone else built. The natural next question is: what if you want to build these systems yourself \- for your company, your product, or your own startup?

That is a different, deeper skill set \- and it is exactly what companies are hiring for right now. The full course goes from the ground up:

### THE CURRICULUM

Python basics to professional level NLP basics and LLM internals \- no black boxes Prompt, context, and loop engineering Foundations of agentic systems RAG and its many variants MCP, project memory, and state management Multi-agent orchestration, subagents, and deployment

...and many more production-focused topics.

### FROM TOOL USER TO AGENTIC AI ENGINEER

### ENQUIRE ABOUT THE COURSE

Scan or click to view the full curriculum, current availability, and enquiry form.

### VIEW THE COURSE

Go beyond demos. Learn to architect, evaluate, secure, and deploy reliable AI agents the way real engineering teams do \- from first principles to production monitoring.

| COMPANY | PRODUCT | STARTUP |
| --- | --- | --- |
| Automate real workflows | Build dependable features | Ship an agentic system |

### 33 | COURSE

### ABOUT BALAJI

### Balaji Chippada

### Production Agentic AI Engineer and educator

### EXPERIENCE

### 9+ years

in AI/ML and production agentic AI engineering

### COMMUNITY

### 30K+

YouTube subscribers learning AI, engineering, and agentic systems

### 5,000+

### MENTORSHIP

learners and working professionals mentored

<img src="images/page-034-image-01.png" alt="Page 34 image" width="370" />

Balaji teaches the mental model behind agentic tools, then demonstrates how to turn it into reliable stage.

engineering practice. His focus is on clear evidence, practical workflows, and systems that can leave the demo

### CONNECT

| LinkedIn | YouTube |
| --- | --- |
| www.linkedin.com/in/balaji-chippada-0317 | www.youtube.com/@balajichippada |
| GitHub | Course website |
| github.com/Ch-Balaji | balajichippada.com/courses |

### 34 | INSTRUCTOR

### LINK DIRECTORY

### Every resource from the masterclass

Click any link in the digital PDF. For tools that change frequently, follow the linked documentation rather than relying on an old screenshot.

| CLAUDE AND EDITORS | CLAUDE SKILLS | MCP |
| --- | --- | --- |
| Claude download | AITMPL | Chrome DevTools MCP |
| claude.com/download | www.aitmpl.com/skills | github.com/ChromeDevTools/chrome-devtools- |

### VS Code download SkillsMP

> code.visualstudio.com/download skillsmp.com

### Antigravity download SkillHub

> antigravity.google/download www.skillhub.club

| Cursor download | Tons of Skills |
| --- | --- |
| cursor.com/download | tonsofskills.com |
| Claude plans | AgentSkill |
| claude.ai/upgrade?from=menu | agentskill.sh |

### Terminal guide

> code.claude.com/docs/en/terminal-guide

### Desktop help

> support.claude.com/en/articles/10065433-install-
> claude-desktop

### VERIFIED FOR THIS EDITION: 13 JULY 2026

*mcp*

### MCP.so

> mcp.so/?tab=featured

### GitHub MCP directory

> mcpservers.org/servers/github-mcp-server

The masterclass concepts are durable, but product availability, installation commands, prices, and model names can change.

Recheck official documentation before teaching or deploying.

### 35 | RESOURCES