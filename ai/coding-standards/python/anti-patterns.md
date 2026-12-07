# Python Anti-Patterns

Things that look productive but hurt the project, in Python. If you catch yourself doing any of these, stop and reconsider. The anti-patterns that hold in any language are in [`../anti-patterns.md`](../anti-patterns.md), read before this file.

---

## Compressing for Line Count

The rule holds in any language: [`../anti-patterns.md`](../anti-patterns.md) → Compressing for Line Count. Its Python forms:

```python
# Bad — three idioms stacked into one line: `**` spread + `or {}` fallback + `dict.fromkeys`
merged = {**(maybe or {}), **dict.fromkeys(extras, "default")}

# Good — each line says one thing
merged = dict(maybe or {})
for key in extras:
    merged[key] = "default"
```

Related smells from this same instinct:
- Walrus operators inside comprehension filters (`if (x := lookup(k)) is not None`): bind on one line, filter on the next.
- Reaching for a "clever" form to silence a lint rule (e.g. dict-comprehension → `dict.fromkeys` for `C420`) when the obvious form is what a reader would expect — leave the obvious form, add a `# noqa: <code>  # <why>` if needed, or restructure honestly. Linters are guides, not architects.

A comprehension that stacks multiple `for`/`if` clauses is the same instinct in loop form. It reads worse than a named helper with an explicit, typed loop — and the helper gets a name and a return type the comprehension can't carry:

```python
# Bad — two `for`s and an `if` packed into one comprehension
ids = [item.id for order in orders for item in order.line_items if item.in_stock]

# Good — a named helper, one clause per line, return type stated
def in_stock_item_ids(orders: list[Order]) -> list[ItemId]:
    ids: list[ItemId] = []
    for order in orders:
        for item in order.line_items:
            if item.in_stock:
                ids.append(item.id)
    return ids
```

## Catching Exceptions for Expected Control Flow

```python
# Bad — using exceptions for flow control
try:
    value = my_dict[key]
except KeyError:
    value = default

# Good — Pythonic, no exception machinery for the happy path
value = my_dict.get(key, default)
```

Exceptions are for *exceptional* cases. When the API provides a non-exceptional path (`dict.get`, `next(iter, default)`, `Optional` returns), use it.

## Dict-as-Struct

Passing `dict[str, object]` around as if it were a structured type. The reader has to guess every key. The type checker can't help. Refactor into a `dataclass`, Pydantic model, or `TypedDict` so the shape is named and checkable.

```python
# Bad
def process(task: dict) -> dict:
    return {"id": task["id"], "result": ...}

# Good
@dataclass(frozen=True)
class Task:
    id: TaskId
    name: str

def process(task: Task) -> ProcessResult: ...
```

## `*args, **kwargs` as Default

Variadic arguments are powerful and almost always wrong. They erase the type signature — readers and tools can't see what's accepted. Use explicit parameters unless you're genuinely writing a passthrough wrapper or a true variadic function (`max`, `print`).

## Building a kwargs dict to splat into a constructor/call

Assembling arguments in a `dict` and `**`-splatting them — usually to make one argument conditional — throws away type checking. The checker can't validate `**kwargs` against the signature, so a wrong or unsupported key only blows up at runtime. Pass arguments explicitly; gate the optional one.

```python
# Bad — type checking is blind to this; an unsupported key fails only at runtime
client_kwargs = {"base_url": url, "timeout": 30, "retries": 3}
if use_cache:
    client_kwargs["cache"] = cache
client = HttpClient(**client_kwargs)

# Good — explicit call, every arg checked; the conditional value is computed, not the kwarg
cache = build_cache() if use_cache else None
client = HttpClient(base_url=url, timeout=30, retries=3, cache=cache)
```

If a kwarg must be *omitted* (not just empty) on some versions/paths, that's a real case for a small conditional `**({"k": v} if cond else {})` — but reach for it only when omission and "empty value" genuinely differ. Default to the explicit call.

## Monkey-Patching

Reassigning attributes on third-party modules or classes at runtime. It works until two pieces of code patch the same thing, or until the upstream changes, or until you forget you did it. Use composition, subclassing, or dependency injection instead.

## God-Object Classes

A class with 20+ methods doing unrelated things. The Class noun has become a junk drawer. Split by responsibility — small classes that compose beat one class that does everything.

## Using `os.path` Where `pathlib` Works

`pathlib.Path` is composable, typed, and reads like the operations it performs (`path / "subdir" / "file.txt"`). `os.path.join(os.path.dirname(...), ...)` is verbose and stringly-typed. Use `pathlib` for new code.

## Floating Coroutines

Calling an `async` function without `await` and without `asyncio.create_task` (with a reference held). The coroutine warns at most and never runs — or runs partially and then vanishes. Always `await` or schedule with a held reference (`coding-standards.md` § 14).

## Module-Level Side Effects

Running I/O, network calls, or other side effects at module import time. Imports should be free of observable effects — readers expect importing a module to be cheap and idempotent. Put side effects inside functions that the caller invokes explicitly.

## Methods That Don't Use `self`

If a method never references `self`, it's a free function pretending to be a method. The class membership misleads the reader about OO structure (suggests state coupling that isn't there) and forces tests to instantiate the class for no reason.

```python
# Bad — _normalize_record never touches self; lives on the class anyway
class RecordProcessor:
    def _normalize_record(self, record: dict) -> dict:
        # ... cleans whitespace, lowercases keys, drops nulls ...
        # nothing references self
        return cleaned

# Good — module-level free function in the module where it belongs
def normalize_record(record: dict) -> dict:
    return cleaned
```

Side benefit: free functions are testable without mocking an instance. Tests stop carrying `processor = RecordProcessor()` boilerplate that exists purely to call the method.

The Python-flavored fix when you can't move it (e.g. you want to keep the namespace): `@staticmethod`. But ask first whether it should live on the class at all — usually the answer is no, and a module-level function is cleaner.

## Transliterating Another Language's Idiom

Porting a construct wholesale from the language you came from instead of using Python's natural form. The code works, but it reads as foreign, and a fluent Python reader pays a tax decoding why it's shaped that way.

```python
# Bad — a C#/Java "static class": a class that only ever holds stateless helpers
class StringUtils:
    @staticmethod
    def slugify(value: str) -> str: ...

    @staticmethod
    def truncate(value: str, limit: int) -> str: ...

# Good — in Python the namespace is the module; callers import the functions
# string_utils.py
def slugify(value: str) -> str: ...


def truncate(value: str, limit: int) -> str: ...
```

The same tax shows up as a class of `@classmethod`s standing in for a static holder (use a module, or a frozen `@dataclass` when there is genuinely state), a sentinel object where `T | None` belongs, or hand-written getters/setters where a plain attribute or `@property` is idiomatic. The test: would someone who only ever wrote Python recognize it as natural? See [`../philosophy.md`](../philosophy.md) → **Idiom Over Transliteration**.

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
