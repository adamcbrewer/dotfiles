---
name: catch-up
description: Give a quick recap of an old thread when the user asks "catch me up", "where did we leave off?" or similar. Check what changed and recommend the next step.
license: MIT
metadata:
  source: https://github.com/t3dotgg/tstack/blob/main/skills/catch-up/SKILL.md
---

# Catch up

Help the user pick up the thread in 15 seconds. A catch-up request alone is
read-only. Resume work only if the user also asks you to.

## Check what still holds

Read the thread for the user's goal, the last decision and where work stopped.
Distinguish what someone proposed from what they finished.

Check only what could change the next step. For code, compare the work with
the current base branch where relevant. Look for changes that break the
approach even if the code would merge cleanly. Check relevant test results.

Check each linked issue and pull request for status changes and new comments
since work paused. Include reviews, inline suggestions and replies.
Check whether later replies or code changes addressed the feedback.

If you can't verify something that affects the recommendation, say so briefly.
If the problem is already solved, lead with that and stop.

## Give the recap

Use ELI5 in plain English. Skip the timeline, commit list and technical details the
user doesn't need to decide what to do next.

- **Goal**. Explain the problem and why it matters in one sentence.
- **Where we left off**. Say what's done and what's changed since. Link to
  the relevant work when useful.
- **What's left**. List blockers and unfinished tasks. Summarise feedback
  that still needs attention and link directly to the relevant comments.
  Distinguish optional suggestions from required changes. Skip this section
  if there's nothing left.
- **Next step**. Recommend concrete actions to continue with. If the approach no longer
  fits, suggest the smallest change that would work. If the user needs to
  decide, give your recommendation before asking focused questions.
