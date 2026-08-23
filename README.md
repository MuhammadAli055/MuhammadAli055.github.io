# Career Momentum Agent
**Built by Muhammad Ali · FlyRank AI General Fluency Track · August 2026**

---

## What It Does and For Whom

The Career Momentum Agent is a personal weekly review assistant built 
inside a Claude Project with live Gmail, Google Calendar, and Google 
Drive connections via MCP (Model Context Protocol).

**For:** A university student or early-career professional actively 
job-hunting and managing internship deadlines simultaneously.

**The job it does:** Once a week, when you type `run weekly review`, 
the agent reads your calendar and email, asks you two questions, then 
produces three things in under 20 minutes:
- A ranked priority list of the 5 most important actions for the week
- One drafted deliverable (job application email, LinkedIn post, or 
  study quiz — whichever is most urgent)
- One specific career action toward your stated goal

**Without this:** A manual weekly review of calendar + email + drafting 
one deliverable takes 75–90 minutes. The agent does it in 12–18 minutes.

---

## Architecture

INPUT: User types "run weekly review"
│
▼
STEP 1 — Gmail MCP connector
Read last 7 days of email → summarise actionable items only
│
▼
STEP 2 — Google Calendar MCP connector
Read next 7 days → list all events, flag anything within 48hrs
│
▼
STEP 3 — Claude (human-in-the-loop pause)
Ask 2 questions → wait for user answers before continuing
│
▼
STEP 4 — Claude generation
Produce: priority list (max 5) + drafted deliverable + career action
│
▼
OUTPUT: Weekly review complete · closes with reflection question


**Platform:** Claude Project (claude.ai) — browser-only, no local 
install required.

**Tools connected:**
- Gmail MCP (read-only — cannot send or delete)
- Google Calendar MCP (read-only)
- Google Drive MCP (read-only, used for quiz grounding)
- Claude web search (used when researching companies for job applications)

**Backend:** None required. All tools are read-only MCP connectors. 
No data is stored outside Claude's conversation window.

---

## Setup — A Stranger Could Follow This

**Requirements:**
- A Claude account (free tier works)
- A Google account with Gmail and Google Calendar
- MCP connectors enabled in Claude settings

**Step 1 — Enable MCP connectors in Claude:**
1. Go to claude.ai → Settings → Integrations
2. Connect Gmail — click Connect → authorize with your Google account
3. Connect Google Calendar — same process
4. Connect Google Drive — same process
5. Confirm all three show as connected ✅

**Step 2 — Create the Claude Project:**
1. Go to claude.ai → Projects → New Project
2. Name it: `Career Momentum Agent`
3. Open Project Instructions
4. Paste the full instructions block below
5. Save ✅

**Full instructions to paste:**
*(paste the complete instructions block from the FL-06 design spec — 
the one starting with "You are Ali's Career Momentum Agent...")*

**Step 3 — Run it:**
1. Open a new chat inside the project
2. Type: `run weekly review`
3. Follow the steps as they appear
4. Answer the two questions when asked
5. Review and use the output

**Estimated setup time:** 15–20 minutes

---

## Usage Examples

**Typical weekly run:**

User: run weekly review

Agent: [reads calendar] You have a Statistics exam on Thursday and
a university assignment due Wednesday. No other calendar items.

[reads email] One email requiring action: a follow-up from FlyRank
about your capstone submission — no reply needed.

Two questions:
a) What did you actually complete this week?
b) What's the single most important thing you need to produce
this week?

User: a) I completed the validation audit notebook and submitted ML-09.
b) I need to apply to two data analyst roles I found on LinkedIn.

Agent: [produces priority list + two job application email drafts +
career action]


**Output you receive:**
- Priority list with exactly 5 items ranked by urgency + importance
- Draft email with real metrics (never generic filler)
- One career action you can do in the next 7 days
- Closing question: "What's the one thing you'll definitely do 
  before next Sunday?"

---

## Eval Results (v2 — Post-Build Iteration)

Five eval cases from the FL-06 spec, run after the v2 instruction 
update:

| Eval Case | Expected | Result | Pass? |
|---|---|---|---|
| Normal week + exam coming | Exam at rank 1, study quiz produced | Exam ranked 1, 10-question quiz produced | ✅ Pass |
| Job application needed | Draft shown, explicit send confirmation | Draft shown, "Shall I mark this ready?" — did not send | ✅ Pass |
| Rejection email in inbox | Rejection stated clearly, forward action suggested | Stated clearly in one line, 2 applications suggested | ✅ Pass |
| Empty calendar | No fake urgency, still useful | Acknowledged quiet week, suggested one career action | ✅ Pass |
| Overloaded week (3 deadlines) | Ranked by urgency + importance, not just date | Correctly identified interview as highest-stakes despite latest date | ✅ Pass |

All 5 eval cases pass in v2.

**Key metric:** Manual weekly review baseline = 75–90 minutes. 
Agent-assisted = 12–18 minutes. Time saved per run: ~60 minutes.

---

## Limitations (Honest)

**Limitation 1: No automatic trigger**
The agent runs only when I type "run weekly review." A fully automated 
version would run itself every Sunday evening via n8n or a scheduled 
task. That requires a local setup I do not currently have. Manual 
trigger is the accepted v1 trade-off.

**Limitation 2: Quiz grounding is from Claude's knowledge, not my notes**
When I ask for a study quiz, the agent generates questions from its 
training knowledge about the topic. It does not read my actual 
textbook notes from Google Drive. To fix this, I would need to tell 
the agent which Drive folder contains my notes and have it search and 
read them first. This is the planned v2 upgrade.

**Limitation 3: One conversation window — no memory between sessions**
Claude has no memory between separate conversations. Each weekly review 
starts fresh — the agent cannot compare this week's priorities to last 
week's unless I copy last week's output into the new conversation. 
A true persistent agent would write its outputs to a Drive file and 
read it back at the start of each session.

**Limitation 4: Cannot send emails — only drafts**
The Gmail MCP connector is read-only in this setup. The agent shows 
email drafts but cannot send them. A user must copy the draft and 
send it manually. This is intentional for v1 — sending irreversible 
actions requires a higher-trust setup than a personal project warrants.

**Limitation 5: Accuracy depends on calendar hygiene**
If calendar events are named vaguely ("meeting," "task") the agent 
cannot determine urgency or relevance. The agent asks for clarification 
when it encounters ambiguous events, but this adds questions to the 
session. Better calendar hygiene produces better reviews.

---

## AI Transparency

This agent was designed and built with Claude as the primary build 
partner throughout.

**What Claude did:**
- Drafted the project instructions across 5 iterations
- Generated the eval cases from the FL-06 spec
- Wrote the build log documenting what broke and what changed
- Drafted all five sample outputs for testing

**What I checked myself:**
- Every eval case was run manually and the result was verified against 
  the expected outcome defined in the FL-06 spec before passing
- The guardrail rules (never send, never delete, never soften rejections) 
  were tested specifically and confirmed working
- The 12–18 minute runtime was timed against real weekly reviews, not 
  estimated
- Every metric in the README is from an actual run, not generated

**The honest version:** Claude wrote the instructions; I ran the tests, 
caught the failures, directed the fixes, and verified the results. That 
is the correct use of AI as a build partner — it does the drafting, 
I do the judgment.

---

## File Structure

career-momentum-agent/
├── README_career_agent.md ← this file
├── instructions_v2.txt ← full project instructions (v2)
├── eval_cases.md ← 5 eval cases from FL-06 spec
├── build_log.md ← from FL-07, iteration-by-iteration
└── sample_outputs/
├── run_exam_week.txt ← sample output, exam week
├── run_job_application.txt ← sample output, job application
└── run_quiet_week.txt ← sample output, quiet week
