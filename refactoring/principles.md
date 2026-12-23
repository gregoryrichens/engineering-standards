# Refactoring

When to share repeated code, when a run of special cases points at a faulty model and when to delete code that has been replaced. Three decisions, `refactor-01` to `refactor-03`.

Each section is complete on its own. **Position** is the owner's decision, stated at the strength the owner gave it. **Reasoning** explains why, using the sources named in **Basis**. **Scope and limits** says where the decision stops applying. **Illustration** is always an editorial example: it shows one way the decision might look, and nothing in it is a rule. **Basis** separates what the owner stated, what a source supports and what is editorial inference. Text marked "editorial" is the interpretation of this repository's editors, not the owner's or an author's.

## refactor-01

### Position

Extract and share substantial duplicated code. Small snippets may repeat. Use judgement about the amount of logic involved. The owner supplied no numerical threshold for duplication.

### Reasoning

Every copy of a piece of logic is a place that has to be found, read and changed whenever the logic changes. The cost grows with the amount of logic in the copy and with the number of copies. Against that stands the cost of a shared implementation: a name to learn, a place to look and a single piece of code that every caller now depends on. For substantial logic the first cost is the larger, so the owner wants it shared. For a small snippet the second cost can be the larger, so the owner lets it repeat. Size matters, and the owner set no fixed line count.

John Ousterhout separates the generality of an interface from adding features for needs nobody has yet. His point is that a common operation should make today's uses easier. Editorial reading: extract what the existing copies already do, and do not widen it to cover callers that do not exist.

Martin Fowler's Move Function shows overdraft behaviour moving from an account to its type, so that the behaviour sits with the responsibility it belongs to. Editorial reading: put substantial shared logic with the responsibility it implements, and let callers reach it from there. Where the shared behaviour already has a natural home, a new helper may not be needed. See [code-03](../code-design/principles.md#code-03) for keeping related material together.

### Scope and limits

The owner gave no numerical threshold, so none is stated here and none should be inferred. The decision rests on judgement about how much logic is involved. The file-size cue in [code-03](../code-design/principles.md#code-03) is a separate decision about when to extract a file. It is not a measure of duplication.

A shared name or a similar appearance does not establish shared behaviour. Editorial reading: share code only when the copies do the same thing for the same reason, so that a change to one should reach the others. Two pieces that look alike but answer to different rules should stay apart, because joining them ties together things that will change separately.

Extraction does not always help. Editorial reading: a function that only forwards to the next one adds a name and hides nothing, and extracting a small snippet can leave callers reading a wrapper and then the snippet. [code-02](../code-design/principles.md#code-02) covers forwarding wrappers and [code-04](../code-design/principles.md#code-04) covers how many layers a reader should have to cross. A responsibility that several copies share is the case where extraction pays for its extra name.

### Illustration

Editorial example. Three services each contain their own version of the rule for charging part of a month, with the same rounding and the same handling of leap years. A fix to one has already been missed in another. Moving the rule into the module that owns billing gives each service one call to make, and a later fix reaches all of them. In the same codebase, several handlers each trim whitespace from a header in one line. Leaving those alone costs less than naming and locating a helper. A `validate` function in the payments code and another in the address code share a name and a shape, but they check different things for different reasons. Merging them would join two rules that change separately. The example sets no rule about which cases to share.

### Basis

**Owner.** The position, including that substantial duplicated logic should be extracted, that small snippets may repeat, that the amount of logic is a matter of judgement and that no numerical threshold was given.

**Source.** Ousterhout, [§6.1, p. 40](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=4) and [§6.5, p. 44](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=8), separates the generality of an interface from adding speculative features, and holds that a common operation should make today's uses easier. [Fowler, Move Function](https://refactoring.com/catalog/moveFunction.html) shows overdraft behaviour moving from an account to its type.

**Editorial inference.** Weighing the cost of finding and coordinating several copies against the cost of understanding one shared implementation, locating substantial shared logic with the responsibility it implements, and the test that a shared name alone does not establish shared behaviour are ours. So are the account of when a wrapper only adds work and the advice not to widen an extraction beyond what the copies do.

## refactor-02

### Position

Treat increasingly brittle accommodations for edge cases as a signal to reconsider the underlying architecture. Investigate the cause before adding another special case.

### Reasoning

Each special case records that the code's model failed to fit a situation. One such case is ordinary. A growing set of them, each fragile and each making the next harder to add, is observed evidence that the model itself may be wrong. Adding another branch treats the latest symptom and leaves the cause in place, so the owner asks for the investigation first: which assumption keeps failing?

Google's review guidance cautions against generalising for imagined future needs. The owner's signal complements it. That caution is about needs nobody has shown. This signal comes from failures that have already happened, which is why it justifies a change of structure when speculation does not.

Ousterhout's example is a text editor that adds a separate flag for the absence of a selection, and so creates extra branches wherever the flag is checked. Editorial reading: the useful question is whether the normal representation can already express the edge condition. If it can, the special case disappears and so do its branches. Applied to a recurring exception, that means testing a simpler model before adding another flag.

### Scope and limits

This is not permission to generalise for imagined future needs. The trigger is repeated, observed brittleness. A guess that a case might arise someday is not a trigger.

Genuine business distinctions stay. Editorial reading: if the rule really differs for one kind of customer or product, because the business treats them differently, the special case is the right model and removing it would be an error. The investigation may well conclude that the case is genuine.

The position asks for an investigation and a reconsideration of the architecture. It does not say how many exceptions are too many, and it does not say what the better model will look like. "Increasingly brittle" is a judgement the reader has to make from the code in front of them.

### Illustration

Editorial example. A shipping calculator assumes every line item is a physical product with a weight. It first gains a branch for items without a weight, then a flag for digital downloads and then another for gift cards. Each branch has already broken a neighbouring one. Before adding a fourth, the team asks which assumption keeps failing. It is that every line item is a parcel. If a line item carries its own type and the calculator handles types, the three branches become three ordinary cases. By contrast, the rule that orders to one country need a customs form is a genuine business distinction and stays as a rule. The example does not say that every run of special cases means a redesign.

### Basis

**Owner.** The position: treating repeated brittle accommodations as a signal to reconsider the architecture, and investigating the cause before adding another special case.

**Source.** [Google, What to look for in a code review, Over-engineering](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md#L54-L61) cautions against generalising for imagined future needs. Ousterhout, [§6.8, pp. 48–49](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=12), examines the extra branches created by a separate flag for the absence of a text selection.

**Editorial inference.** Describing repeated brittle exceptions as observed evidence that the model may be wrong, and setting that signal against the Google caution, is ours. So are the question of whether the normal representation can already express the edge condition, applying it to recurring exceptions, and the point that genuine business distinctions stay.

## refactor-03

### Position

Delete superseded internal code once the replacement works and every caller has moved. Version control preserves the history. This answer concerned code whose callers are known and controlled.

### Reasoning

While the old implementation remains, a reader has to work out which of the two is live and which is left over, and has to keep a second path in mind when reasoning about a change. That is a cost of the kind [code-01](../code-design/principles.md#code-01) describes. The old code gives nothing back for it, since the replacement works and no caller still uses it. Version control keeps the old implementation recoverable, so deleting it loses nothing that cannot be fetched again.

The condition is what makes immediate deletion safe. The replacement must work and every caller must have moved. Martin Fowler's note on published interfaces distinguishes callers under the maintainer's control from callers outside it. That distinction is the reason to check who the callers are before removing a path. Removing the code immediately after migration is the owner's decision, and Fowler is cited for the distinction between kinds of caller.

### Scope and limits

The position covers code whose callers are known and controlled. Unknown external consumers fall outside the condition the owner stated. This section does not decide what to do about them, and the owner's answer should not be stretched to cover them.

A language-level `public` modifier alone does not settle whether outside callers exist. Editorial reading: the modifier says what the language allows other code to call. It does not say who the callers are. A public method in an application that only the owner's team builds and deploys may have none outside it. A public method in a library that other projects install may have many. The test is whether every caller is known and controlled, and not how the code is declared.

The two other conditions are part of the position and are not optional. If the replacement does not yet work, or a caller has not moved, the old code is still in use and stays.

### Illustration

Editorial example. A team replaces `legacy_export` with `export_report`. It moves every handler that called the old function, confirms that the application is deployed only by the team and that nothing outside the repository imports the old function, and deletes it in the same change. The history keeps it. Now take a client library whose `parse` function is public and installed by projects the maintainers have never seen. The modifier does not say who calls it. The position was given for known and controlled callers, so it does not settle this case. The example sets no rule for libraries.

### Basis

**Owner.** The position, including immediate deletion once the replacement works and every caller has moved, the role of version control and the limit that the answer concerned code whose callers are known and controlled.

**Source.** [Fowler, Published Interface](https://martinfowler.com/bliki/PublishedInterface.html), final two paragraphs, distinguishes callers under the maintainer's control from callers outside it.

**Editorial inference.** The point that a second path costs readers attention, the reading that unknown external consumers fall outside the stated condition, and the reading that a language-level `public` modifier alone cannot establish the compatibility obligation are ours. The sources do not say what to do about unknown consumers, and neither does the owner's statement.
