# Architecture sources

## architecture-01

Setting the obvious domain boundaries first and letting finer ones emerge is the owner's decision. It doesn't come from the passages below.

- [DDD Crew, Context Mapping, Upstream Downstream and Free](https://github.com/ddd-crew/context-mapping/blob/6362f2793fd57e8d6e0dc78ed1dbf797ce5aa6c8/README.md#L21-L31): it separates a relationship in which one party's changes affect another from genuine independence. It doesn't say how to deploy the areas.
- [DDD Crew, Context Mapping, Conformist and Anticorruption Layer](https://github.com/ddd-crew/context-mapping/blob/6362f2793fd57e8d6e0dc78ed1dbf797ce5aa6c8/README.md#L45-L55): it contrasts accepting another area's model as it is with isolating that model's concepts through translation. It doesn't say how to deploy the areas either.
- [Cockburn, The Hexagonal (Ports & Adapters) Architecture](https://alistair.cockburn.us/hexagonal-architecture/), "Intent" and "Motivation": it separates what an application does from how a device drives it. It requires neither an adapter for every operation nor a separate deployment for each domain.
- [Parnas, On the Criteria To Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623), "The Criteria" and "Improvement in Circular Shift Module" (p. 1056), "Hierarchical Structure" and "Conclusion" (pp. 1057–1058): in his preferred design for a keyword index, specifying the order of the circular shifts commits the implementation to an ordering that its callers don't need. He also separates the dependency hierarchy from the quality of information hiding.
