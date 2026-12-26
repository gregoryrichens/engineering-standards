# Performance

This covers when to prefer the faster of two implementations and when a faster but harder-to-read one is worth having.

## performance-01

### Position

Optimise time and storage complexity, and keep the code readable while you do. When two implementations are equally easy to understand, choose the more efficient one. When the efficient one is harder to understand, count the cost of that difficulty before you adopt it.

### Reasoning

Time complexity is how the work a program does grows as its input grows. Storage complexity is how the memory or disk it uses grows in the same way. If two versions are equally clear and one does less work or holds less data, the other has nothing to offer, so the efficient one is the better choice at no cost.

A faster version is often harder to read. It may keep a cache that has to be kept consistent, or it may combine two passes over the data into one. Everyone who later changes that code has to understand it first, and that cost is paid again on every change, while the speed-up only helps if the code is a part of the program where time is actually spent. This is why a harder-to-read version needs a reason, and the reason is a measured benefit.

Nicholas Nethercote's *The Rust Performance Book* makes the case for measuring. Its profiling chapter recommends finding out which parts of a program affect run time before putting effort into making any of them faster. Programmers are often wrong about where the time goes, so a change made on a guess may cost readability and gain nothing. Measure on a workload that looks like real use, with realistic amounts and kinds of data, because a small or artificial test can show a gain that disappears in production or hide one that matters.

### Scope and limits

The measurement step applies when the faster version is harder to understand. If both versions are equally clear, take the efficient one without measuring first.

There is no fixed size of improvement that justifies extra complexity. The owner asks you to weigh the measured benefit against the cost of understanding the code, and that depends on how often the code runs, how much the saving is worth and how many people will have to read it.

The Rust Performance Book is about finding the parts of a program that affect run time. It does not discuss storage or readability, so the advice on those is the owner's.

See [code-01](../code-design/principles.md#code-01) for how to judge whether code is easy enough to understand and change.

### Illustration

Editorial example. A service checks each incoming order against a list of blocked customer IDs by scanning the whole list every time. Putting the IDs in a set makes each check quicker and is no harder to read, so the developer makes that change without measuring. Later the developer considers replacing a simple report query with a hand-written cache that has to be invalidated whenever orders change. They first run the report against a copy of production-sized data and find that it takes 40 milliseconds and runs once a day. The cache would add code that is easy to get wrong for a saving nobody would notice, so they leave the query as it is.

### Basis

**Owner.** The position: optimise time and storage complexity while keeping the code readable, prefer the efficient version when both are understandable, and account for the cost of understanding a more elaborate solution.

**Source.** Nicholas Nethercote, [The Rust Performance Book, Profiling](https://github.com/nnethercote/perf-book/blob/bc7cb0d1bca9561dda9effd0f3d86112eab3e948/src/profiling.md#L1-L5), recommends measuring which parts of a program affect run time before investing optimisation effort. It supports measuring to find what affects run time. Storage and readability are the owner's additions, and the book does not address them.

**Editorial inference.** Applying the measurement step only when the faster version is harder to read, and measuring on a representative workload, is this repository's interpretation of the owner's decision. The explanation of why unclear code costs more is this repository's own.
