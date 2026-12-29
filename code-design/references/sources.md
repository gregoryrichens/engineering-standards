# Code design sources

## code-01

The owner's judgement is that an agent repeatedly locating and loading related context is a cost worth weighing. Neither source measures that cost.

- [Google, What to look for in a code review, Complexity](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md#L46-L61): code is too complex when readers can't understand it quickly, or when developers are likely to introduce bugs as they change it.
- [Ousterhout, *A Philosophy of Software Design*, 2nd ed., §6.4, pp. 43–44](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=7): in his text editor example, the person writing the user interface has to read the text class to predict what a key press does. If the interface author chooses which text is affected instead, they no longer need to read it, which shows how to reduce what a reader has to know.

## code-02

- [Fowler, Extract Function](https://refactoring.com/catalog/extractFunction.html): the details of printing an invoice move into a named function. This supports moving mechanics out of the code that coordinates the work.
- [Fowler, Inline Function](https://refactoring.com/catalog/inlineFunction.html): a function whose body only restates a comparison is removed. This is the opposite move to Extract Function, so it supports the principle only in showing that a function must add something to be worth having.
- [Parnas, On the Criteria To Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623), pp. 1056 and 1058, "The Criteria" and "Conclusion": the order in which steps run is separate from who takes responsibility for a decision that may change. The steps an entry point lists therefore don't each need a module of their own.

## code-03

The 150–200 line range is the owner's own number, and no outside source supports it.

- [Ousterhout, 2nd ed., §§9.8–9.9, p. 76](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=14): when several functions depend closely on each other, a reader has to learn all of them anyway, so one cohesive implementation can be easier to follow than several pieces. Splitting by length alone can therefore increase total complexity. He was writing about functions and modules, not files.
- [Parnas, On the Criteria To Be Used in Decomposing Systems into Modules, pp. 1054–1056](https://doi.org/10.1145/361598.361623), "What Is Modularization?", "Changeability" and "Comprehensibility": in his first design for a keyword index, several stages depend on how a line of text is stored, so a change to the storage changes all of them. A single module that owns the storage prevents that.

## code-04

The limit of three hops is the owner's own and doesn't come from published research.

- [Ousterhout, 2nd ed., §9.8, p. 76](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=14): he prefers depth to brevity when a split would leave pieces that can't be understood separately. His idea of depth is how much work a module hides, while the owner's limit is how far a reader has to travel, so the passage supports putting complexity inside a module but not the limit of three.

## code-05

That a name must show state changes and outside access, even when it gets longer, is the owner's decision.

- [Google, What to look for in a code review, Naming](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md#L82-L86): a name should be long enough to communicate what the item is or does, without being so long that it becomes hard to read. It doesn't say which effects a name has to show.

## code-06

This is the owner's own decision and cites no outside source.

## code-07

The owner is stricter about comments than Google and Ousterhout, so neither source supports the rule itself.

- [Google, What to look for in a code review, Comments](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md#L88-L105): it encourages simplifying code before commenting on it, and keeps comments mainly for information that code can't express. It also allows comments that explain difficult algorithms or regular expressions, which the owner doesn't.
- [Ousterhout, 2nd ed., §12.6, p. 100](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=16): a good interface comment can save a caller from reading a method's body, and putting a whole contract into a name can make code harder to read. He is more favourable to interface comments than the owner is.
