# Refactoring sources

## refactor-01

- [Ousterhout, *A Philosophy of Software Design*, 2nd ed., §6.1, p. 40](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=4) and [§6.5, p. 44](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=8). It recommends designing shared code around what its callers need today, without adding features for needs that may never come.
- [Fowler, Move Function](https://refactoring.com/catalog/moveFunction.html). It shows an overdraft charge moving from an account to the account's type.

## refactor-02

- [Google, What to look for in a code review, Over-engineering](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md#L54-L61). It warns against building for needs that nobody has yet.
- [Ousterhout, 2nd ed., §6.8, pp. 48–49](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=12). It shows how a separate flag for "nothing is selected" adds unnecessary special cases to a text editor.

## refactor-03

- [Fowler, Published Interface](https://martinfowler.com/bliki/PublishedInterface.html), final two paragraphs. It explains why code used by people outside your control is harder to change than code whose callers you can update yourself.
