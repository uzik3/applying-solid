---
name: applying-solid
description: Use when implementing, refactoring, or reviewing code whose changes ripple across modules, conditionals keep growing, subclasses violate caller expectations, interfaces expose unused methods, high-level policy imports infrastructure, or a request explicitly mentions SOLID, SRP, OCP, LSP, ISP, or DIP.
---

# Applying SOLID

## Overview

Use SOLID to localize demonstrated change, not to maximize abstractions.

**Core law:**

```text
NO ABSTRACTION WITHOUT A NAMED CLIENT, A STABLE CONTRACT, AND EVIDENCE OF VARIATION OR A REAL BOUNDARY
```

SOLID is a set of dependency-design heuristics. It is not a requirement to create an interface for every class, eliminate every conditional, use inheritance, or install a dependency-injection container.

## Coordinate Required Workflows

- For implementation or behavior changes, **REQUIRED SUB-SKILL:** use `superpowers:test-driven-development`.
- For bugs or unexpected behavior, **REQUIRED SUB-SKILL:** use `superpowers:systematic-debugging`.
- Before claiming completion, **REQUIRED SUB-SKILL:** use `superpowers:verification-before-completion`.

This skill determines boundaries and dependencies. It does not replace repository conventions, compatibility requirements, performance evidence, or domain correctness.

## Follow the Workflow

### 1. Establish the Change Contract

Inspect the request, relevant code, callers, tests, package/module structure, public API, and recent changes. Record:

| Field | Required content |
|---|---|
| Requested behavior | Observable result that must change |
| Preserved behavior | Existing results, errors, side effects, ordering, and compatibility that must not change |
| Constraints | Deadline, public API, performance, deployment, language, and framework limits |
| Confirmed changes | Variants or integrations already requested or scheduled |
| Speculation | Possible future changes with no commitment or evidence |

For read-only review or diagnosis, do not edit. For refactoring, add characterization or contract tests before changing structure.

### 2. Build a Change Map

List each independent change axis before proposing classes:

| Change axis | Requesting actor/source | Evidence | Current blast radius | Stability |
|---|---|---|---|---|
| Example: discount policy | Product/pricing | Two scheduled variants | calculator + checkout | volatile |
| Example: database engine | Operations | Migration only rumored | service + DAO | unconfirmed |

Group code that changes for the same reason. Separate code that changes for different reasons. Do not split merely because a method is long or a class has multiple methods.

### 3. Audit With Evidence

Produce one row for every principle. `N/A` is a valid and often correct result.

| Principle | Status | Concrete evidence | Risk | Smallest response |
|---|---|---|---|---|
| SRP | `PASS`/`FAIL`/`N/A` | Different actors or change reasons mixed? | What unrelated behavior can break? | Move one responsibility or keep together |
| OCP | `PASS`/`FAIL`/`N/A` | Which confirmed variation repeatedly edits stable policy? | Shotgun edits or unstable extension surface? | Add one seam or keep conditional |
| LSP | `PASS`/`FAIL`/`N/A` | Which caller expectation can a substitute violate? | Wrong result, new exception, broken invariant? | Repair contract or remove subtype relation |
| ISP | `PASS`/`FAIL`/`N/A` | Which client depends on unused operations? | Recompile pressure or unsupported operations? | Define a client-owned capability |
| DIP | `PASS`/`FAIL`/`N/A` | Which source dependency points from policy to volatile detail? | Core coupled to framework/I/O/vendor? | Move port ownership and wiring |

Do not award `PASS` from class names or diagrams alone. Cite file paths, symbols, imports, call sites, tests, or observed change history.

Read [solid-reference.md](references/solid-reference.md) when a definition is disputed, a hierarchy has subtle contracts, or an architectural dependency crosses packages or modules.

### 4. Pass the Abstraction Gate

Introduce a seam only when at least one item is evidenced:

- two or more real implementations or algorithms exist;
- a new variant is confirmed and the same stable policy would otherwise be edited again;
- volatile I/O, framework, vendor, time, randomness, or process boundaries cross stable business policy;
- different teams or business actors own the changes independently;
- a published compatibility or extension contract must remain stable.

Before adding an interface or protocol, name:

1. the client that owns and consumes it;
2. the minimum capability that client needs;
3. the implementations or boundary it isolates;
4. the contract tests that make substitution safe;
5. the composition root that selects the implementation.

If these cannot be named, keep the concrete code. A small conditional is often clearer than a speculative strategy hierarchy.

### 5. Design the Smallest Seam

Apply principles as linked decisions:

1. **SRP identifies the boundary:** separate different change reasons; keep same-reason behavior cohesive.
2. **ISP shapes the contract:** expose only the capability required by the named client.
3. **DIP orients source dependencies:** stable policy owns the port; volatile details implement it; the composition root owns concrete wiring.
4. **OCP protects the demonstrated variation:** add a new implementation without editing the stable decision-maker.
5. **LSP validates every substitute:** preserve caller-observable behavior, not merely signatures.

Prefer composition over inheritance when reuse does not imply a behavioral subtype. Prefer plain constructor parameters over a DI framework when manual wiring is small.

**Dependency injection is not proof of DIP.** Inspect imports and construction sites. If a high-level service has a default constructor that instantiates `MySqlRepository`, the high-level source still depends on infrastructure. Move that construction to an application entry point, factory, module, or composition root outside the policy package.

Read [java-checkout-example.md](references/java-checkout-example.md) when extracting policy from I/O, replacing a growing conditional, or deciding where concrete construction belongs.

### 6. Implement Safely

For each behavior-changing unit:

1. Add or identify a failing behavior/contract test.
2. Make the smallest change that passes.
3. Preserve public APIs and failure semantics unless the request explicitly changes them.
4. Keep orchestration ordering, transaction boundaries, retries, and side effects visible.
5. Test concrete adapters separately from core policy.

For pure refactoring, tests must stay green throughout. Do not bundle unrelated cleanup, data-type migrations, new frameworks, or speculative channels into the SOLID change.

### 7. Re-audit by Simulating Change

Verify with concrete simulations:

- Add one confirmed variant: which existing files must change?
- Replace one adapter: does core policy import the replacement?
- Run the same contract suite against every implementation/subtype.
- Search clients for unused interface methods or unsupported-operation stubs.
- Inspect the composition root: is it the only place that knows concrete choices?

The target is a smaller and more predictable blast radius, not zero modification everywhere.

## Produce This Result

Return the result in this order:

1. **Verdict:** implement, refactor, partially refactor, or leave unchanged.
2. **Behavior and constraints:** what changes and what must remain stable.
3. **Evidence audit:** the five-row `PASS`/`FAIL`/`N/A` table.
4. **Minimal design:** responsibilities, client-owned contracts, dependency direction, and composition root.
5. **Change set:** exact files/symbols to add, modify, or preserve.
6. **Tests:** characterization, contract, unit, integration, and compatibility tests as applicable.
7. **Deferred work:** speculative abstractions and unrelated cleanup intentionally omitted.
8. **Trade-offs:** added indirection, migration cost, performance, and remaining risks.

For a code review, lead with actionable findings and evidence. For an implementation request, implement after the audit and report verified commands and results.

## Quick Reference

| Principle | Ask | Strong evidence | Typical response |
|---|---|---|---|
| SRP | Who requests each change? | Unrelated changes touch one module | Separate by change reason |
| OCP | Which axis repeatedly grows? | Confirmed variants edit stable flow | Polymorphic/data-driven seam |
| LSP | Can every substitute honor the same contract? | New precondition, weaker result, new exception | Repair contract or composition |
| ISP | What does this client actually use? | Unused methods, dummy implementations | Client-specific capability |
| DIP | Which source file owns the dependency? | Policy imports infrastructure/framework | Policy-owned port + outer wiring |

## Common Mistakes

| Mistake | Correction |
|---|---|
| “One responsibility” means one method | Use one reason/actor for change, not a size metric. |
| Replace every `if` with polymorphism | Abstract only a demonstrated variation axis. |
| Inheritance expresses real-world “is-a” | Require behavioral substitutability for actual callers. |
| One comprehensive interface is simpler | Define the smallest capability per client. |
| Constructor injection automatically satisfies DIP | Verify source dependencies and move concrete wiring outward. |
| Every concrete class needs an interface | Concrete stable values and leaf algorithms often need none. |
| SOLID requires more layers | A correct result may delete an abstraction or leave code unchanged. |
| Refactoring permits behavior cleanup | Preserve observable behavior; schedule semantic changes separately. |

## Red Flags — Stop and Recheck Evidence

- An interface has one implementation and no real boundary or confirmed second variant.
- A factory creates only one stable concrete type and has no selection responsibility.
- An implementation throws `UnsupportedOperationException` for an advertised normal operation.
- A subtype adds accepted-input restrictions, surprises callers with new exceptions, or breaks base invariants.
- A high-level module imports a database, HTTP client, framework entity, clock, filesystem, or concrete adapter.
- The composition root is hidden inside the domain/application service.
- Every principle is marked `FAIL` without file-level evidence.
- The refactor changes business rules, error semantics, and architecture in one patch.

When a red flag appears, return to the change map and choose a smaller, evidenced seam.
