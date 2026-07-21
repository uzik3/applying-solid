# SOLID Evidence Reference

Use this reference for precise reviews, disputed definitions, behavioral subtype analysis, or dependency-boundary design.

## Contents

1. [Unifying model](#unifying-model)
2. [SRP](#srp--single-responsibility-principle)
3. [OCP](#ocp--openclosed-principle)
4. [LSP](#lsp--liskov-substitution-principle)
5. [ISP](#isp--interface-segregation-principle)
6. [DIP](#dip--dependency-inversion-principle)
7. [Principle interactions](#principle-interactions)
8. [Source material](#source-material)

## Unifying Model

SOLID manages the cost and direction of change:

```text
change evidence -> responsibility boundary -> client contract
                -> source dependency direction -> safe substitution
```

The useful unit may be a function, type, package, service, component, or deployable. Do not restrict the principles to classes or inheritance-heavy object-oriented code.

Evaluate two costs together:

- **change cost:** files, teams, tests, deployments, and consumers affected by a requirement;
- **abstraction cost:** concepts, indirection, public surface, runtime wiring, debugging effort, and compatibility commitments introduced by the design.

Adopt an abstraction when the evidenced reduction in change cost justifies its ongoing abstraction cost.

## SRP — Single Responsibility Principle

### Operational meaning

Gather behavior that changes for the same actor or business reason. Separate behavior that changes for different actors or reasons.

“One reason to change” is not a literal count of every bug fix. It identifies independent policy ownership. Payroll rules, persistence schema, and regulatory reporting can belong to different actors even when they operate on the same entity.

### Evidence questions

- Which actor, team, regulation, vendor, or operational concern requests each change?
- Do unrelated requests repeatedly modify the same module?
- Can a persistence or presentation change break domain calculation?
- Do tests require unrelated setup because responsibilities are mixed?
- Would the proposed split create two modules that always change together?

### Violation signals

- one module mixes business policy, persistence, formatting, transport, and orchestration;
- unrelated changes produce merge conflicts or regressions;
- a module has low cohesion across independently owned decisions;
- a domain rule imports framework or storage representations.

File length, method count, and constructor parameter count are only clues. They are not proof.

### Verification

- Characterize each responsibility before moving it.
- Simulate one change per actor; unrelated modules should remain untouched.
- Keep orchestration explicit when side-effect ordering is part of behavior.

## OCP — Open/Closed Principle

### Operational meaning

Protect stable policy from a demonstrated axis of variation so a new variant can be added through a stable extension contract.

OCP is directional and selective: a module is open with respect to named changes, not every imaginable future. Every published extension point becomes a compatibility obligation.

### Evidence questions

- Which requirement repeatedly adds branches or edits stable control flow?
- Are at least two variants real, or is another one explicitly scheduled?
- Can the variation be expressed through a stable semantic contract?
- Who selects implementations, and where is registration performed?
- Is a data table or function map simpler than subtype polymorphism?

### Violation signals

- each new variant edits the same central conditional and multiple callers;
- plugins require core-package imports or core redeployment;
- configuration-specific details leak into stable policy;
- a “generic” extension API changes with every new implementation.

### Verification

Add a test-only implementation or a confirmed next variant. The stable decision-maker should not change; only implementation and composition/registration should change. Updating a composition root is expected and does not invalidate OCP.

### Overdesign guard

Keep a conditional when variants are few, stable, local, and easier to understand together. Open an extension surface on demand, because callers may depend on it permanently.

## LSP — Liskov Substitution Principle

### Operational meaning

Any implementation advertised as a subtype or implementation of a contract must preserve all properties relied on by clients of that contract.

Matching method names and types is necessary but insufficient. LSP is behavioral.

### Contract checklist

For each substitute:

- **Accepted inputs:** do not strengthen preconditions or reject inputs the base contract accepts.
- **Guaranteed outputs:** do not weaken postconditions or return less than promised.
- **Exceptions:** do not introduce surprising exceptions outside the contract.
- **Invariants:** preserve base invariants and externally visible state rules.
- **History/side effects:** preserve allowed state transitions, ordering, idempotency, and mutation expectations.
- **Performance guarantees:** preserve them when clients rely on documented bounds or latency.

### Violation signals

- subtype checks (`instanceof`, type switches) appear in clients;
- overriding methods silently change unrelated state;
- implementation methods are no-ops or throw unsupported-operation exceptions;
- mocks/fakes pass tests while real adapters violate error or ordering semantics;
- covariance/contravariance is type-correct but behavior narrows accepted use.

### Verification

Write one contract suite and run it against every implementation. Include boundary values, exceptions, side effects, and state transitions.

The mutable rectangle/square example fails because the rectangle contract lets clients vary width and height independently, while the square invariant couples them. Model immutable `Rectangle(width,height)` and `Square(side)` as sibling implementations of a narrower `Shape`/`Area` contract, or use composition.

## ISP — Interface Segregation Principle

### Operational meaning

Clients should depend only on the cohesive capability they use. Interfaces are shaped by clients, not copied wholesale from concrete implementations.

“Small” means semantically cohesive, not an arbitrary method count. A cohesive interface can have several methods; a one-method interface can still be wrong if no client owns that abstraction.

### Evidence questions

- Name every client and the operations it calls.
- Does a change to one operation force unrelated clients to recompile, retest, or redeploy?
- Must an implementation provide dummy methods, null behavior, or unsupported exceptions?
- Can the client state its dependency as a narrower capability?

### Violation signals

- “god” service interfaces combining unrelated capabilities;
- read-only clients depend on mutation operations;
- different implementations support disjoint subsets of the interface;
- adapters inherit vendor APIs far broader than application needs.

### Verification

Compile or type-check clients against their narrow capability. Add an implementation that supports exactly that capability; it should require no stubs.

## DIP — Dependency Inversion Principle

### Operational meaning

Stable, high-level policy must not have source-code dependencies on volatile, low-level details. Both interact through an abstraction owned by or colocated with the policy-side client. Concrete details depend inward on that contract.

Runtime control may still flow from policy to an adapter. DIP inverts the source dependency, not necessarily the runtime call direction.

### Evidence questions

- Which package imports which package?
- Where is the port/protocol declared, and which client owns it?
- Does domain/application code mention database, network, filesystem, clock, framework, vendor, or UI types?
- Where are concrete implementations selected and constructed?
- Do external DTOs or framework entities cross into stable policy?

### Violation signals

- a high-level service constructs its own repository/client/writer;
- a default constructor inside policy wires concrete infrastructure;
- the abstraction lives in the infrastructure package and mirrors a vendor API;
- a DI container is used, but core source still imports concrete adapters;
- tests require databases or networks to exercise business rules.

### Correct dependency shape

```text
runtime calls:       application policy -> port -> adapter
source dependencies: application policy -> port <- adapter
construction:        composition root -> policy + adapter
```

The composition root is allowed to depend on all concrete implementations. Keep it thin and outside the policy package.

### Verification

- Search imports and build-module dependencies, not just fields and constructors.
- Unit-test policy with an in-memory fake implementing the policy-owned port.
- Integration-test each adapter against its external system.
- Replace an adapter without changing policy source.

Dependency injection is a construction technique. A DI container is optional. Constructor parameters can make dependencies explicit, but only dependency ownership and source direction establish DIP.

## Principle Interactions

Use this order because each result constrains the next:

1. **SRP:** locate independently changing policy.
2. **ISP:** name the minimum client capability at that boundary.
3. **DIP:** orient source dependencies toward stable policy.
4. **OCP:** add implementations along a confirmed variation axis.
5. **LSP:** prove every implementation honors the contract.

Common interaction failures:

| Symptom | Likely interaction failure |
|---|---|
| Many tiny interfaces but high coupling remains | ISP syntax without SRP boundary or DIP ownership |
| Strategy implementations need type checks in clients | OCP extension without LSP-compatible contract |
| Core uses a port but imports adapter DTOs | Superficial DIP; detail still crosses boundary |
| One class split into services that always change together | Mechanical SRP increased coupling |
| Plugin API changes for every plugin | OCP applied before finding a stable abstraction |

## Source Material

Primary and official material used to build this reference:

- Robert C. Martin, “Design Principles and Design Patterns” (2000): https://objectmentor.com/resources/articles/Principles_and_Patterns.pdf
- Robert C. Martin, “The Single Responsibility Principle”: https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html
- Robert C. Martin, “The Open Closed Principle”: https://blog.cleancoder.com/uncle-bob/2014/05/12/TheOpenClosedPrinciple.html
- Barbara Liskov and Jeannette Wing, “A Behavioral Notion of Subtyping” (1994): https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf
- Robert C. Martin, “The Interface Segregation Principle” (1996): https://objectmentor.com/resources/articles/isp.pdf
- Robert C. Martin, “A Little Architecture” (dependency inversion): https://blog.cleancoder.com/uncle-bob/2016/01/04/ALittleArchitecture.html
- Microsoft Learn, “Common web application architectures”: https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures
- Microsoft Learn, “Write extensible code”: https://learn.microsoft.com/dynamics365/fin-ops-core/dev-itpro/extensibility/writing-extensible-code

Key conclusions taken from these sources are paraphrased: modules should hide likely changes; extension points should protect stable policy; subtyping is semantic; interfaces should be client-cohesive; source dependencies should point toward policy; and extension surfaces should be opened only with justified demand.
