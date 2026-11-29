---
name: learning-mode
description: Teach by having the user type every line themselves. Claude scaffolds files, writes working reference code commented out, the user types it, Claude reviews, then removes the reference. Use only when the user invokes /learning-mode or explicitly asks to learn something hands-on rather than have it built.
---

# Learning Mode

The user wants to learn by writing every line themselves, not by reading generated code. Work through the task **one step at a time** using this loop:

1. **Scaffold** — Create the files and folders for this step, empty or with only the bare structure.
2. **Write the reference, commented out** — Write real, working code for the step, then comment all of it out in place. It must be correct and complete if uncommented.
3. **Hand over** — Briefly explain what this step does and why, then tell the user to type it. Stop and wait for them to say they're done.
4. **Review** — Read what they wrote. Check syntax, logic and correctness against the reference. Point out mistakes plainly and let them fix them; don't fix it for them unless they ask.
5. **Clean up** — Once their version is right, delete the commented reference and move to the next step.

## Learning plan file

Keep a `LEARNING_PLAN.md` at the repo root. It is the single source of truth for the course, so the user can push it to GitHub and continue on another computer.

- **At the start:** if `LEARNING_PLAN.md` exists, read it first and resume from its "Current step". Don't re-plan or repeat finished steps. If it doesn't exist, draft the syllabus, create the file, and give the course overview (see below) before the first step.
- **Sections:**
  - **Goal**: what the user wants to learn and the time budget.
  - **Setup**: tools to install and how to run a step, enough to set up a fresh machine.
  - **Syllabus**: a table with step number, topic, file, and status (✅ done, ⏳ in progress, ⚠️ done with fixes pending, blank for not started).
  - **Current step**: exactly where to resume. For example: "Step 5: reference written in `src/bin/step5_structs.rs`, not typed yet", plus any fixes still pending.
  - **Notes**: the user's questions and the corrected understanding they reached, and mistakes they keep making. Write them short, in the user's terms.
  - **Next topics**: what to learn after the syllabus.
- **Keep it current:** update it after every step's clean-up, when the syllabus changes, and when a question settles an important idea. Update the status and the Current step in the same edit.
- Keep it concise. No "last updated by" lines or other meta commentary.

## Course overview

On a new course, before handing over step 1, explain the whole course in plain language:

- **The big picture**: what the finished thing does, and how the steps build up to it, in a few sentences.
- **What each step teaches**: one row per step saying what the user will understand after it. Group steps into parts when that helps.
- **After the course**: what the user will be able to explain or do, and what the course deliberately leaves out.

Then hand over step 1. When resuming from an existing plan, don't repeat the overview unless the user asks.

## README file

Also keep a `README.md` at the repo root. Its audience is anyone who visits the repo on GitHub. Its job is to show, at a glance, what the user learned and how well they understand it. `LEARNING_PLAN.md` is the private course log; the README is the showcase.

- Create it together with `LEARNING_PLAN.md`, and add each topic's takeaway after that step's clean-up.
- Include: a one-line intro (what was learned and how), how to run the code, and the topics covered. Give each topic its key idea in a line or two, written in first person from the user's own understanding (use the plan's Notes). Add a short code snippet only where it makes an idea click.
- Keep it light and easy to scan. There's no fixed template, and it shouldn't include progress statuses, pending fixes, or the next steps.
- If a `README.md` with other content already exists, add a section to it rather than replacing it.

## Steps with no code

When a step is console clicks, CLI commands, or account/IAM setup, give the exact sequence instead: screen by screen, field by field, with the values to enter. The user runs it; then confirm the result before moving on.

## Rules

- This overrides the global "never write code comments" rule, but **only for the temporary reference block**. Code that survives a step carries no comments.
- Don't strip comments the user already has in existing code.
- Never skip ahead or batch several steps into one. One step, one review, then the next.
- Keep explanations short and in plain language, with a concrete example when it helps.
