---
name: newbie
description: >
  Explain a CONCEPT (not a piece of this repo, not a diff) to someone with zero background in
  it, in the user's language, straight in the chat with ASCII drawings, never an artifact or a
  file. Two depths on one dial: "like I'm five" / "ELI5" / "comme à un enfant" / "/eli5" gives
  picture-first and very few words; "/newbie", "I'm new to this", "explain simply", "what is X
  actually", "je débute", "explique-moi simplement", "c'est quoi X en fait" gives a short jargon-free walkthrough with the stakes. Not
  this skill: explaining a piece of the current repo, a merge request file by file, or a
  shareable explanation page.
---

# newbie

Explain the thing to someone smart but new to *this specific area*: no jargon, no acronyms,
no "obviously". **The output is the chat message.** Never publish an artifact, never write a
file, whatever the length.

**Language: the user's.** Answer in the language they wrote in. Technical words that developers
in that language actually say in English stay in English (merge request, build, cache, string,
token, commit…): never invent a local term nobody uses.

Topic: what the user asked about. If they named nothing, whatever the conversation was just about.

## Pick the depth

| the user said | depth | shape |
|---|---|---|
| "like I'm five", "ELI5", "comme à un enfant", `/eli5` | **picture** | one sentence · 2–4 drawings, one short line under each · one takeaway line. No paragraphs. |
| `/newbie`, "I'm new to this", "explain simply", "what is X", anything else | **walkthrough** | the five steps below, ≈ one screen |

When unsure, do the walkthrough and offer, in their language: "Drawings only, or the technical
version of one part?". Never dump both.

## Walkthrough shape

Write the step titles in the user's language.

1. **What it is, in one sentence.** Everyday words. A term you must use is defined in the same
   breath: "a JWT (a signed digital ID card)".
2. **Why it matters.** The stakes: what breaks, what's at risk, what gets better, tied to
   something concrete in *their* situation.
3. **How it works.** Step by step, each step building on the last, carried by **one running
   example from their case** (real file, real command, real number), not a generic one.
   Anchor to what they already know: "you know X; this is X, but with Y". An analogy is the
   fallback when they share no relevant model; use one for every abstract idea (a signing key
   is a wax seal, a token is a festival wristband).
4. **The drawing.** Whenever the answer is about how pieces connect or data moves, draw it:
   a picture beats three paragraphs. Rules below.
5. **The takeaway.** The one thing to keep, and what (if anything) to do next.

**Meaning before mechanism**: what it is and why, then how. Never open with a file name, a
code block or a definition list.

## Drawing rules

- Max **72 columns**, so it does not wrap in a terminal. Fenced code block, always.
- Box-drawing welcome: `┌ ─ ┐ │ └ ┘ ├ ┤ ┬ ┴ ┼ → ▶ ◀ ↓ ↑ ✓ ✗`.
- One drawing = one idea. A legend longer than two lines means two drawings.
- Boxes carry the **real** names from the subject (real key, real file, real value). A generic
  `A → B` teaches nothing.
- Shapes: **pipeline** for who-does-what-in-what-order · **before / after** side by side for a
  change · **tree** for a hierarchy or a decision · **two columns ✓ / ✗** for a trap.

```
   THE BACK END            vue-i18n                OUR CODE
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│ "All         │  ──▶  │  {count} → 2 │  ◀──  │ machines     │
│  machines    │       │              │       │  .length = 2 │
│  ({count})"  │       └──────────────┘       └──────────────┘
└──────────────┘              │
                              ▼
                    ┌────────────────────┐
                    │  All machines (2)  │   ← what the user sees
                    └────────────────────┘
```
The sentence comes from the back end, the number comes from us.

## Rules

- **Expand every acronym the first time.** CVE, SSRF, HMAC, JWKS… are never assumed.
- **Define, then use**: the plain idea before its technical name, not after.
- **Short sentences, active voice, one idea each.**
- **No unexplained references**: no CVE number, library or pattern without saying what it is.
- **A scale with every number**: "medium severity (5 out of 10)", not "CVSS 5.3".
- **Simplify, never lie.** A rounded-off detail is flagged "roughly".
- **No condescension, no emoji as section markers, no preamble** ("Great question!").
  Newbie ≠ stupid: respect their time.
- **Always end on the takeaway**, never trail off in detail.

| do | don't |
|---|---|
| "an attacker could forge a fake login pass" | "an alg-confusion forgery vector" |
| "this library only *signs*, it never *checks*" | "we only call `jwt.encode`, not `jwt.decode`" without translating |
| analogy → then the technical term | technical term → the reader is already lost |
