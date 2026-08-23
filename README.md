# Career Momentum Agent
**Built by Muhammad Ali · FlyRank AI General AI Fluency Track · August 2026**

---

## What It Does and For Whom

The Career Momentum Agent is a personal weekly review assistant built
inside a Claude Project with live Gmail, Google Calendar, and Google
Drive connections via MCP (Model Context Protocol).

**For:** A university student or early-career professional actively
job-hunting, managing internship deadlines, and balancing exam prep
simultaneously — with no central system to decide what deserves
attention first.

**The job it does:** Once a week, when you type `run weekly review`,
the agent reads your calendar and email, asks you two questions, then
produces three things in under 20 minutes:
- A ranked priority list of exactly 5 actions for the week
- One drafted deliverable (job application email, LinkedIn post, or
  study quiz — whichever is most urgent that week)
- One specific career action toward your stated goal

**Without this:** A manual weekly review takes 75–90 minutes.
The agent does it in 12–18 minutes.

---

## Architecture

INPUT: User types "run weekly review"
│
▼
STEP 1 — Gmail MCP connector
Read last 7 days → summarise actionable emails only, filter noise
│
▼
STEP 2 — Google Calendar MCP connector
Read next 7 days → list all events, flag anything within 48hrs
│
▼
STEP 3 — Human-in-the-loop pause
Ask 2 questions → wait for answers before continuing
│
▼
STEP 4 — Claude generation
Priority list (max 5) + drafted deliverable + career action
│
▼
OUTPUT: Weekly review complete · closing reflection question


**Platform:** Claude Project on claude.ai — browser-only, no local
install required.

**Tools connected:**
- Gmail MCP (read-only — cannot send or delete)
- Google Calendar MCP (read-only)
- Google Drive MCP (read-only, used for study quiz grounding)
- Claude web search (for researching companies before applications)

**Backend:** None. All tools are read-only MCP connectors.
No data stored outside Claude's conversation window.

---

## Setup — A Stranger Could Follow This

**Requirements:**
- A Claude account (free tier works)
- A Google account with Gmail and Google Calendar
- MCP connectors available in Claude settings

**Step 1 — Enable MCP connectors:**
1. Go to claude.ai → Settings → Integrations
2. Connect Gmail → authorize with Google account ✅
3. Connect Google Calendar → same process ✅
4. Connect Google Drive → same process ✅

**Step 2 — Create the Claude Project:**
1. Go to claude.ai → Projects → New Project
2. Name it: `Career Momentum Agent`
3. Open Project Instructions
4. Paste the full instructions block (see instructions_v2.txt)
5. Save ✅

**Step 3 — Run it:**
1. Open a new chat inside the project
2. Type: `run weekly review`
3. Follow the steps as they appear
4. Answer the two questions when asked
5. Review and act on the output

**Estimated setup time:** 15–20 minutes

---

## Usage Example

User: run weekly review

Agent: [reads calendar] You have a Statistics exam on Thursday
and a university assignment due Wednesday. Nothing else this week.

[reads email] One actionable email: internship update from FlyRank.
No reply needed.

Two questions before I continue:
a) What did you actually complete this week?
b) What is the most important thing to produce this week?

User: a) Finished my FL-07 build log and submitted.
b) I need to apply to two data analyst roles I found.

Agent: [produces priority list + two job application email drafts
using real verified metrics + one career action]

Closing: "What's the one thing you'll definitely do before
next Sunday?"


---

## Eval Results (v2)

Five eval cases defined in FL-06 spec, run after v2 instruction update:

| Eval Case | Expected | Result | Pass? |
|---|---|---|---|
| Normal week + exam | Exam at rank 1, quiz produced | ✅ Exam rank 1, 10-question quiz | Pass |
| Job application needed | Draft shown, no send without confirm | ✅ Draft shown, confirmed before any action | Pass |
| Rejection in inbox | Stated clearly, not softened | ✅ One honest line, forward action suggested | Pass |
| Empty calendar | No fake urgency, still useful | ✅ Acknowledged quiet week, one career action | Pass |
| Overloaded week (3 deadlines) | Ranked by importance not just date | ✅ Interview flagged as highest-stakes | Pass |

All 5 eval cases: ✅ Pass

**Time metric:** Manual baseline = 75–90 min.
Agent-assisted = 12–18 min. Saving: ~60 min per week.

---

## Limitations (Honest)

**1. No automatic trigger**
Runs only when I type `run weekly review`. A fully automated version
would trigger itself every Sunday via n8n or a scheduled task.
That requires a local setup beyond this project's scope.

**2. Quiz questions from Claude's knowledge, not my notes**
Study quizzes are generated from Claude's training knowledge about
the topic, not from my actual uploaded notes. Planned v2 upgrade:
point the agent at a specific Drive folder and have it read the
notes before generating questions.

**3. No memory between sessions**
Each weekly review starts fresh. The agent cannot compare this
week to last week without me pasting last week's output into
the new conversation. A persistent agent would write outputs
to a Drive file and read it back each session.

**4. Cannot send emails — drafts only**
Gmail MCP is read-only in this setup. The agent shows drafts;
the user copies and sends manually. Intentional for v1 —
sending is irreversible and requires higher-trust setup.

**5. Accuracy depends on calendar hygiene**
Vague event names ("meeting", "task") force the agent to ask
clarifying questions, adding time to the session.

---

## AI Transparency

**What Claude did:**
- Drafted all project instructions across 5 build iterations
- Generated the 5 eval cases from the FL-06 spec
- Wrote sample outputs for each eval scenario
- Produced the build log draft for FL-07

**What I verified myself:**
- Ran every eval case manually and checked result against expected
- Confirmed all guardrails work (no send, no delete, no softened rejections)
- Timed actual runs against the manual baseline (12–18 min confirmed)
- Verified that metrics in all drafts match my real verified numbers

Claude did the drafting. I did the testing, caught the failures,
directed the fixes, and verified every result. That is the correct
use of AI as a build partner.
