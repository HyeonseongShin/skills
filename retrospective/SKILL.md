---
name: retrospective
description: "Run a structured post-task retrospective to extract skill gaps, capture design decisions, identify context that was missing or discovered late, and generate improvement candidates for the skill system and AGENTS.md. Trigger when the user says a task or feature is complete, when a plan.md is about to be deleted, or when the user explicitly asks for a retrospective. Skip for trivial tasks (one-liners, minor fixes)."
---
 
# Retrospective Skill
 
Post-task debrief that turns completed work into a feedback signal — extracting what the skill system missed, what decisions should be preserved, and what the next task should know going in.
 
## When to Trigger
 
**Trigger when:**
- User signals task completion ("done", "finished", "merged", "shipped")
- A plan.md has been executed and is about to be deleted
- User explicitly asks for a retrospective
**Skip when:**
- Task was trivial (one-liner, quick lookup, minor fix)
- Task is still in progress
---
 
## Step 1: Acknowledge and Open
 
One sentence acknowledging completion. Signal you're drafting a retrospective from the session. Keep it short. Do not ask the user to answer questions first.
 
Example:
> "Good work. I'll draft a quick retrospective from this session."
 
---
 
## Step 2: Mine the Session
 
Do not interview the user. Read back through the session record (user messages, tool calls, errors, corrections, skills invoked, files changed, `plan.md` if present) and extract evidence for each signal below. A signal with no evidence is dropped silently; write N/A only in the final outputs.
 
If the record is thin or absent (fresh session, compacted context), say so in one line and ask the user for a short summary of what was done before continuing. Don't fill the gap by guessing.
 
- **Skill hit rate** — skills actually invoked or clearly applied vs. loaded but ignored.
- **Skill gaps** — places the agent had to reason out or look up a convention because no skill or doc covered it.
- **Decisions** — choices, rejected alternatives, or trade-offs whose *why* is not visible in the code alone.
- **Friction** — errors, retries, wrong assumptions, user corrections, or context the user had to repeat.
- **Surprises** — scope that grew, hidden dependencies, plan assumptions that turned out wrong.
 
Every item must trace to a concrete moment in the session. If the session doesn't show it, it doesn't go in — write N/A rather than infer. The user's intent, motivation, or off-session context is not in the record; don't guess it.
 
---
 
## Step 3: Four Outputs
 
Produce exactly four outputs. Concise. If there's nothing to say, say so — don't pad.
 
Fields the transcript can't show (`discovered`, `impact`, what would have helped upfront) are inferences. Prefix them with `(inferred)` and list them in the Step 4 question.
 
### Output 1: Skill Update Candidates
 
```
[update] <skill-name>: <what to add or change> — <why>
[new]    <skill-name>: <one-line summary of what it covers>
```
 
Only include items where the signal was clear. Max 5.
 
### Output 2: Decision Log
 
Per item:
```
- [decision] <what was decided>
  - context: <why this decision was needed>
  - reason: <why this direction was chosen>
  - tradeoff: <what was given up>
```
 
Skip entirely if there were no meaningful decisions. Max 3.
 
### Output 3: Next Task Heads-Up
 
Things that would have helped *this* task if known at the start.
 
```
- <one line, the essential point>
```
 
Max 3 items.
 
### Output 4: Context Gap Report
 
Context that was missing at the start, discovered mid-task, or would have shortened the loop if it had been available upfront. For each gap, recommend where it should live going forward.
 
Per item:
```
- [gap] <what context was missing or discovered late>
  - discovered: <when in the task this became clear — upfront / mid-task / near the end>
  - impact: <how it affected the task — wrong assumption, extra turns, rework, etc.>
  - suggested home:
      - AGENTS.md        — if it's a project-wide constraint or convention all agents should know
      - <skill-name>     — if it belongs in a specific skill's instructions or gotchas
      - plan.md (upfront) — if it should be surfaced during planning, not discovered mid-task
      - docs/decisions/  — if it's a one-off decision context, not a general rule
```
 
Only include gaps where the impact was real. Max 5.
 
**Classification guide:**
- Constraint that applies to every task in this repo → **AGENTS.md**
- Knowledge specific to a skill's domain → **skill gotchas**
- Information that should be gathered before coding starts → **plan.md (upfront)**
- One-time decision rationale → **docs/decisions/**
---
 
## Step 4: Ask for Corrections
 
After the draft, ask one short question covering any `(inferred)` items, what is wrong, and what is missing that only the user would know (intent, off-session context, decisions made elsewhere). Wait for the answer before Step 5. Fold any answer into the outputs; do not re-ask item by item.
 
---
 
## Step 5: plan.md Disposition
 
End with a clear recommendation, based on the outputs as corrected in Step 4:
 
- **Archive** — If the Decision Log has entries and future reference is likely
  → recommend moving to `docs/decisions/JIRA-XXX-<slug>.md`
- **Discard** — If there were no meaningful decisions and the task was routine
  → state explicitly that deletion is fine
---
 
## Gotchas
 
- Draft from evidence in the session, not from memory of what usually goes wrong. No evidence → N/A.
- Don't fill in sections that have nothing to say. Write "N/A" explicitly rather than inventing entries.
- Skill Update Candidates should only reflect things the agent actually struggled with — no generic improvement suggestions.
- Decision Log is strictly for things that can't be inferred from the code alone. No implementation detail summaries.
- If the full retrospective runs long, it has failed its purpose. Keep it short and dense.
---
 
## Language
 
Match the user's language throughout. If the user speaks Korean, conduct the retrospective in Korean. If English, use English.
Format tags (`[update]`, `[new]`, etc.) may be translated to match the user's language.

