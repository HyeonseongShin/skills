---
name: context-snapshot
description: Summarizes the current conversation into a compact, token-efficient context snapshot. Use when the user asks to "save context", "summarize for a new session", or wants to carry key decisions and progress into a fresh chat.
---

When the user asks to "save context" or "summarize for a new session," ALWAYS output the response strictly in the following Markdown format.

## Constraints

1. Language: English (for token efficiency).
2. Style: Noun-phrase endings only. No full sentences. No fluff.
3. Goal: Minimize token count while preserving core logic and decisions.
4. **Code exception**: Never compress code blocks, config values, schemas, or file paths into noun phrases. Preserve these verbatim — summarization only applies to prose/reasoning, not to code or structured data.


## Output Structure

```
# Context Summary: [Project Name]
## 1. Core Objective: [Main goal]
## 2. Key Decisions: [Bullet points of finalized items]
## 3. Constraints & Rules: [Preferences, tech stack, tone rules]
## 4. Modified Files & State
- [file path]: [what changed / current state — e.g. "added X function, not yet tested"]
- (list every file touched this session; this is what lets the next session skip re-scanning)
## 5. Current Status: [Current progress + Next immediate task]
## 6. Key References: [Vital data/values]
## 7. Reusable vs Session-Specific
- **Skill candidates**: [patterns, transformation rules, workflows, or reusable scripts — ONLY if they'd still hold true after the codebase itself changes. Test: "would this still be valid if file structure/names changed?" If yes → candidate. If it depends on today's file paths, function names, or a one-off decision, it's NOT a candidate.]
- **Session-only**: [decisions specific to this task's current state — file paths, current schema, one-off choices. Most content belongs here by default.]
- **Note**: Do not extract to a skill after only 1-2 occurrences. Wait until a pattern repeats across enough cases to confirm it's general, not a coincidence.
## 8. Glossary & Inferences: [Custom terms + "~It seems" deductions]
```


