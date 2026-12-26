# Architecture

This covers where to draw module boundaries: which to set at the start and which to leave until the code shows a need.

## architecture-01

### Position

Set the obvious high-level domain boundaries at the outset. Let finer module boundaries emerge as patterns appear in the implementation. How the domains are deployed is left open.

### Reasoning

Some boundaries are plain before any code exists. In a product that takes bookings and payments, the two areas follow different rules and change for different reasons, so deciding early that they are separate gives each part of the work a clear place. Finer boundaries are different. Before the code exists you can only guess which pieces will change together, and lines drawn on a guess tend to follow the plan instead of the problem. Once the implementation is under way, the code shows which pieces are changed together and which rely on the same knowledge, and that is the evidence for drawing a finer line.

When you are deciding whether a finer boundary is worth drawing, look for a decision in that area that is difficult to change or likely to change, and ask what else would have to change with it. If the answer is several other places, put the decision behind a module with one clear owner, and let callers rely only on what they need from it. A step in a process doesn't earn a module just because it is a step. That is the point made in [code-02](../code-design/principles.md#code-02).

D. L. Parnas applied this test to his own preferred design and found a flaw in it. His example is a program that builds a keyword index. It takes lines of text, produces every circular shift of each line (the line with its first word moved to the end, then its second, and so on, so that every word takes a turn at the front), and sorts the shifts alphabetically. In his preferred design, the module that produced the shifts had an interface that stated the order in which it would hand them over. The stage that sorted the shifts didn't depend on that order, because it reordered them anyway. The promise therefore gave callers nothing, and it bound the module's implementation to produce the shifts in that order. You can run the same check on an interface of your own. For each thing it promises, such as an order, a format or a way of storing data, ask whether any caller needs it. If none does, remove the promise, so that the implementation can change without anyone noticing.

Once two areas depend on each other, the kind of dependency matters, and the DDD Crew's context mapping patterns describe it. In an upstream and downstream relationship, one side's changes force changes on the other. Where two sides are genuinely independent, neither has to follow the other. A downstream area that depends on another area's model can accept that model as it is, which costs nothing now but means every change to it becomes your change. It can also translate the other model into its own concepts at the edge, which adds a layer but keeps the other model's concepts out of the rest of the code. These choices only become visible once a real dependency appears in the code, which is another reason not to settle them all in advance.

Alistair Cockburn's hexagonal architecture separates what an application does from how a device drives it. For example, the same behaviour can be exercised by a test, without the real database or user interface. Translating at the edge of a technology is worth doing when it gives you that independence.

### Scope and limits

Set up front only the boundaries that anyone who knows the product would see as separate areas. If you are unsure whether a boundary belongs at the start, leave it out and let the code show whether it is needed. Once the code does show a decision repeated in several places or changing as a group, draw the boundary then, as [code-03](../code-design/principles.md#code-03) describes.

A boundary here is a line in the code that says who owns a decision. Whether the areas on either side of it are deployed together or separately is a different question, and this principle doesn't answer it. Likewise, translating at the edge of a technology is for the cases where it gives you something, such as running the same behaviour on its own or keeping another model's concepts out of your code. It doesn't call for an adapter around every operation.

Hiding a decision and keeping the path short are separate checks. The limit of three hops in [code-04](../code-design/principles.md#code-04) is about how far a reader must travel to reach the code that does the work. Passing it doesn't show that a module hides anything, because a module one hop away can still make every caller depend on how it stores its data. Hiding a decision doesn't excuse a longer path either, so apply both when you review a boundary.

### Illustration

Editorial example. A team building an event-booking product separates bookings, payments and customer accounts before writing any code, because the three areas obviously follow different rules. Inside bookings, a handler checks availability, calculates the price and records the booking. The team keeps these as functions in the bookings module, because none of them is a decision that is difficult or likely to change. Some weeks later, three places read the availability response from a venue supplier, and each has had to change when the supplier altered its format. That decision is the sort that is worth hiding, so the team puts it behind a `venue_availability` module that answers whether a given slot is free. The module's first description promised that slots come back sorted by start time. Every caller only asks about one slot, so none depends on the order, and the team removes the promise.

### Basis

**Owner.** The position: set the obvious high-level domain boundaries at the outset, let finer ones emerge as patterns appear in the implementation, and leave deployment open.

**Source.** [DDD Crew, Context Mapping, Upstream Downstream and Free](https://github.com/ddd-crew/context-mapping/blob/6362f2793fd57e8d6e0dc78ed1dbf797ce5aa6c8/README.md#L21-L31) distinguishes a relationship where one party's changes affect another from genuine independence. [DDD Crew, Conformist and Anticorruption Layer](https://github.com/ddd-crew/context-mapping/blob/6362f2793fd57e8d6e0dc78ed1dbf797ce5aa6c8/README.md#L45-L55) contrasts accepting another model with isolating its concepts through translation. Neither says anything about deployment. [Cockburn, The Hexagonal (Ports & Adapters) Architecture](https://alistair.cockburn.us/hexagonal-architecture/), "Intent" and "Motivation", separates application behaviour from how a device drives it, and requires neither an adapter for every operation nor a separate deployment for each domain. [Parnas, On the Criteria To Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623), "The Criteria" and "Improvement in Circular Shift Module" (p. 1056), identifies a remaining flaw in his preferred design: specifying the order of the shifts commits the implementation to an ordering that clients need not depend on. In "Hierarchical Structure" and "Conclusion" (pp. 1057–1058), he distinguishes the dependency hierarchy from the quality of information hiding.

**Editorial inference.** None of the sources says when finer boundaries should be drawn, so that timing is the owner's alone. Looking for a difficult or likely-to-change decision, avoiding speculative modules, and checking information hiding separately from the three-hop limit are this repository's interpretation of how to apply the position. So is reading Parnas's point as a check that anyone can run on their own interfaces, and presenting the two translation choices as something to weigh once a dependency appears.
