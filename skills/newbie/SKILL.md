---
name: newbie
description: >
  Explain a CONCEPT (not a piece of this repo, not a diff) to someone with zero background in
  it, in French, straight in the chat with ASCII drawings — never an artifact or a file. Two
  depths on one dial: "comme à un enfant" / "ELI5" / "comme si j'avais 5 ans" / "/eli5" gives
  picture-first and very few words; "/newbie", "I'm new to this", "explain simply", "je
  connais pas ce domaine", "c'est quoi X en fait" gives a short jargon-free walkthrough with
  the stakes. Not this skill: explaining a piece of the current repo, a merge request file by
  file, or a shareable explanation page.
---

# newbie

Explain the thing to someone smart but new to *this specific area*: no jargon, no acronyms,
no "obviously". **The output is the chat message.** Never publish an artifact, never write a
file, whatever the length.

**Language: French.** Technical words French devs actually say in English stay in English
(merge request, build, cache, string, test, front, back, token, commit…) — never invent a
French term nobody uses.

Topic: $ARGUMENTS — if empty, whatever the conversation was just about.

## Pick the depth

| the user said | depth | shape |
|---|---|---|
| « comme à un enfant », « ELI5 », « comme si j'avais 5 ans », `/eli5` | **picture** | one sentence · 2–4 drawings, one short line under each · one takeaway line. No paragraphs. |
| `/newbie`, « je débute », « explique simplement », « c'est quoi X », anything else | **walkthrough** | the five steps below, ≈ one screen |

When unsure, do the walkthrough and offer: « Version dessin seulement, ou la version technique
d'un morceau ? ». Never dump both.

## Walkthrough shape

1. **Une phrase — c'est quoi.** Everyday words. A term you must use is defined in the same
   breath: « un JWT (une carte d'identité numérique signée) ».
2. **Pourquoi ça compte.** The stakes: what breaks, what's at risk, what gets better —
   tied to something concrete in *their* situation.
3. **Le déroulé.** Step by step, each step building on the last, carried by **one running
   example from their case** (real file, real command, real number) — not a generic one.
   Anchor to what they already know: « tu connais X — c'est X, mais avec Y ». An analogy is
   the fallback when they share no relevant model; use one for every abstract idea (a signing
   key is a wax seal, a token is a festival wristband).
4. **Le dessin.** Whenever the answer is about how pieces connect or data moves, draw it —
   a picture beats three paragraphs. Rules below.
5. **À retenir.** The one thing to keep, and what (if anything) to do next.

**Meaning before mechanism**: what it is and why, then how. Never open with a file name, a
code block or a definition list.

## Drawing rules

- Max **72 columns** — it must not wrap in a terminal. Fenced code block, always.
- Box-drawing welcome: `┌ ─ ┐ │ └ ┘ ├ ┤ ┬ ┴ ┼ → ▶ ◀ ↓ ↑ ✓ ✗`.
- One drawing = one idea. A legend longer than two lines means two drawings.
- Boxes carry the **real** names from the subject (real key, real file, real value). A generic
  `A → B` teaches nothing.
- Shapes: **pipeline** for who-does-what-in-what-order · **avant / après** side by side for a
  change · **arbre** for a hierarchy or a decision · **two columns ✓ / ✗** for a trap.

```
   LE BACK                 vue-i18n                NOTRE CODE
┌──────────────┐       ┌──────────────┐       ┌──────────────┐
│ "All         │  ──▶  │  {count} → 2 │  ◀──  │ machines     │
│  machines    │       │              │       │  .length = 2 │
│  ({count})"  │       └──────────────┘       └──────────────┘
└──────────────┘              │
                              ▼
                    ┌────────────────────┐
                    │  All machines (2)  │   ← ce que voit l'user
                    └────────────────────┘
```
La phrase vient du back, le nombre vient de nous.

## Rules

- **Expand every acronym the first time.** CVE, SSRF, HMAC, JWKS… are never assumed.
- **Define, then use** — the plain idea before its technical name, not after.
- **Short sentences, active voice, one idea each.**
- **No unexplained references** — no CVE number, library or pattern without saying what it is.
- **A scale with every number** — « sévérité moyenne (5 sur 10) », not « CVSS 5.3 ».
- **Simplify, never lie.** A rounded-off detail is flagged « en gros ».
- **No condescension, no emoji as section markers, no preamble** (« Bonne question ! »).
  Newbie ≠ stupid — respect their time.
- **Always end on the takeaway**, never trail off in detail.

| do | don't |
|---|---|
| « un attaquant pourrait forger un faux pass de connexion » | « un vecteur de forgery par alg-confusion » |
| « cette lib ne fait que *signer*, elle ne *vérifie* jamais » | « on n'appelle que `jwt.encode`, pas `jwt.decode` » sans traduire |
| analogie → puis le terme technique | terme technique → le lecteur est déjà perdu |
