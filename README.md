A cookbook of engineering standards to be referenced by humans and agents.

Each standard is a decision the owner has made about how to build software. It comes with the reasoning behind it, the limits of where it applies and the basis it rests on, so that a reader can apply it without having heard the original discussion.

## Domains

- [code-design](code-design/principles.md): `code-01` to `code-07`. Reader context, entry points, locality, abstraction depth, naming, explicit data flow and comments.
- [refactoring](refactoring/principles.md): `refactor-01` to `refactor-03`. Sharing repeated code, repeated special cases and deleting superseded code.
- [product-development](product-development/principles.md): `product-01` to `product-03`. The first integration, early use by real users and planning what follows the first release.
- [architecture](architecture/principles.md): `architecture-01`. Which module boundaries to set at the start and which to leave until the code shows a need.
- [distributed-systems](distributed-systems/principles.md): `distribution-01`. Payments whose outcome is unknown, retries and duplicate charges.
- [security](security/principles.md): `security-01` to `security-02`. Limiting what access grants allow and how long they last, keeping credentials away from agents and granting preapproved low-risk access automatically.
- [dependencies](dependencies/principles.md): `dependencies-01`. Choosing a library over hand-built code and checking that it is safe to trust.
- [performance](performance/principles.md): `performance-01`. When a faster or lighter implementation is worth a loss in readability, and measuring first.
- [testing](testing/principles.md): `testing-01`. Choosing which tests to write by the confidence they add.

## Finding a decision

1. Open [`index.json`](index.json). It is a UTF-8 JSON array with one record per decision. Each record has an `id`, a `category` (the domain folder), a `path`, a `question` the decision answers, `terms` a reader might search for and an `applies_when` description of the situation.
2. Compare your situation with `question` and `applies_when`. A matching term is a candidate and does not prove the decision applies. Take every record that could apply, since one situation can touch more than one decision.
3. Open the `path` and find the line that contains exactly `## <id>`. Read to the next level-two heading, or to the end of the file. The index and that one section are enough for the normal decision.

Each section has five headings, always in this order:

- **Position**: the owner's decision, at the strength the owner gave it.
- **Reasoning**: why the owner holds it.
- **Scope and limits**: where it stops applying.
- **Illustration**: an editorial example. It shows one way the decision might look and is never a rule.
- **Basis**: what the owner stated, what a source supports and what is editorial inference.

Positions are the owner's. Where text is interpretation by this repository's editors, it is marked editorial.

## No matching position

If no record governs your question, do not stretch the nearest one to fit. Report a gap: state the question, the records you checked and why none applied. A missing position is a finding, and the owner decides whether to record one.

## Citing a decision

Cite the repository revision, the path and the ID. For example: `engineering-standards`, commit `<full commit hash>`, `code-design/principles.md`, `code-03`. The revision keeps the citation true if the text later changes.

## Revising a decision

- Keep the ID. Do not reuse an ID that has been retired.
- A change to an owner's position needs the owner's decision. Editorial changes to reasoning, limits, illustrations and basis do not change the position and need review for accuracy.
- Change the explanation in the section it belongs to, beside the decision it informs. Do not copy it into other sections or build a separate bibliography. If a comparison would interrupt the principle, move it to a file under that domain's `references` folder and keep its conclusion in the section.
- Keep the five headings and their order. Label every illustration as an editorial example.
- If the question, search terms or situation change, update the matching record in `index.json`. Keep policy out of the index. It routes a reader to a section and does not restate it.
- Check that every ID in `index.json` matches exactly one `## <id>` heading and that every link resolves.

## What this repository does not cover

Applications keep their own choices of language, linting, build and deployment tooling, and any local exceptions to a standard.
