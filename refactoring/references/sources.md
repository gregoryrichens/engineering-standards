# Refactoring sources

## refactor-01

The owner decided that substantial duplicated logic is shared and small snippets may repeat. The sources below don't discuss how much duplication justifies sharing.

- [Ousterhout, *A Philosophy of Software Design*, 2nd ed., §6.1, p. 40](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=4) and [§6.5, p. 44](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=8): he separates how general an interface is from adding speculative features. A common operation should make today's uses easier, which supports building the shared version from what the existing copies do.
- [Fowler, Move Function](https://refactoring.com/catalog/moveFunction.html): overdraft behaviour moves from the code for an account into the code for the account's type, so the logic sits with the part of the program it is about. The passage isn't about duplication.

## refactor-02

- [Google, What to look for in a code review, Over-engineering](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md#L54-L61): it cautions against generalising for needs that nobody has shown. The principle differs because the special cases have already happened and broken things.
- [Ousterhout, 2nd ed., §6.8, pp. 48–49](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=12): a separate flag recording that a text editor has nothing selected creates extra branches in the code. Neither this passage nor the Google one treats repeated special cases as a sign of a wrong design.

## refactor-03

Deleting as soon as the replacement works and every caller has moved is the owner's decision.

- [Fowler, Published Interface](https://martinfowler.com/bliki/PublishedInterface.html), final two paragraphs: callers the maintainer controls are different from callers outside the maintainer's control. This supports finding out who the callers are before deleting, but not deleting straight after the migration.
