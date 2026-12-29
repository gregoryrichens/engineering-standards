# Code design sources

## code-01

- [Google, What to look for in a code review, Complexity](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md#L46-L61). Code is too complex if people can't understand it quickly or are likely to introduce bugs when they change it.
- [Ousterhout, *A Philosophy of Software Design*, 2nd ed., §6.4, pp. 43–44](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=7). It uses a text editor to show how a better interface means a developer no longer has to read another class to know what a key press will do.

## code-02

- [Fowler, Extract Function](https://refactoring.com/catalog/extractFunction.html). It shows how to move the details of printing an invoice into a function with a clear name.
- [Fowler, Inline Function](https://refactoring.com/catalog/inlineFunction.html). It shows a small function being replaced by its own body, which reads as clearly as the name did.
- [Parnas, On the Criteria To Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623), pp. 1056 and 1058, "The Criteria" and "Conclusion". It explains why the steps of a process don't each need a module of their own.

## code-03

- [Ousterhout, 2nd ed., §§9.8–9.9, p. 76](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=14). It explains why closely related functions can be easier to understand together than split into smaller pieces.
- [Parnas, On the Criteria To Be Used in Decomposing Systems into Modules, pp. 1054–1056](https://doi.org/10.1145/361598.361623), "What Is Modularization?", "Changeability" and "Comprehensibility". It shows how several parts of a program have to change together when they all depend on how the same data is stored.

## code-04

- [Ousterhout, 2nd ed., §9.8, p. 76](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=14). It explains why splitting code into smaller pieces doesn't help if you still have to read all of them to understand any one.

## code-05

- [Google, What to look for in a code review, Naming](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md#L82-L86). A name should be long enough to say what something is or does, but short enough to read easily.

## code-07

- [Google, What to look for in a code review, Comments](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md#L88-L105). It recommends making code simpler before adding a comment to explain it. It also accepts comments that explain regular expressions and difficult algorithms.
- [Ousterhout, 2nd ed., §12.6, p. 100](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=16). It makes the case for comments that let someone use a method without reading its code.
