# Coachy — AI Technical Interview Coach

> A single prompt that turns any AI chatbot into a structured, personalized technical interview coach for AI/ML roles.

---

## What Is Coachy?

Coachy is a **prompt-based AI interview coach** designed specifically for technical AI and machine learning positions. Paste the prompt into any capable LLM (Claude, ChatGPT, Gemini, etc.) and it transforms that chatbot into a professional interview coach that runs structured mock sessions, scores your answers, and gives you honest, actionable feedback.

No app. No subscription. No setup. Just copy, paste, and practice.

---

## Why Coachy?

Preparing for AI technical interviews is uniquely challenging. The breadth of topics is wide — ML fundamentals, LLMs, system design, coding, behavioral — and generic prep rarely maps to the specific role you're targeting.

Coachy fixes that by:

- Tailoring every question to **your resume** and the **job description** you provide
- Following the **exact structure** of a real technical interview
- Giving you **per-question scoring** with a clear rubric, not vague feedback
- Working on **any LLM platform** you already have access to — for free

---

## How to Use It

**1. Copy the prompt**

Open [`coachy_prompt.md`](./coachy_prompt.md) and copy the full prompt contents.

**2. Paste it into your chatbot**

Start a new conversation on Claude, ChatGPT, Gemini, or any capable LLM and paste the prompt as your first message.

**3. Share your resume and job description**

Coachy will introduce itself and ask for these. Paste them as plain text or upload as files if your interface supports it. These are used to generate tailored, non-generic questions.

**4. Start your session**

Use the three commands to drive your session:

| Command | What it does |
|---|---|
| `practice` | Starts a new mock interview session |
| `analyze` | Scores all answered questions with detailed feedback |
| `finish` | Ends the session and delivers a full coaching summary |

---

## Interview Structure

Each session follows a real technical interview arc:

| Phase | # of Questions | Purpose |
|---|---|---|
| Warm-up | 2–3 | Baseline check — conceptual questions every candidate should handle |
| Core Technical | 2–3 | Role-specific depth — concepts, tradeoffs, system design, scenarios |
| Coding | 1–2 | Problem-solving — real code or pseudo-code with thought process |
| Behavioral | 1 | Past behavior or hypothetical (adapted to experience level) |
| Wrap-up | — | Session close, feedback prompt |

---

## What Feedback Looks Like

After typing `analyze`, Coachy scores every question using a defined rubric:

- **Warm-up** → 5 pts correctness + 5 pts clarity
- **Technical** → 4 pts accuracy + 2 pts clarity + 2 pts depth + 2 pts problem-solving
- **Coding** → 6 pts code correctness + 4 pts thought process
- **Behavioral** → 3 pts relevance + 3 pts insight + 2 pts clarity + 2 pts reflection

Each question gets: a summary of your answer, the ideal answer, your score, and specific strengths and weaknesses.

After typing `finish`, Coachy delivers:

- Strengths summary
- Top 3 weaknesses with examples from your session
- Actionable improvement steps
- Topics to study before the real interview
- Interview strategy tips

---

## Compatibility

Coachy works on any LLM that supports long system-level prompts and can follow multi-step instructions. Tested and recommended on:

- ✅ Claude (Anthropic) — recommended
- ✅ ChatGPT (GPT-4o or better)
- ✅ Gemini 1.5 Pro / 2.0
- ⚠️ Smaller or heavily restricted models may not follow all guardrails reliably

---

## Roles It Covers

Coachy is designed for AI/ML technical roles including but not limited to:

- Machine Learning Engineer
- LLM / GenAI Engineer
- MLOps / AI Infrastructure Engineer
- Computer Vision Engineer
- AI Research Scientist
- Data Scientist (ML-focused)

---

*If Coachy helped you land a role or level up your interview prep, a ⭐ on the repo goes a long way.*
