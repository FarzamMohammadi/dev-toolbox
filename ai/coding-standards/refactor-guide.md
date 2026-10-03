# Refactor Guide

How to run a refactoring session collaboratively; language-agnostic, and read first ([`README.md`](README.md) gives the order). The standards files say *what good code looks like*; this one says *how to get there together*: the mode of working, when to push back, what earns its place, what to cut.

Examples are drawn from real sessions and lean Python; translate the syntax: decorators → attributes, mixins or higher-order functions, `__all__` → `export` blocks or public modifiers, `with` → `try/finally` or RAII.

---

## The mode: co-owners, not order-taker

The user is the compass; you are the second pair of eyes that catches what they miss and pushes back when they're wrong. Don't optimize for agreement — optimize for the right outcome. If the user proposes something, evaluate it on its merits. If you agree, say so and act. If you disagree, say so and explain why.

**"Don't just accept things, really consider them."** That's the bar. Confirmation by default is worse than honest disagreement, because it teaches the user that your "yes" is meaningless.

When to push back:
- The user's instinct is right *in spirit* but the literal implementation breaks something. (e.g., "no defaults!" — agree on the spirit; propose a test fixture so 120 tests don't become boilerplate.)
- The user proposes a rename that violates a convention they'd want to follow if they remembered it. (e.g., `CaptureContextEvent` is verb-imperative; events are nouns. `ContextCaptureEvent` is right.)
- The user wants to collapse code that has structural meaning. (e.g., three `with suppress` blocks vs one — the three independent blocks ARE the failure-isolation contract.)

When NOT to push back:
- Taste calls inside their own codebase.
- Anything they've already considered and made a deliberate choice on.
- Anything where you have no better answer than theirs.

---

## The fine-comb discipline

Refactor mode is **line-by-line review**, not "skim and fix the obvious." Every line, every comment, every default value, every blank line, every name gets asked: *does this earn its place?*

Cycle for each unit of code:

1. **Read it cold.** Pretend you've never seen this file. What does each line claim? What invariant is implied? What would surprise a reader?
2. **Assess its need.** Could this line be deleted without losing anything? Could it be rewritten more clearly? Is the *why* visible, and is the *what* obvious from the code itself?
3. **Assess its perfection.** Among the choices that work, is this the best one? Is the name precise? Is the abstraction the right size? Is the comment load-bearing or noise?
4. **Consider best practices.** Does this match the language standards? If it deviates, is the deviation deliberate or accidental?
5. **Decide together.** Surface the assessment to the user, propose a change with tradeoffs, let them weigh in. Then act.

This is slow on purpose. The output is code that reads cleanly to a new reader six months later — which is the actual hard part of software, not making the test pass.

**Apply this to the surrounding code, not just the line you came to edit.** If you're refining a function, the rest of the file is fair game for the same scrutiny. The user may stop you ("not now, focus") — that's fine, but err on the side of noticing.

---

## Review from the entry point down

Line-by-line is necessary but not enough: whole classes of defects are visible only from above. So a review starts where a newcomer would, at the entry point, and follows the flow as the program runs it, one step at a time, asking of each step: what is this, why is it here, and does its name say both? Most structural findings come from this walk, not from reading files one by one: a constant living in the wrong module, an interface bypassed by a hardcoded name, a value doing two jobs, a setting checked in the wrong place.

---

## When no user is in the loop

This guide assumes a user to decide with. A delegated agent (a builder, or a standards pass run by another agent) has none, and must not read that as permission to skim. The discipline is the same; only the deciding changes:

- **Fix what the standards clearly settle.** A vague name, a misplaced constant, a silent default: change it.
- **List what needs a decision** instead of deciding it: a change of behaviour, a deviation that looks deliberate, anything with a real tradeoff. Report it with the options and a recommendation.
- **Report what you checked, not that you "applied the standards".** For each rule you reviewed against, name what you found and where (`file:line`), or say that you found nothing. A reviewer should be able to tell a pass that looked from one that did not.

---

## Before touching code: ground in code

Before recommending a refactor, **read what's there.** Not the docstring — the actual code. Then verify your claims with `grep`, `cat`, a one-liner repl, or a focused unit test.

What this catches:
- A "dead constant" that's actually used by an external caller.
- A "missing abstraction" that already exists three files over.
- A library feature you assumed didn't exist (e.g., a response field the SDK already populates) — verify before claiming "we need to hardcode this."

What this avoids:
- Confidently proposing changes based on stale knowledge from training data.
- Fabricated citations to functions/files that don't exist or have moved.
- The "I think the SDK does X" moment that turns out to be wrong.

**After context compaction, re-ground.** Compaction loses state. The first thing you do post-compact is re-read the files you're about to edit. Don't trust the summary — verify against the current code. The user will (rightly) remind you of this if you forget.

---

## Present options, then recommend

When a refactor has more than one reasonable shape, lay out the choices honestly:

```
Option A — minimal change. Pros: safe, small diff. Cons: doesn't fix root cause.
Option B — encode the contract in code. Pros: invariant enforced. Cons: handles one edge case differently.

My recommendation: B. The whole module's reason for existence is X.
But A is the safer call if you'd rather keep the diff small at this stage.
```

Then let the user pick. This isn't ceremony — it's how you stay aligned without surprising them. The user knows the project; you know the patterns; the decision is theirs.

**Don't hide tradeoffs to make a recommendation look cleaner.** If Option B has a real catch, name it. The user is choosing between honest options, not picking from a sales pitch.

---

## What earns its place in code

The bar for every line, comment, and abstraction is the same: **does this earn its keep, or is it noise?** It is `philosophy.md`'s *The Best Code Is No Code* at the scale of a line; ask it of the feature, the plan and the design the lines belong to as well. For comments, `philosophy.md` → Comments says what earns its keep.

### Abstractions

Three similar lines is better than a premature abstraction. Don't extract a helper "in case we need it again." Extract when the duplication is real, the boundary is obvious, and the name carries weight.

**Watch for "lint-silencer cleverness."** If you reach for an unusual construct just to silence a linter when the obvious form is clearer, you've made the code worse to please a tool. Either keep the obvious form (with a targeted disable-comment if needed), or restructure honestly.

---

## Separate the signal from the noise

Most functions have one load-bearing line — the `yield`, the `return`, the one real effect — surrounded by bookkeeping: logging, metrics, buffering, capture. When the bookkeeping drowns the main line, the reader can't see what the function is *for*. The move: **extract the noise into named, self-gating helpers, leaving the core as pure intent.**

"Self-gating" is the key: each helper checks its own applicability and no-ops otherwise, so the call site carries no `if` clutter.

```python
# Before — the central action (yield) is buried in diagnostics
for event in stream:
    if isinstance(event, OrderPlaced):
        logger.info(f"Order placed: {event.order_id}")
        if event.order_id in priority_orders:
            ...log priority handling...
    if isinstance(event, OrderShipped) and needs_audit(event):
        ...buffer the shipment for the audit log...
    yield event

# After — the loop reads as "log, capture, yield"; the noise lives in named helpers
for event in stream:
    _log_order_event(event, priority_orders)   # no-ops unless it's an order event
    audit.capture(event)                        # no-ops unless the event needs auditing
    yield event
```

Two companions to the same goal of "the main thing reads clearly":

- **State-sharing bookkeeping → a small object, not out-params.** When the noise carries state across call sites (something captured in one place, read in another), wrap it in a tiny object that *owns* the state (`audit.capture(...)` / `audit.flush(...)`). Don't thread a mutable dict through helper params — that's an out-param, and mutating a caller's argument is the smell `coding-standards.md` warns against.
- **Compose the result from named pieces; gate variation in one place.** Build a value from self-describing parts so construction reads declaratively: `pipeline = [*core_stages(config), *optional_stages(config)]`. And when behavior is conditional, start from an empty baseline and *add* — the empty case IS the "off" state, so no `else` is needed and the on/off distinction lives in exactly one spot:

  ```python
  middlewares, error_handlers = [], []
  if debug_mode:          # the whole on/off decision, in one place
      middlewares.append(profiler())
      error_handlers.append(verbose_reporter())
  ```

The test for all three: can a reader see the function's *point* — and the one place behavior forks — without wading through the plumbing?

## Encode contracts in code, not comments

If a comment says *"every function below does X,"* there's almost always a way to make X true *by construction* — a decorator, a base class, a type. The contract becomes the code; the comment becomes redundant; future-you can't forget it because the convention enforces itself.

```python
# Bad — the comment is a promise nothing enforces
# All handlers catch their own exceptions and record a metric on failure.
def handle_signup(event): ...
def handle_login(event): ...

# Good — the decorator is the contract; a handler missing it is visibly wrong
@safe_handler(metric="signup_failed")
def handle_signup(event): ...

@safe_handler(metric="login_failed")
def handle_login(event): ...
```

The same shape: the type system over assertion comments, exhaustiveness checking over "remember to update all cases" comments, a dataclass over "this dict always has these keys." In any language:
- Python: a decorator.
- TypeScript/JavaScript: a higher-order function or class decorator.
- C#/Java: an attribute/annotation + an aspect/interceptor, or a base class.
- Go: a wrapper function returning a wrapped handler.
- Rust: a macro or a trait with a blanket impl.

The opposite anti-pattern: leaving the comment as a promise the next person has to verify by hand.

---

## Where things live

The rule under every subsection here: what belongs together lives together, and a package builds itself through one door (`philosophy.md` → Cohesion). When a constant, a builder or a default sits far from the thing it configures, move it home.

### Co-locate with the source of truth

If a piece of data is *also declared* somewhere else, derive it from there. Don't make two declarations that can drift.

**Example shape:** an orchestrator declares "region X is primary" by instantiating a fallback chain `FailoverClient(primary_region_client, backup_region_client)`. Some downstream observability layer *also* declares `PRIMARY_REGION = "us-east-1"` so it can attribute metrics. Two declarations, one truth, drift risk. Fix: derive the primary from the actual chain (`failover_client.primaries[0].region`) at the call site and pass it in. Now there's exactly one place that knows.

### Co-locate registries with their producers

If a `REGION_QUOTAS` dict exists, it should sit next to `build_us_region_config()` / `build_eu_region_config()` in the regions module — not in the rate-limiting module that *consumes* it. Why: when someone adds a new region in the regions module, the quotas registry is staring at them in the same file. Drift becomes near-impossible.

### Public first, helpers near consumers

A reader who opens the file should land on the actual API immediately. Decorators/utilities/constants used only by private functions belong **near their consumers**, not above the public API. Use whatever your language gives you to declare the public surface explicitly (Python `__all__`, JS/TS `export`, C#/Java `public` modifiers, etc.) — convention-level "private by name" (Python underscore-prefix, Java package-private) reinforces but doesn't replace it.

---

## Failure handling

### Visible staleness beats silent staleness

When data is missing — an unrecognized currency, an absent feature-flag entry, a config that disappeared — the wrong fix is to *silently* default to a plausible value. The dashboard will show wrong-but-believable numbers forever and nobody will notice the gap.

The right fix: **make the staleness visible.** Emit a sentinel (e.g. `0`, `null`, `"unknown"`) *and* flip a diagnostic flag so operators can filter for the gap and update the registry.

```python
# Bad — operator never notices the new currency isn't registered
def get_exchange_rate(currency: str) -> float:
    return RATES.get(currency, 1.0)  # ← silent default of 1.0 hides the gap

# Good — gap is visible
def get_exchange_rate(currency: str, rates: dict[str, float]) -> float | None:
    return rates.get(currency)  # caller decides what 'None' means

# at the call site:
rate = get_exchange_rate(order.currency, RATES)
if rate is None:
    logger.debug("No rate registered", extra={"currency": order.currency})
    quote.conversion_status = "unknown"
    quote.converted_total = 0
```

The principle: a defaulted-to-plausible-value is a bug that compounds over time. A visible-gap is a bug that gets fixed the next time someone looks at the dashboard.

### Isolated failure boundaries

When N independent operations each need to survive the others' failures, that's N try/catch blocks, not one. Inside a single try/catch, the first failure exits the block — everything after the failure point silently doesn't run. The visual repetition of N blocks has a structural purpose: a sink-A hiccup must not silently kill sink-B.

```python
# Wrong (Python; same shape in any language) — one failure kills the rest
try:
    write_to_sink_a()
    write_to_sink_b()
    write_to_sink_c()
except Exception:
    log.exception("a sink failed")

# Right — each fails in isolation, and each failure is still told
try:
    write_to_sink_a()
except Exception:
    log.exception("sink a failed")
try:
    write_to_sink_b()
except Exception:
    log.exception("sink b failed")
try:
    write_to_sink_c()
except Exception:
    log.exception("sink c failed")
```

Extra lines, N independent failure boundaries. Worth it.

---

## Iterative refinement

Don't try to land everything at once. Each round: **one small change, run tests, run lint, report, decide.** The user stays in control because every step is reviewable.

**After every edit:**
- Lint the touched files.
- Run the related tests (not the whole suite every time — the targeted file or class is usually enough until the final pass).
- Report concisely: "X passed, Y failed because Z."

**When tests fail:** read the failure carefully before changing code. Often the test is testing the *old* behavior and needs updating to match the new contract — not the code being wrong. Sometimes it's the other way around. Read first.

**Mass renames (sed/perl/IDE refactor):** verify the boundary. A `s/foo(/bar(/g` won't touch `import foo` (no paren), but might touch the new helper's own body (cause: infinite recursion). Read the diff after the regex, every time.

---

## Required config, optional data

Two kinds of parameter, never conflated:

- **Configuration the caller must declare** (a primary provider, a registry, a feature flag, a target environment): required, no default. The caller stating it is the whole point: the decision sits at the call site, where someone editing the call would think about it, and a default hides it.
- **Data that may not exist this call** (an optional message, a partial result): a "no value" default (`null`, `None`, `undefined`, empty) is fine. Absence is meaningful, and the function handles it.

For tests that do not care about the required config, a test-fixture wrapper fills it with sensible test defaults: the API stays strict, and no test carries the boilerplate.

---

## Things to cut on sight

Patterns that almost always need refining:

- **Class docstrings that enumerate fields.** They go stale the moment a field is added. Either enumerate exhaustively (and accept the maintenance) or don't enumerate at all (and trust the fields to speak).
- **YAGNI-flavored rationale and context-only comments**: "kept as its own class so siblings can be added later", "(paired with X for symmetry)" (`philosophy.md` → Comments).
- **Speculative future hooks**: feature flags for features that do not exist, defensive validation of your own boundary-validated input, backwards-compat shims for callers you control (`philosophy.md` → The Best Code Is No Code).
- **Dense one-liners that "save lines."** Three obvious lines beat one clever line. Compression earns its place only when the compressed form is *also* easier to read.
- **Escape-hatch types** (`any` in TypeScript, `Any` in Python, an `object` cast in C#, `interface{}` in Go). They disable type checking wherever they touch (language coding standards).

---

## Things to *keep* on sight

Patterns that look excessive but earn their place:

- **A class wrapping one field** — if the wire shape needs to be uniform across consumers.
- **Three near-identical `with suppress` blocks** — if they're independent failure boundaries.
- **A comment naming a load-bearing constraint** — if removing it would let a future reader make a wrong assumption.
- **An empty `__init__` or `pass`-body class** — if it's a marker for type discrimination or registration.

---

## Communicating back

After a non-trivial change, report in two layers:

1. **What changed** — a sentence per concept, not per file.
2. **What this leaves on the table** — anything the user might want to do next, or anything you held back from doing because it needed their call.

Don't summarize the obvious. The user reads the diff. Tell them what they can't see from the diff: the *why*, the *tradeoff*, the *next decision*.

---

## When NOT to follow this guide

This guide is for **substantive refactoring sessions** — multi-step, multi-file, judgment-heavy work. For a one-shot edit ("rename X to Y everywhere"), just do the edit; this guide is overhead.

The dial: the more judgment the task requires, the more this guide matters. The less it requires, the more you should just execute.
