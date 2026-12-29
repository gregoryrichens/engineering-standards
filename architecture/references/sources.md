# Architecture sources

## architecture-01

- [DDD Crew, Context Mapping, Upstream Downstream and Free](https://github.com/ddd-crew/context-mapping/blob/6362f2793fd57e8d6e0dc78ed1dbf797ce5aa6c8/README.md#L21-L31). It explains how to tell when changes made by one team will affect another, and when two teams are truly independent.
- [DDD Crew, Context Mapping, Conformist and Anticorruption Layer](https://github.com/ddd-crew/context-mapping/blob/6362f2793fd57e8d6e0dc78ed1dbf797ce5aa6c8/README.md#L45-L55). It compares two ways of working with another team's model: using it as it is, or translating it into your own terms.
- [Cockburn, The Hexagonal (Ports & Adapters) Architecture](https://alistair.cockburn.us/hexagonal-architecture/), "Intent" and "Motivation". It shows how to keep an application's logic separate from the devices and services that connect to it.
- [Parnas, On the Criteria To Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623), "The Criteria" and "Improvement in Circular Shift Module" (p. 1056), "Hierarchical Structure" and "Conclusion" (pp. 1057–1058). It uses a small indexing program to show how a module can promise something its callers don't need, which then limits how the module can be written.
