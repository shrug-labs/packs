---
name: session-retro
description: End-of-session review — extract lessons, recover verified procedures, and correct persistent memory
metadata:
  owner: shrug-labs
  last_updated: 2026-12-02
---

# Session Retrospective

Review what happened in this session and extract learnings worth persisting.

## When to use

Use when a session exposed behavioral corrections, knowledge gaps, or workflow friction worth capturing. The goal is improvement — extracting *what should change* for future sessions.

Not the same as save-session. Save-session captures *project state* for continuity (what did we build?). A retro captures *behavioral learnings* (what should the agent do differently?). You may retro a throwaway session that doesn't need saving, or save a productive session that has no behavioral learnings to extract.

## Prerequisites

- If mid-session and your harness supports conversation branching, branch first to preserve the main context. Otherwise, proceed in the current conversation.
- If end-of-session, no branching needed.

## Steps

1. **Scan the conversation** for each category:

   **Conventions discovered** — Did the agent do something wrong that was corrected?
   - What was the misbehavior?
   - What should the agent have done?
   - Is this likely to recur?

   **Knowledge gaps exposed** — Did the agent lack knowledge it needed?
   - What was missing?
   - Where should that knowledge live?

   **Workflow friction** — Were there repeated manual steps that could be automated?
   - What was the repetitive sequence?
   - Could it be a workflow or skill?

   **Memory corrections** — Did the agent state something from memory that turned out wrong?
   - What was stated incorrectly?
   - What's the correct information?
   - Where is the wrong information stored?

   **Things that worked well** — What approaches were effective?
   - Are they already captured in pack content?

2. **Recover verified procedures**

   For each reusable result that took substantial troubleshooting, recover the smallest working procedure from the successful execution. Capture the required access and inputs, exact commands or actions, and the result that verified success. Include a failed route only when it helps choose or diagnose the working route. Replace secret values and task-specific identifiers with named inputs and sources for resolving them.

   Find the existing skill or runbook that owns the procedure. If it already covers the verified route, link it. If coverage is missing, preserve the sanitized recipe in the authorized update or in a durable draft at an authorized location. Use `pack-content-craft` for pack edits. Apply the owner surface's update and publication permissions. Keep project state and a pointer to the procedure in memory. If no durable destination is authorized, report that handoff gap.

   Check that a fresh reader can locate the procedure, identify the required inputs, and perform and verify the next step without reopening the transcript. Use read-only checks or existing evidence when rerunning a step would change state. State any prerequisite or verification gap that remains.

3. **Classify findings into two buckets**

   **Memory captures** — items that belong in persistent memory:
   - Strategic context, decisions, project status
   - Known issues and workarounds
   - Observations not yet confirmed as durable
   - Corrections to existing memory content

   **Pack candidates** — items that belong in pack content:
   - Conventions (agent misbehavior corrections → pack rules)
   - Knowledge gaps (missing domain knowledge → pack skills)
   - Workflow friction (repeatable processes → pack workflows)
   - Patterns confirmed across multiple sessions

   Present both buckets. For each finding:
   - Category (convention / gap / friction / correction / success)
   - Description (one sentence)
   - Bucket: `memory` or `pack-candidate`
   - For memory: destination file
   - For pack-candidate: construct type, target pack, observed failure evidence

   MUTATION GATE: Apply standing memory permissions when available. Obtain approval for writes outside the authorized scope. The user may skip, modify, re-bucket, or reprioritize.

4. **Execute approved memory captures**

   For each approved memory item, use the remember workflow:
   - Classify → determine destination → draft → write
   - Keep each capture atomic

5. **Record approved pack candidates**

   For each approved pack candidate, write a TODO entry to persistent memory:
   ```
   ## Pack Candidate: [short name]
   - Construct: [rule | skill | workflow]
   - Pack: [target pack]
   - Evidence: [observed failure from this session]
   - Priority: [user-assigned or default: normal]
   ```

   Queue pack proposals here. When the user also authorizes a source update, apply the procedure-recovery step and use `pack-content-craft` before editing the owning pack.

6. **Rate session quality**

   Based on the full retro, propose a session quality rating:
   - **poor** — largely unproductive, went in circles
   - **okay** — completed goals with notable friction
   - **good** — productive, normal friction
   - **great** — notably productive, minimal friction, clear accomplishments
   - **perfect** — exceptional, everything clicked

   Present the rating with a one-line rationale. User confirms or adjusts.

   If the confirmed rating is **great** or **perfect**, append a row to `~/.config/aipack/memory-bank/reference/session-wins.md`:

   ```
   | <YYYY-MM-DD> | <project> | <one-line summary> | <quality> | <session ref> |
   ```

   - **Project:** working directory (CLI) or workspace/project name (IDE) — whatever identifies the context.
   - **Session ref:** follow save-session's convention for transcript pointers. Record enough to locate the session later — the format depends on the harness (resume command, conversation ID, task title). If no resume mechanism exists, record the harness name and approximate time. The goal is findability, not a runnable command.

   If the file doesn't exist, create it with this template:

   ```markdown
   ---
   name: session-wins
   description: Rolling log of great-or-better sessions captured during session-retro
   type: reference
   ---

   # Session Wins

   | Date | Project | Summary | Quality | Session |
   |------|---------|---------|---------|---------|
   ```

   Add the file to `MEMORY.md` under Reference on first creation.

   MUTATION: Appending to session-wins.md. Show the row. Wait for approval.

7. **Tally pack invocations**

   Scan the conversation for pack-delivered content invoked during this session:
   - Workflow invocations
   - Pack agent dispatches
   - Applied skills
   - Explicitly applied pack rules

   Exclude native tools, injected catalog or rule text, and duplicate records. Update the running tally under the applicable memory permission. Increment the existing row and update Last Used, or add a row for a newly observed resource. State the transcript coverage when records are incomplete.

8. **Summary**

   | Bucket | Count | Action |
   |--------|-------|--------|
   | Verified procedures | | Linked, updated, or drafted at the owner surface |
   | Memory captures | | Written via remember |
   | Pack candidates | | TODOs recorded — execute via knowledge-audit or dedicated session |
   | Session quality | | Recorded if great+ |
   | Deferred | | Noted for future review |

   If pack candidates were recorded, note: "Run knowledge-audit or start a pack-writing session to process these."

## Notes

- Focus on repeatable decisions and working procedures. Keep session chronology in the project record.
- If the session produced 0 findings, that's fine. Not every session has novel learnings.
- Prioritize corrections (wrong memory is actively harmful) over new captures.
