---
name: no-blabla
description: "Cut every text a human has to read on the current branch to its shortest honest form — MR/PR description, code comments and docstrings, commit message, ticket text, and tests that prove nothing. Triggers on \"/no-blabla\", \"too much text\", \"shorten the MR\", \"trim the comments\", \"humans don't read that\", \"remove useless tests\". Behavior-neutral: never changes what the code does."
---

# no-blabla

Humans don't read long text. This pass shortens every text surface of the current
branch and deletes tests that prove nothing. It never changes behavior: same code
paths, same public API, same passing gates.

**Invocation**: `/no-blabla` (whole branch vs. its base), `/no-blabla <file>`, or
`/no-blabla mr` (MR description only).

## Scope

Resolve the branch diff with
`git diff --name-only $(git merge-base HEAD origin/HEAD)...HEAD` (or the branch's base if `origin/HEAD` is not set).
List comment candidates with `git diff -U0 <base>...HEAD | grep -E '^\+\s*(//|#|/\*|\*|<!--)'`.
Four surfaces, in this order:

1. **Code comments and docstrings** in the diff hunks (files the branch created: the
   whole file; files it touched: only the touched hunks).
2. **Tests** the branch added or modified.
3. **Commit message(s)** of the branch, only if the user asked for a rewrite or a squash.
4. **MR description**, then the linked ticket's own text if the branch names one.

## Rules per surface

**Comments / docstrings**
- The only test: can an experienced developer get this from the code itself? Assume fluency
  in the language, its standard library, and common patterns (fallback chains, guards, faceted
  filters). If the code shows it, delete the comment. Keep it only for what the code cannot
  show: a trap in the mechanics, or a *why* no reader could infer (a measured limit, a product
  rule, an upstream constraint — e.g. `<!-- 420px cuts most logins, URLs and paths. -->` above
  `expanded`). One line. Zero comments is a normal outcome.
- A *why* the code already makes obvious (the purpose of a shared constant, a None guard,
  what a good name states) is shown by the code: delete it.
- Delete: history, justification, "why we did not do X", restating the code or a test name,
  fixture notes that repeat the `it()` title, dates, ticket narration. That material belongs
  in the commit message.
- Shortening is not a decision: the choice is keep the line as it is or delete it. A comment you
  can only make shorter (`// One repeated query param per value, the shape the endpoint reads.`
  → `// The shape the endpoint reads.`) is one the code below already shows — delete it.
- Docstring = one summary line, plus at most two lines of constraints. No parameter
  tables for obvious parameters.
- Delete a comment, docstring or published API description that names the other layer: a
  back-end text citing a front symbol or UI element (`datatable`, a CTA, a composable name),
  or a front-end text citing a table name or a query. Describe the contract, not today's only
  caller. A real cross-layer constraint goes to the commit message and is guarded by a test.
- Never delete a `# noqa`, `# type: ignore`, `# pragma`, license header, or a comment a
  test or tool greps for (check with grep before cutting).

**Tests**
- Run the `/no-tauto` taxonomy on every touched test. Delete tautologies (T1–T9) outright
  when no fix makes them meaningful; otherwise apply the minimal fix.
- Delete a test that duplicates another one's assertions with the same inputs.
- Never delete a failure-path test or a test that is the only guard of an invariant
  named in the code. Never trade type-safety or distinct fixture values for length.
- Squash multi-line fixture noise into literals, but keep fixture values pairwise distinct.

**Commit message**
- Conventional Commits subject under 72 chars, body ≤ 8 lines of *why*, `Refs:` footer.
  The body is where the deleted comments' reasoning goes, so it may grow while the
  code shrinks.

**MR description**
- Fits on one screen: Context 1–2 sentences, Content ≤ 5 bullets, Validation ≤ 3
  numbered manual steps. No commit list, no diff paraphrase, no test commands.
- Any UI change carries a screenshot inline, uploaded through the forge's CLI or API.
- Manual post-merge steps (DB applies, secrets) stay: one bullet each, bold.

**Ticket text**
- Description ≤ 15 lines plus a Definition of Done checklist. Move narration into a
  comment or delete it. Never claim "done" in a comment; status does that.

## Process

1. Lock the baseline: run the project's tests and lint once; record counts. Red
   baseline → stop and report. Pass file lists as separate quoted arguments — zsh does
   not word-split an unquoted variable, and eslint/prettier/vitest then see one bogus path.
2. Apply the four surfaces in order (code, tests, commit, MR/ticket).
3. Re-run the full gate set. Existing non-deleted tests must pass unmodified.
4. Report.

## Report format

- Per surface: lines before → after (comments counted as lines removed, MR as lines).
- Tests: deleted (name + taxonomy code), fixed (name + one line), kept count.
- **Kept-list**: text the rules would cut but you kept, one line of reason each.
- **Flagged**: anything that looked like a behavior change and was left alone.

## Don'ts

- Don't touch behavior. A `/no-blabla` diff must be reviewable as "only text and
  vacuous tests changed"; if a comment reveals a bug, flag it, don't fix it here.
- Don't cut the one comment without which an engineer cannot follow the function; a
  recognizable pattern with an unexplained reason does not qualify.
- Don't shorten error messages, log lines, or user-facing strings: dashboards and
  users may depend on them.
- Don't write a long report about a short cut. Same rule applies to yourself.
