# Agent Configuration Files for the Cohort Repo

[![License: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/License-PolyForm%20Noncommercial%201.0.0-blue.svg)](LICENSE.md)

These files teach your AI agent how to help you **understand and evaluate** code — not just generate more of it.

---

## What's inside

```
.agents/
├── rules/                              ← Always-on behaviour changes
│   ├── explain-before-fix.md           ← Agent explains WHY before showing the fix
│   └── cite-the-code.md                ← Agent references specific files and line numbers
├── skills/                             ← On-demand expertise (agent activates when needed)
│   ├── trace-request/                  ← Trace a request through the full stack
│   ├── code-quality-review/            ← Evaluate code against a best-practices rubric
│   ├── explain-module/                 ← Understand what a module teaches and why
│   ├── defend-it-coach/                ← Socratic coaching for Defend It questions
│   ├── architecture-decision-review/   ← Evaluate why specific technologies were chosen
│   └── teach-this-code/                ← "Teach me main.py" — concept-by-concept code teaching
└── workflows/                          ← You trigger these explicitly
    └── module-checkpoint.md            ← Run /checkpoint to test your understanding
```

---

## How to install

Copy the `.agents/` folder into the root of your project:

```bash
cp -r .agents/ /path/to/your/fastapi-ollama-postgres-cohort/
```

Your project should now look like:

```
fastapi-ollama-postgres-cohort/
├── AGENTS.md            ← already exists
├── .agents/             ← you just added this
│   ├── rules/
│   ├── skills/
│   └── workflows/
├── app/
├── dist/
├── ...
```

---

## Feel the contrast

Try this experiment to see how each layer changes the agent's behaviour:

### 1. Before — no config files

Open your project in Antigravity IDE WITHOUT the `.agents/` folder. Ask the agent:

> "How do I add a new endpoint to this project?"

Notice: the agent gives a generic FastAPI tutorial answer. It may suggest SQLAlchemy, async handlers, or patterns that do not match this project.

### 2. AGENTS.md alone

Your project already has AGENTS.md. Ask the same question. Notice: the agent now understands psycopg, httpx, the module structure, and the coding doctrine. The answer is specific to your project.

### 3. Add the rules

Copy `.agents/rules/` into your project. Now paste an error message. Notice: the agent explains the root cause BEFORE showing the fix, and references specific files and lines. Without the rule, it would have jumped straight to the code change.

### 4. Add the skills

Copy `.agents/skills/` into your project. Try these prompts:

- **"Trace the /ask request"** → the agent walks through all 8 boundaries
- **"Review the code quality of app/main.py"** → structured rubric-based evaluation
- **"Explain module 5"** → the single fundamental, what changed, what stayed the same
- **"Why psycopg instead of SQLAlchemy?"** → honest trade-off analysis with scoring
- **"Why does save_interaction use %s instead of f-strings?"** → Socratic coaching (it won't just tell you)
- **"Teach me main.py"** → concept-by-concept teaching with prediction questions at each step

### 5. Add the workflow

Copy `.agents/workflows/` into your project. Type:

```
/checkpoint 3
```

The agent summarises Module 3, asks you two comprehension questions, evaluates your answers, and tells you whether you're ready to move on.

---

## Key concepts demonstrated

| Layer | What it does | How to observe the change |
|-------|-------------|--------------------------|
| **AGENTS.md** | Gives the agent project context for every conversation | Ask a project question with and without it |
| **Rules** | Forces specific behaviours in every response | Paste an error — does it explain before fixing? |
| **Skills** | Loads specialised expertise only when triggered | Ask "trace the request" — skill activates on demand |
| **Workflows** | Multi-step sequences you explicitly invoke | Type `/checkpoint` — you control when it runs |

---

## What these files do NOT do

- They do not generate code for you
- They do not autocomplete or scaffold new features
- They do not replace reading the module README

They teach the agent to help you **think about code** — to explain, evaluate, coach, and trace. The understanding is yours; the agent just helps you build it.
