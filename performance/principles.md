# Performance

This covers when to prefer the faster of two implementations and when a faster but harder-to-read one is worth having.

## performance-01

When two versions are equally easy to understand, choose the one with better time and storage complexity. When the more efficient version is harder to read, weigh the gain against the cost of understanding it.

**Example:** A cache would speed up a report that takes 40 milliseconds and runs once a day. Nobody would notice the difference, so keep the simple query.

[Sources](references/sources.md#performance-01)
