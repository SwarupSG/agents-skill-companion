# Setting up your agent configuration

This guide walks you through adding two things to your cohort repo: an `AGENTS.md` file (which your project already has) and a `.agents/` folder (which you will copy in). Together, these give your IDE agent the context and behaviours it needs to help you learn — not just code.

---

## Before you start

Make sure your cohort repo is cloned and you can open it in Antigravity IDE. You should be able to run the app and see the chat interface at `localhost:8000`. If that is not working yet, fix it first — agent configuration is meaningless without a running project.

You also need the `cohort-agent-config/` folder that came with your training materials. That folder contains the `.agents/` directory you are about to copy.

---

## Step 1: Check that AGENTS.md exists

Your repo should already have an `AGENTS.md` file in the project root. Open a terminal in your project folder and run:

```bash
ls AGENTS.md
```

If the file is there, you are good. This file gives the agent project-wide context — it tells the agent what stack you are using (FastAPI, psycopg, httpx, Ollama), what the coding doctrine is, which module you are on, and how to respond pedagogically. The agent reads it at the start of every conversation.

If `AGENTS.md` is missing, ask your instructor — it should have been included when you cloned the repo.

---

## Step 2: Copy the .agents/ folder into your project

From your terminal, navigate to wherever you saved the training materials and copy the `.agents/` folder into your project root:

```bash
cp -r /path/to/cohort-agent-config/.agents/ /path/to/your/fastapi-ollama-postgres-cohort/
```

Replace `/path/to/` with your actual paths. On Windows WSL2, your project is likely in `~/code/fastapi-ollama-postgres-cohort/`.

After copying, your project structure should look like this:

```
fastapi-ollama-postgres-cohort/
├── AGENTS.md              ← already existed
├── .agents/               ← you just added this
│   ├── rules/
│   │   ├── explain-before-fix.md
│   │   └── cite-the-code.md
│   ├── skills/
│   │   ├── trace-request/
│   │   ├── code-quality-review/
│   │   ├── explain-module/
│   │   ├── defend-it-coach/
│   │   ├── architecture-decision-review/
│   │   └── teach-this-code/
│   └── workflows/
│       └── module-checkpoint.md
├── app/
├── dist/
└── ...
```

Verify it worked:

```bash
ls -la .agents/
```

You should see three directories: `rules/`, `skills/`, and `workflows/`.

---

## Step 3: Verify in Antigravity IDE

Close and reopen your project in Antigravity IDE (or start a new chat session). The agent reads these files when a conversation begins, so an existing chat will not pick them up.

Open the agent chat and type:

```
What rules and skills do you have access to in this project?
```

The agent should mention the two rules (explain-before-fix, cite-the-code) and the six skills. If it does not recognise them, check that the `.agents/` folder is in the project root — not nested inside another folder.

---

## What you just set up

**AGENTS.md** is a single markdown file the agent reads every conversation. It contains your project context, coding doctrine, module awareness, and troubleshooting guides. Every AI tool that respects the `AGENTS.md` convention — Antigravity IDE, Cursor, Claude Code — reads this file. You do not need to explain your project to the agent; it already knows.

**.agents/** is a folder with three sub-directories that shape agent behaviour in different ways:

- **rules/** — Always-on constraints. The agent follows these in every response without you asking. `explain-before-fix.md` forces the agent to state the root cause before showing code. `cite-the-code.md` makes the agent reference specific files and line numbers.

- **skills/** — On-demand expertise the agent activates when your question matches. Ask "trace the /ask request" and the trace-request skill activates. Ask "teach me main.py" and the teach-this-code skill activates. You do not need to invoke them by name — the agent recognises when they are relevant.

- **workflows/** — Multi-step sequences you trigger explicitly. Type `/checkpoint 5` and the agent runs a structured comprehension check for Module 5.

---

## Troubleshooting

**The agent does not seem to know about my project.**
Check that `AGENTS.md` is in the project root, not inside a subfolder. Start a new chat session — the agent reads the file at conversation start.

**The agent is not following the rules (not explaining before fixing, not citing lines).**
Check that `.agents/rules/` contains the two `.md` files. Some agents require a new session to pick up changes.

**Skills are not activating when I ask relevant questions.**
Skills activate based on trigger phrases. Try the exact prompts listed in the README: "trace the /ask request", "review the code quality of app/main.py", "teach me main.py". If none work, check that `.agents/skills/` contains the six skill folders, each with a `SKILL.md` inside.

**The /checkpoint workflow does not respond.**
Workflows are triggered by exact commands. Type `/checkpoint 5` (with the module number). Check that `.agents/workflows/module-checkpoint.md` exists.

**I see a `.agents/` folder but it is empty.**
The copy command may have failed silently. Re-run the `cp -r` command from Step 2 and check with `ls -la .agents/rules/` to confirm files are present.
