# Refactoring

This covers when to share repeated code, what to do when special cases keep piling up, and when to delete code that has been replaced.

## refactor-01

Move substantial duplicated logic into one shared implementation, but let small snippets repeat. Use judgement about how much logic is involved.

**Example:** Four features contain the same tax calculation, so it belongs in one shared function. A single line that trims whitespace can stay in each of them.

[Sources](references/sources.md#refactor-01)

## refactor-02

Treat increasingly brittle accommodations for edge cases as a signal to reconsider the underlying architecture. Investigate the cause before adding another special case.

**Example:** A shipping calculator has gained separate flags for downloads, gift cards and services, and each one broke something. The code wrongly assumes that every item is a parcel, so look at that assumption before adding a fourth flag.

[Sources](references/sources.md#refactor-02)

## refactor-03

Delete old internal code once its replacement works and every caller has moved, because version control keeps the history. This applies only when you know and control all the callers.

[Sources](references/sources.md#refactor-03)
