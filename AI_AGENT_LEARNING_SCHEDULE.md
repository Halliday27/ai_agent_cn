# AI Agent Learning Schedule + Repository Project Management Plan

This plan is based on **Hugging Face Agents Course — Unit 1**:
https://huggingface.co/learn/agents-course/en/unit1/what-are-llms

## 1) 4-Week Learning Schedule (practical + consistent)

### Weekly time budget
- Weekdays: 60–90 minutes/day
- Weekend: 2–3 hours/day
- Total: ~8–12 hours/week

---

## Week 1 — Foundations: LLMs and Agent Basics

### Learning goals
- Understand what LLMs are and what they can/cannot do
- Understand key agent concepts: model, tools, memory, planning, action loop
- Build a first tiny “agent-like” script

### Study plan
- Day 1–2:
  - Read Unit 1 lesson carefully
  - Write your own notes for:
    - tokens
    - context window
    - prompting
    - hallucination
- Day 3–4:
  - Summarize “what makes an AI agent different from plain chatbot?”
  - Create a simple comparison table in Markdown
- Day 5–6:
  - Build a small Python script:
    - takes user goal
    - prints a “step-by-step plan” (LLM output)
- Day 7:
  - Review notes and write 5 key takeaways

### Deliverable
- `notes/week1_llm_and_agent_basics.md`
- `projects/week1_min_agent/main.py`

---

## Week 2 — Prompting, Tool Use, and Evaluation Basics

### Learning goals
- Learn robust prompting patterns
- Understand when agents should call tools
- Start basic output quality checks

### Study plan
- Day 1–2:
  - Practice prompts: role, constraints, output schema
  - Create prompt templates for common tasks
- Day 3–4:
  - Add one tool call pattern (e.g., web lookup or calculator function)
  - Log input/output for debugging
- Day 5–6:
  - Design a simple evaluation checklist:
    - factuality
    - format correctness
    - task completion
- Day 7:
  - Refactor your script for clearer modules

### Deliverable
- `notes/week2_prompt_and_tools.md`
- `projects/week2_tool_enabled_agent/`

---

## Week 3 — Multi-step Agent Workflow

### Learning goals
- Implement a simple plan → execute → reflect loop
- Improve reliability with guardrails
- Track experiments in repository

### Study plan
- Day 1–2:
  - Implement planner function
  - Split tasks into atomic steps
- Day 3–4:
  - Implement executor with tool invocation
  - Add retries for recoverable failures
- Day 5–6:
  - Add reflection step:
    - “Did we satisfy user intent?”
    - “What is missing?”
- Day 7:
  - Run 3 mini use-cases and capture results

### Deliverable
- `notes/week3_multi_step_workflow.md`
- `projects/week3_planner_executor_reflector/`

---

## Week 4 — Mini Portfolio Project + Documentation

### Learning goals
- Build one end-to-end AI agent mini project
- Produce portfolio-grade README, architecture, and demo notes

### Study plan
- Day 1:
  - Define project scope and user story
- Day 2–4:
  - Build MVP
  - Add logs and config file
- Day 5:
  - Add test prompts and expected outcomes
- Day 6:
  - Polish README + architecture diagram (text diagram is fine)
- Day 7:
  - Demo run and retrospective

### Deliverable
- `projects/week4_capstone_agent/`
- `README.md` with setup, usage, and roadmap

---

## 2) Project Management Plan for Your Repositories

## A. Repository structure recommendation

Use one main learning repository with this structure:

```text
ai_agent_learning/
  notes/
  projects/
    week1_min_agent/
    week2_tool_enabled_agent/
    week3_planner_executor_reflector/
    week4_capstone_agent/
  prompts/
  experiments/
  docs/
  .github/
    ISSUE_TEMPLATE/
    pull_request_template.md
```

If you already have multiple repositories, use this convention:
- `ai-agent-notes`
- `ai-agent-experiments`
- `ai-agent-capstone`

## B. Branching strategy
- `main`: always stable
- `dev`: integration branch
- feature branches:
  - `feat/week2-tool-calling`
  - `feat/week3-reflection-loop`
  - `fix/prompt-format-bug`

Rule:
- No direct push to `main`
- Always use pull requests with checklist

## C. Weekly project board workflow (Kanban)
Columns:
- Backlog
- This Week
- In Progress
- Review
- Done

Each task card should include:
- Goal
- Definition of done
- Estimated time (e.g., 2h)
- Linked PR/commit

## D. Issue templates
Create three issue types:
1. **Learning Task** (read/understand topic)
2. **Implementation Task** (build/refactor)
3. **Experiment Task** (prompt/model comparison)

Suggested labels:
- `learning`
- `implementation`
- `experiment`
- `bug`
- `docs`
- `priority/high`
- `priority/medium`

## E. Pull request checklist
Before merging PR, check:
- [ ] README updated (if behavior changed)
- [ ] Prompt examples included
- [ ] Test prompts run and results logged
- [ ] No secrets/API keys in commits
- [ ] Clear rollback path

## F. Weekly review ritual (30–45 min)
Every weekend:
- What did I learn this week?
- What failed and why?
- Which prompts worked best?
- What one improvement for next week?

Track metrics:
- Hours studied
- Number of completed tasks
- Number of successful agent runs
- Failure categories (reasoning/tool/error handling)

---

## 3) First 7-Day Action Plan (start now)

Day 1:
- Read Unit 1 and create first notes page

---

## 4) Daily Checklist Template (2 Hours/Day Track)

Use this template every day for a focused 120-minute session.

### Daily checklist (copy/paste)

```md
# Day [X] — 2-Hour AI Agents Study Checklist

## Session goal (2–3 lines)
- [ ] Write today's learning objective
- [ ] Define one concrete output (notes, code, or experiment log)

## 0:00–0:15 (15 min) — Review + warm-up
- [ ] Review yesterday's notes
- [ ] List 1–2 questions to answer today
- [ ] Re-state the agent loop:
  1) Understand goal
  2) Think / plan
  3) Use tools
  4) Execute actions
  5) Return result

## 0:15–0:55 (40 min) — Learn new concept
- [ ] Read/watch one focused concept from course material
- [ ] Capture key terms in your own words (5 bullet points)
- [ ] Write one “beginner explanation” as if teaching a friend

## 0:55–1:35 (40 min) — Hands-on coding
- [ ] Implement one small function related to today's concept
- [ ] Test with at least 2 sample inputs
- [ ] Log outputs and errors

## 1:35–1:50 (15 min) — Micro project progress
- [ ] Add one improvement to your weekly mini/final agent
- [ ] Update README or notes with what changed

## 1:50–2:00 (10 min) — Reflection + next step
- [ ] Record: what worked / what was confusing
- [ ] Write tomorrow's first task
- [ ] Commit changes to git with a clear message

## End-of-day deliverables
- [ ] Notes updated (`notes/weekX_dayY.md`)
- [ ] Code updated (`projects/...`)
- [ ] Experiment log updated (`experiments/log.md`)
```

### Suggested weekly use (2h/day)

- **Mon–Tue:** concept-heavy (more reading + note quality)
- **Wed–Thu:** coding-heavy (tool use + loop execution)
- **Fri:** integration day (combine planning + tool + output)
- **Sat:** mini project milestone and cleanup
- **Sun:** review, retrospective, and next-week planning

Day 2:
- Write “LLMs vs Agents” summary and examples

Day 3:
- Build initial Python agent script skeleton

Day 4:
- Add a prompt template and output formatting

Day 5:
- Add one tool function and basic logging

Day 6:
- Create 5 test prompts and record outputs

Day 7:
- Retrospective + update next week issues in project board

---

## 4) Suggested task breakdown (copy to GitHub issues)
- [ ] Study Unit 1 concepts and write concise notes
- [ ] Implement baseline agent script
- [ ] Add tool-calling capability
- [ ] Add reflection/evaluation checklist
- [ ] Run benchmark prompts and save outputs
- [ ] Write capstone project proposal
