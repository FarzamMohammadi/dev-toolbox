# TypeScript Anti-Patterns

Things that look productive but hurt the project, in TypeScript. If you catch yourself doing any of these, stop and reconsider. The anti-patterns that hold in any language are in [`../anti-patterns.md`](../anti-patterns.md), read before this file.

---

## Escaping the Type System

`any`, `as unknown as Foo`, `@ts-ignore`, `@ts-expect-error` without justification. Each one disables the compiler's ability to help you. If you cannot type something correctly, that's a signal to redesign — not to silence the warning. The only legitimate uses are at unparseable boundaries, and even those should narrow to a real type within one or two lines.

## Throwing for Expected Failures

Throwing exceptions for outcomes the caller is supposed to handle — "user not found", "rate limited", "validation failed". These are expected outcomes that should appear in the return type as a Result/discriminated union, not surprise the caller via stack unwinding. Throw only for invariant violations and bugs.

## Re-Exporting Through Barrels Internally

A module's own files importing from its `index.ts` create circular-import risks and obscure the actual file dependency graph. Barrels are for *consumers*. Internal files import siblings directly.

## Floating Promises

`doSomethingAsync()` without `await` and without `.catch()`. Silent failure waiting to happen. If it's fire-and-forget on purpose, the `.catch()` is the documentation that it was deliberate.

## Type-Only Drift

Declaring a Zod schema and a TypeScript interface that are *supposed* to match but are maintained independently. They will diverge — guaranteed. Infer the type from the schema (`z.infer<typeof Schema>`) and have one source of truth.

## Deep Utility-Type Chains

```typescript
// Smell — the source type is the wrong shape for this use case
type DraftTaskInput = Partial<Omit<Pick<Task, "title" | "repo" | "source" | "phase">, "phase">>;
```

One layer of `Pick`/`Omit`/`Partial` to derive a related shape is fine. Two or more layers means you're modeling a distinct concept poorly — give it a name and define it directly (or derive it from a schema). Chained utility types are a maintenance hazard: the chain says nothing about *what* the type represents, and changing the source type produces inscrutable downstream errors.

## `as` to Silence Type Errors

`as Foo` (and worse, `as unknown as Foo`) lies to the compiler. The runtime value may not match the asserted type. Reach for `satisfies` for literal validation, type predicates / `asserts` for narrowing, or a real parse step at the boundary. `as` is acceptable only when you genuinely know more than the compiler — and that should be rare and commented.
