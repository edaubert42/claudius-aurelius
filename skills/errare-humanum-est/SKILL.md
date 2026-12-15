---
name: errare-humanum-est
description: Fix at the source every mistake made in this session so it cannot happen again — find the root cause of each, apply the fix where the mistake is born (the project's code via an issue, a skill, a script, a data file, a memory rule), and log it in the errors ledger. Use on "/errare-humanum-est", "learn from your mistakes", "don't make that mistake again", "fix it at the source", "retiens tes erreurs", "ne refais pas cette erreur", "règle ça à la source", and at the end of any long batch of work.
---

# Errare humanum est, perseverare diabolicum

Noting a mistake is not enough. A mistake is closed only when what produced it is changed, so that the same mistake **cannot** happen again, whoever runs the next session.

## 1. List the mistakes

Go through the session and list every mistake, including the ones already fixed by hand:
- a tool call that failed or was refused;
- a result that came out wrong: a file, a value, a text, a name;
- each time the user corrected me, or a step was redone;
- a rule that was broken (the project's instructions, a memory, a skill).

## 2. Find the root cause of each

Ask "why?" until you reach the thing that produced the mistake, not the symptom. Read the code, the skill or the data involved; reproduce the mistake if you can. Classify the cause:

| Cause | Fix at the source |
|---|---|
| A bug or a silent fallback in the project's code | An issue with acceptance criteria and a failing case, written under the project's own rules (labels, test data, questions to the owner). A one-line fix on the current branch can be done directly. |
| A step the code should do but leaves to me (a check, a lookup) | An issue to move that step into the code (a gate, a validation, a refusal), so it no longer depends on my memory |
| A missing or wrong instruction in a skill | Edit that skill's SKILL.md now, at the step where the mistake happens |
| A wrong or missing value in the user's data or config | Fix that file now, and commit it if it is versioned |
| My own working habit (tool usage, order of steps) | A rule in the project's instructions or in my memory, with why and how to apply it, or update the rule that covers it |

Prefer the fix highest in this order: code that makes it impossible > a check that blocks it > a skill instruction > a memory. Use a memory only when nothing above can apply.

## 3. Apply the fixes

- Do every fix that lives on this machine now (skills, data, memory).
- Issues, commits and pushes: draft them, then ask the user before opening or pushing anything, unless they already said yes to it.
- Check that each fix holds: reread the edited skill step, rerun the check or the loader that reads the fixed data, link the issue.

## 4. Log it

In an `errors-ledger.md` file kept next to my memory for this project, one line per mistake:

`- YYYY-MM-DD — what went wrong → root cause → fix (skill X step Y / issue #N / data key / memory Z) [status: fixed | issue open | interim check]`

- Already in the ledger? Then the earlier fix did not hold. Do not add a duplicate: go one level higher in the order above, and update the line.
- While an issue is open, the line also carries the interim manual check, which must be applied until the issue is merged. When the issue is merged, mark it `fixed`.

## 5. Report

In the user's language, short: for each mistake, its cause and the fix applied (with a link). Then what is still open, and the questions for the user, if any.

## Rules

- Facts only: what happened, with no excuses.
- No private data in the ledger or in issues: write "the phone", "the client", and use invented names in issues.
- Keep the ledger short: once a line is `fixed` and has held for 2 weeks, remove it.
