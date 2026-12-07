# Anti-Patterns

Things that look productive but hurt the project, in any language. If you catch yourself doing any of these, stop and reconsider. Each language's own `anti-patterns.md` adds the ones specific to it.

---

## YAGNI Without Confirmation

Don't add features, abstractions, or infrastructure the user didn't ask for. "We might need this later" is not a reason to build it now. If you see a genuine future need, raise it — then wait for confirmation before acting. The user decides scope, not the agent.

## Gold-Plating

Shipping "working" on time beats shipping "perfect" late. But "working" is not "done" — the project's definition of done is the bar, not personal taste. The tension is real: meet the bar fully, then stop. Don't polish beyond what the checklist demands.

## Assuming Over Asking

When uncertain — ask. When "pretty sure" — still ask. Assumptions compound silently. A wrong assumption that ships is harder to fix than a question that takes 30 seconds. This applies to scope, implementation approach, naming, architecture, and especially edge cases.

## Premature Optimization

Don't optimize before measuring. Write clear, correct code first. Profile when performance is actually a problem — not when you imagine it might be. The bottleneck is almost never where you think it is.

## Cargo Culting

Don't copy patterns without understanding why they exist in this codebase. A pattern that solved a problem in module A may be unnecessary in module B. Every pattern earns its place through the specific problem it solves here — not because it exists elsewhere.

## Scope Creep Without Consent

Expanding task scope without explicit user agreement is a violation of trust. If you discover adjacent work that needs doing, surface it — don't silently include it. The user decides whether to expand scope, defer it, or ignore it.

## Compressing for Line Count

Collapsing multiple clear lines into one dense expression because "it's shorter." Fewer lines is not a goal — clarity is. Compression earns its place **only** when the compressed form is *also* easier to read for someone new to the file. If the reader has to mentally unpack stacked idioms on one line to understand what's happening, the verbose form wins.

Related smells from this same instinct:
- Nested ternaries (`a if c1 else b if c2 else c`): an `if` chain.
- One-liners that hide branching: `result = work() if ready else default` is fine; `result = (work().transform() if ready and not skip else default if has_default else None)` is not.

## Half-Applied Rename

Renaming a symbol but leaving some references on the old name. A rename is finished only when *every* call site, test, and docstring uses the new name. A half-applied rename is worse than none: two names for one thing imply they're *different* things, and the next reader burns time hunting for a distinction that isn't there.

```python
# Bad — the parameter was renamed to `dry_run`, but a caller still passes the old name
def schedule(task: Task, *, dry_run: bool = False) -> None: ...

schedule(task, preview=True)   # ← stale name: silently wrong, or a TypeError at runtime
```

Treat the rename and its propagation as one atomic change — grep for the old name before you call it done. A strict type checker and a full test run catch the references your eyes miss.

## Dogmatic Rule Following

These standards are strong defaults, not absolute laws. When a specific case deliberately calls for deviation, deviate — but document why. The test: "Is this deviation intentional and justified, or am I being lazy?" The few invariants that *are* absolute should be called out as such by the project itself (e.g., a top-level architecture doc) — everything else is a default that judgment overrides when warranted.

## Silent Decisions

Making decisions on behalf of the user without communicating them is the fastest way to lose alignment. Every non-trivial decision gets surfaced: what you chose, why, and what alternatives existed. The user is always the compass.

## Defensive Programming Inside the Boundary

Re-validating data five layers deep that was already validated at the boundary. If `parse_task_input` returned a `CreateTaskInput`, downstream code doesn't need to check `if input.title:` again — the model already proved it exists. Defensive checks inside the boundary are a sign the boundary doesn't trust itself. Fix the boundary instead. The same shape at the other end: a branch whose comment says it cannot happen (`if value is None: return []  # validated earlier`) means the value is optional where it should be required; make it required where it is declared, and the branch goes.

## An Optional Argument That Skips a Check

A safety check made optional — `known: Mapping | None = None`, where `None` means "don't check" — is skipped by the first caller that forgets it, silently. A check every caller owes is a required argument; a test that doesn't care passes a stand-in that accepts everything, which states that choice where it is made.

```python
# Bad — a new caller that omits `known` links any channel name, typos included
def link_channel(seller_id: str, channel: str, *, known: Mapping[str, RefCheck] | None = None): ...

# Good — every caller says which channels exist
def link_channel(seller_id: str, channel: str, *, known: Mapping[str, RefCheck]): ...
```

## Pass-through Parameters Without Use

A function that takes parameters *only to forward them* to a downstream callee — without reading them itself — is a structural signal: those parameters belong together as a typed bundle, or the call chain is wrong.

```python
# Bad — process_order receives 3 params it never uses; just forwards to record_audit
def process_order(
    order,
    customer_email,      # ← only used by audit
    customer_tier,       # ← only used by audit
    customer_region,     # ← only used by audit
):
    result = compute_total(order)
    record_audit(
        order, customer_email=customer_email,
        customer_tier=customer_tier, customer_region=customer_region,
    )

# Good — bundle them into a named type at the source; the intermediary
# carries one opaque object instead of three pieces it knows nothing about
@dataclass(frozen=True)
class AuditContext:
    customer_email: str
    customer_tier: str
    customer_region: str

def process_order(order, audit_context):
    result = compute_total(order)
    record_audit(order, audit_context=audit_context)
```

The bundle does three things at once: gives the cohesive concept a *name*, removes the intermediary's apparent dependency on what it doesn't use, and makes the call chain reveal *whose* concern each piece is.

## Tuple Returns Often Hide Multiple Jobs

A function returning a tuple of two unrelated things is often doing two jobs in one. The tuple is the smell; the fix is usually to split the responsibility.

```python
# Bad — build_client does two jobs: fetch the config AND build the client
def build_client(account_id) -> tuple[Client, Config]:
    config = fetch_config(account_id)
    client = Client(endpoint=config.endpoint, timeout=config.timeout)
    return client, config   # ← caller needs both halves

# Good — caller sequences the steps; each function has one job
config = fetch_config(account_id)
client = build_client(config)
metrics = init_metrics(config, account_id)
```

Exception: tuples are fine for *naturally paired* returns (e.g. `divmod(a, b) -> (quotient, remainder)`, an iterator returning `(key, value)`). The anti-pattern is the *unrelated* pair returned because a function was doing two jobs.

## Reimplementing What the SDK Gives You

Before writing a derivation, a registry, or a parsing helper to extract some piece of information, **ground in the SDK first.** Read the type definitions, inspect the object in a REPL, grep the library source. The thing you're about to build may already exist as a first-class field.

Illustrative shape: a service hand-rolls a prefix-matching dict to attribute records to regions (`us-east-1 -> us`, `eu-west-2 -> eu`, etc.). The cloud SDK's response object already carries a `region_partition` field set directly by the API. The whole derivation is dead weight that also has to be maintained as new regions ship.

The fix is mechanical (replace the derived value with the SDK field); the cost of not catching it is years of stale code that drifts with every upstream release.

The general rule: if you're about to write code that maps from one shape to another, ask first whether the upstream already gives you the target shape.

## God-Object Classes

A class with 20+ methods doing unrelated things. The Class noun has become a junk drawer. Split by responsibility — small classes that compose beat one class that does everything.

## Unnecessary Abstraction

Wrapping a single library call in a "service" or "client" abstraction that adds no behavior. A `UserService` whose only method is `return db.users.findById(id)` is friction with no payoff. Wait for at least three call sites and a clear policy (logging, retry, transformation) before abstracting.

## Util Junk Drawers

Files named `utils`, `helpers`, `misc`, `common`. These attract unrelated code and become uncategorizable graveyards. Every function belongs to a concept — move it there. If you can't name the concept, the function probably shouldn't exist yet.

## Mocking Internals in Tests

Mocking another module's functions to test the current one. This couples tests to internal structure — refactors break tests that should still pass. Mock only at the system boundary (network, filesystem, time, external services). Internal collaboration is tested by calling the real code with real data.

## Class Docstrings That Enumerate Fields

```python
# Bad — list goes stale the moment someone adds a field, and they often do silently
class CustomerProfile(BaseModel):
    """Customer profile: name, email, tier, signup_date."""
    name: str
    email: str
    tier: str
    signup_date: datetime
    region: str | None = None       # ← added later, docstring not updated
    locale: str | None = None       # ← same
```

Either enumerate exhaustively (and accept the maintenance) or don't enumerate at all. The fields themselves are self-documenting via their names and types — the docstring should explain *what the class is for*, not duplicate the field list.

```python
# Good — the docstring carries the why; the fields carry the what
class CustomerProfile(BaseModel):
    """A customer's stored profile and preferences."""
    ...
```

This generalizes: any docstring that duplicates information the code already conveys (field lists, method names, simple types) is a maintenance trap. Load-bearing docstrings explain purpose, invariants, and constraints — not field inventories.
