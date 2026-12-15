---
name: no-tauto
description: Use when asked to check, audit, or review tests for tautologies, vacuous assertions, tests that "always pass", tests that test the mock instead of the code, self-fulfilling assertions, assertions that mirror the implementation, or tests that exercise a framework/library/shared helper instead of the project's own code. Triggers on "/no-tauto", "check for tautologies in the tests", "are these tests actually testing anything", "do these tests prove anything", "are we testing things that are not us".
---

# no-tauto

## Overview

A **tautological test** passes no matter what the production code does — it proves nothing. It looks green, inflates coverage, and hides the bug it was supposed to catch. `no-tauto` finds these tests, explains *why* each one is vacuous, and offers a concrete fix.

**Core principle: a test earns its place only if a plausible bug in the code under test would make it fail.** If you can't name a code change that would turn the test red, it's a tautology.

**Second principle: the code under test is *ours*.** A test that only goes red when a UI framework, a validation library, Intl, an ORM, or a shared helper from another package misbehaves is testing someone else's code. Those projects have their own suites; ours should stop at the line we own — the prop we pass, the option we set, the value we map — not what the dependency does with it.

## Scope (what to scan)

- **Default:** only the test files changed on the current branch vs. its base. Run `git diff --name-only $(git merge-base HEAD origin/HEAD)...HEAD` (or the branch's base if `origin/HEAD` is not set), filtered to test paths; fall back to `git diff --name-only` (unstaged) if that's empty.
- **If the user passes a path/dir as an argument:** scan exactly that, no default sweep.
- **If the user says "whole suite" / "everything":** scan all test files, and warn it'll be noisier.

Read each changed test in full (setup, fixtures, mocks, assertions) — a tautology often lives in the gap between the setup and the assertion, not in one line.

## The tautology taxonomy

Evaluate every assertion against these. Most real tautologies are T1–T4.

| # | Smell | Example | Why it's vacuous |
|---|-------|---------|------------------|
| **T1** | **Tests the mock** | `mock.get.return_value = 5` … `assert svc.fetch() == 5`, where `fetch` just returns `mock.get()` | Asserts the stub you set, not the code's behavior. Passes even if `fetch` is `return self.get()` deleted. |
| **T2** | **Mirrors the implementation** | code returns `a + b`; test asserts `result == a + b` (recomputed) | Expected value re-derives via the same logic. A wrong formula in both stays green. Use a **literal** expected value. |
| **T3** | **Self-fulfilling setup** | `monkeypatch.setattr(o, "x", 7)` … `assert o.x == 7` | Asserts the value you just set. Tests `setattr`, not the code. |
| **T4** | **Can't-fail assertion** | `assert result is not None` on a function that can't return None; `assert status in range(600)`; `assert len(x) >= 0`; `assert True` | The condition is true for every possible code path. |
| **T5** | **Constant wired to itself** | `from mod import LIMIT` … `assert obj.page_size == LIMIT` | Both sides come from the same source; renaming the constant changes both. Assert the literal (`== 100`). |
| **T6** | **No behavioral assertion** | calls the function, only asserts "no exception" while the docstring claims it checks a *result* | Doesn't verify the thing it claims to. (Fine for a genuine smoke/"doesn't raise" test — judge by intent.) |
| **T7** | **Identity round-trip** | `assert f(x) == f(x)`; `assert sorted(a) == sorted(a)` | Comparing a value to itself. (A real round-trip `decode(encode(x)) == x` is **not** this — it's valid.) |
| **T8** | **Assertion-free dead setup** | elaborate fixture/mock that no assertion ever touches | Not a passing tautology, but a tell that the test forgot to assert on what it set up. Flag as a related smell. |
| **T9** | **Tests the framework, not us** | `expect(wrapper.find('.v-skeleton-loader').exists())` after passing `loading=true`; a Zod schema spec that checks `z.coerce.date()` parses an ISO string; `assert dict(a, **b) == {...}` | The only code that could break it belongs to the UI framework, the validation library, the stdlib, or a shared helper another package owns and tests. Our contribution is one prop, one option, one call — assert *that* (the prop value, the call arguments, the mapped field), or drop the test. |

## Process

1. Resolve scope (above). List the test files you'll examine; if none changed, say so and stop.
2. For each test function, identify: what's mocked/stubbed, what's set up, and every assertion.
3. For each assertion, ask **"name a realistic bug in the code under test that flips this to red."** If you can't → tautology; classify it (T1–T8).
   Then ask **"and is that bug in *our* code?"** If the only thing that could flip it is a dependency (framework rendering, library parsing, a shared helper from another package, the runtime's locale data) → T9. Trace each asserted value back to its source: a fixture literal we mapped is ours; a class the UI framework adds, a date the validation library coerces, a string Intl formats is theirs.
4. Watch for the cross-line traps: an expected value computed from the input the same way the code computes it (T2), and an assertion whose value traces back to a `return_value`/`setattr` rather than to real code (T1/T3).
5. Produce the report. Then offer fixes and apply the approved ones.

## Report format

For each finding:

```
tests/unit/foo_test.py:42  test_widget_total  [T1 tests-the-mock]
  Asserts svc.fetch() == 5, but 5 is the stubbed return_value; fetch() just
  passes it through. Deleting fetch's logic keeps this green.
  Fix: stub the dependency with a realistic input and assert the
       transform fetch is supposed to apply (e.g. rounding, filtering).
```

End with a one-line verdict: `N tautologies, M smells across K tests` — or `No tautologies found — every assertion can be broken by a realistic code change.` Don't manufacture findings; a clean file is a valid, valuable result.

## Fixing

After the report, propose the minimal edit per finding and apply the ones the user approves. A good fix makes the test **fail against a deliberately broken version of the code** — if you can, sanity-check by imagining (or briefly making) that break. Prefer:

- T1/T3 → assert the code's *output transform*, not the stubbed input; feed a value the code must change.
- T2 → replace the recomputed expected with a hand-computed literal.
- T5 → assert the literal, not the imported constant.
- T4/T6 → assert the actual post-condition the test name promises.
- T9 → assert at the boundary we own: the prop passed to the child (in Vue Test Utils, `findComponent(Child).props('loading')`), the arguments of the call, the field mapping — or delete the test when the boundary is a one-liner not worth a test. Never re-test a dependency's documented behaviour.

## Common mistakes (don't over-flag)

- **A literal expected value is good, not suspect** — `assert total == 7` for `2+5` inputs is exactly right (T2's fix), not a tautology.
- **Valid round-trips** (`decode(encode(x)) == x`) and **valid "doesn't raise" smoke tests** are legitimate — judge by whether a bug could break them.
- **Mock-based tests aren't automatically T1** — they're only tautological when the assertion is the stubbed value passing straight through untouched.
- **Don't rewrite passing, meaningful tests** for style. `no-tauto` targets vacuity, not taste.
- **Rendering through a framework isn't automatically T9** — a component test that mounts with the UI framework and reads our `data-test` cells is testing our template wiring; it only becomes T9 when the asserted value itself is produced by the dependency (its CSS class, its coerced type, its formatted string) and we merely forwarded an input.
