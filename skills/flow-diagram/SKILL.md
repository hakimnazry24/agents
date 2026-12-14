---
name: flow-diagram
description: Draw a plain-text box-and-arrow diagram of how a system flows, in the chat. By default it shows the flow touched by the commits or changes made in this session (or a named PR, branch or ticket), with new and changed parts marked; when the user asks for an overview or the big picture, it draws the whole system at a higher level. Use when the user asks to "draw a diagram", "show the flow", "diagram this", "visualise how it works", "show me in a diagram", or invokes /flow-diagram — in any project.
---

# Flow diagram

Draw the flow as a text diagram in a code block in the chat, so the user can see how data or control moves through the system. Two modes:

| Mode | When | What it shows |
|---|---|---|
| **Change** (default) | "draw a diagram" with no scope, or a named commit, PR, branch or ticket | The path the change touches, one box per real step, new and changed parts marked, one worked example carried through |
| **Overview** | "overview", "big picture", "whole system", "end to end", "how does X work overall" | One box per stage or service, no example values, a marker on where the current work sits |

If the scope is unclear, use Change mode for the work in this session and say so in one line under the diagram.

## 1. Find what to draw (never from memory)

- **Change mode:** list the commits in scope: this session's commits, or `git log origin/main..HEAD`, or the named PR's commits (`gh pr view <n> --json commits`), or the diff of a branch. If nothing is committed yet, use the planned or uncommitted change and say so. Read the changed code and the code just before and after it, so the order of steps and the branches are right.
- **Overview mode:** read the entry points, the job/queue or step list, and the docs for that area. Fetch the latest main first (`git fetch origin main`, read from `origin/main`).
- Note for each step: what goes in, what decision is made, what comes out. Note every outcome branch (match / no match / error / skipped), not just the happy path.
- Note real numbers from the work (counts, amounts, dates) for the worked example in Change mode. Mark anything you inferred rather than read in the code.

## 2. Draw it

Format:
- One ```` ```text ```` code block per diagram. No Mermaid or other markup that needs rendering, unless the user asks for it.
- Box-drawing characters: `┌ ┐ └ ┘ ─ │ ├ ┤ ┬ ┴ ┼` for boxes, `▼ ▲ ► ◄` for arrow heads.
- Max width about 100 characters, so it fits the editor without wrapping.
- Main flow runs top to bottom. Inputs that arrive side by side sit next to each other and join with an arrow into the step that combines them.
- A decision splits into labelled branches (`EQUAL`, `DIFFERENT`, `NONE`), each ending in a clear outcome box.
- Boxes in the same column have the same width; every border line lines up. Check each line before sending: count the characters if needed, and fix any ragged edge.

Content:
- Box labels in plain words ("Keep refund payouts", "Compare on same date"), not function, file or table names. Add code names only if the user asks.
- **Change mode:**
  - Mark new parts with `◄─ NEW`, changed parts with `◄─ CHANGED`, removed parts with `◄─ REMOVED`. Leave untouched parts unmarked.
  - Carry one worked example through the boxes (e.g. `sum = 120.00`, `gap = 30.00`, `→ row 4 found`), using real values from the work.
  - Put counts on outcomes when known (e.g. `15 days`, `4 days`).
  - After the main diagram, add a small second diagram titled "Where this sits in the whole run": the system's stages in one or two rows, with the new or changed stages marked.
- **Overview mode:**
  - One box per stage, service or queue; group minor steps into one box.
  - No example values.
  - Mark where the current work sits with `◄─ (this work)` when there is current work.
- Things outside the main path (cleanups, guards, retries, gates) go in one-line notes under the diagram, or a small side box, not mixed into the main flow.
- More than about 15 boxes: split into several diagrams, each with a one-line title, rather than one crowded one.

## 3. Around the diagram

- One heading line before the diagram naming what it shows (e.g. "Refund matching for one day (new step)").
- After it, at most three short lines: what did not change, and anything inferred or not yet verified.
- No recap of the work, and no list of files.

## Example (Change mode)

```text
 ┌──────────────────────────────┐        ┌──────────────────────────────┐
 │ Orders file                  │        │ Payments file                │
 │ refund rows       ◄─ NEW     │        │ refund payouts    ◄─ NEW     │
 └──────────────┬───────────────┘        └───────────────┬──────────────┘
                ▼                                        ▼
 ┌──────────────────────────────┐        ┌──────────────────────────────┐
 │ sum(refund amount)           │        │ payout on that date          │
 │   = 120.00                   │        │   = 150.00                   │
 └──────────────┬───────────────┘        └───────────────┬──────────────┘
                └──────────────► compare on same date ◄──┘
                                         │
        ┌────────────────────────────────┼──────────────────────────────┐
        ▼                                ▼                              ▼
 ┌──────────────┐               ┌──────────────────┐          ┌───────────────────┐
 │ EQUAL        │               │ DIFFERENT        │          │ NO ROWS           │
 └──────┬───────┘               │ gap = 30.00      │          └─────────┬─────────┘
        ▼                       └────────┬─────────┘                    ▼
 ┌──────────────┐                        ▼                    ┌───────────────────┐
 │ MATCHED      │               ┌──────────────────┐          │ UNMATCHED         │
 │ (15 days)    │               │ REVIEW SCREEN    │          └───────────────────┘
 └──────────────┘               │ (4 days)         │
                                └──────────────────┘
```
