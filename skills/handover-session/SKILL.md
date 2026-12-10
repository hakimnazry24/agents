---
name: handover-session
description: Write a handover document for the current work and a short paste-ready message, so the work can continue in a new session or in this same session after compaction without losing context. Use when the user invokes /handover-session or says "handover", "hand over this session", "prepare a handoff", "I want to continue in another session" or "save everything before compaction" — in any project or kind of session.
---

# Handover session

Capture everything needed to carry on the current work, in a file any session can read, then give the user one short message to paste into the next session (or into this one after compaction).

## 1. Gather the state

Go through the whole conversation (and the summary, if it was compacted) and collect:

- **Goal**: what the user is trying to achieve, in their words, and the agreed plan (numbered steps), marking which are done.
- **Current state**: what exists right now (files, branches, PRs, tickets, records, settings), with exact ids, names and counts. Check live state where it's cheap (git status, an API read) instead of trusting memory.
- **In progress / next step**: the exact next action, and anything running in the background (what it does, how to check it, what to do when it finishes).
- **Waiting on the user**: open questions, approvals, things only they can do.
- **Decisions and preferences** the user gave this session, with the reason when they said one. Include corrections they made to your work.
- **Hard rules**: anything the user said must never happen (environments not to touch, read-only systems, what needs their OK first).
- **Findings**: facts that took effort to establish (causes, mechanisms, measurements). Mark each as verified (how) or inferred.
- **Where things are**: paths to scripts, data, outputs, documents; URLs; how to run or resume each script.
- **Access**: what credentials or sign-ins are needed and where they are kept. Never write a secret's value. Say "ask the user for X" if it lives only in the chat.
- **Gotchas**: things that broke or surprised you, and the workaround.
- **Owed to the user**: reminders or follow-ups you promised.

## 2. Make it durable

- Files in a scratchpad or temp folder can disappear. Copy any script or result file the next session needs to a durable folder, next to the handover document, and point to the new path. Strip secrets first.
- If an existing handover document for this same work exists, update it in place (status first) instead of writing a second one.

## 3. Write the handover document

- Location: the project's own docs/notes folder if the work already has one. Otherwise `~/.claude/handoffs/<YYYY-MM-DD>-<short-topic>.md`. Create the folder if needed.
- Structure, in this order, with short headings:
  1. Goal and plan (done / next marked)
  2. Hard rules
  3. Current state (exact ids, counts, dates)
  4. Next step, background tasks and what is waiting on the user
  5. Findings (verified vs inferred)
  6. Where things are (paths, scripts with how to run them, links)
  7. Access (where credentials are, never values)
  8. Gotchas
  9. Owed to the user
- Use absolute dates and times with the time zone. Plain language, bullets, tables for lists of items. No conversation narrative.
- Check the document for secret values (grep for any key or token seen in the session) before finishing.

## 4. Update memory

If the session has a persistent memory directory, add or refresh one memory entry pointing to the handover document path and the one-line current status, following that memory's rules. Don't copy the whole document into memory.

## 5. Reply to the user

Reply with:

1. The document path, one line.
2. A paste-ready message in a code block, written to the next session, 5–10 lines:
   - what work to pick up, and "read <path> first";
   - the hard rules in one line;
   - the current state in one line;
   - the next step, and whether to ask the user before doing it;
   - what to ask the user for (e.g. a key given in chat);
   - reminders owed.
3. Anything still open, one line each.

The message must make sense with no other context, because it may be pasted into a fresh session.
