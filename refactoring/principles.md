# Refactoring

This covers when to share repeated code, what to do when special cases keep piling up, and when to delete code that has been replaced.

## refactor-01

### Position

Extract and share substantial duplicated code. Small snippets may repeat. Use judgement about the amount of logic involved.

### Reasoning

When the same logic exists in several places, anyone who changes it has to find every copy and make the same change in each one. If they miss a copy, the program behaves differently depending on which copy runs. Putting the logic in one shared function means there is only one place to change.

Sharing also has a cost, because a reader then has to leave the code they are in and open the shared function to see what it does. That is worth it for a long calculation, but not for a line or two that they could have understood at a glance.

Once you have decided to share something, two authors suggest how to shape it. John Ousterhout, in *A Philosophy of Software Design*, separates an interface that handles many uses from one padded with features for needs nobody has yet. He argues that a shared operation should make today's uses simpler, so build it from what the existing copies do, and leave out options that no caller needs.

Martin Fowler's Move Function refactoring gives an example of where shared logic belongs. In it, overdraft behaviour moves from the account to the account's type, so the behaviour sits with the thing it is about. If the logic you are about to share already has a natural home like that, put it there. You may not need a new helper at all. See [code-03](../code-design/principles.md#code-03) for keeping related code together.

### Scope and limits

The owner gave no figure for how many lines or copies make duplication substantial, so decide case by case from how much logic is involved and how many places hold it. The line count in [code-03](../code-design/principles.md#code-03) says when to split a file into several. It does not measure duplication, so don't use it here.

Share code only when the copies do the same thing for the same reason, so that a change to one should also reach the others. Two pieces of code that have the same name or look alike but follow different rules should stay separate. If you join them, a change to one rule would also change the other, or the shared code would need switches to tell them apart.

Don't extract a function that only passes a call on to another function. It adds a name for the reader to learn and hides nothing, because they have to open it to find that out. The same goes for a snippet of a line or two: callers end up reading a wrapper and then the snippet. [code-02](../code-design/principles.md#code-02) covers forwarding wrappers and [code-04](../code-design/principles.md#code-04) covers how many layers a reader should have to cross. Extraction does pay off when several copies carry out one responsibility, because the new name then stands for something a reader would otherwise have to work out from each copy.

### Illustration

Editorial example. Three services each contain their own version of the rule for charging part of a month, with the same rounding and the same handling of leap years, and someone has already fixed a bug in one copy and missed the others. Moving the rule into the module that owns billing means each service makes one call, and the next fix reaches all three. In the same codebase, several handlers each trim whitespace from a header in a single line. Those can stay as they are, because naming a helper and finding it again would cost more than the line saves.

### Basis

**Owner.** The position: share substantial duplicated logic, let small snippets repeat, and judge by how much logic is involved. The owner gave no number for what counts as substantial.

**Source.** Ousterhout, [§6.1, p. 40](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=4) and [§6.5, p. 44](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=8), separates how general an interface is from adding speculative features, and says a common operation should make today's uses easier. [Fowler, Move Function](https://refactoring.com/catalog/moveFunction.html) shows overdraft behaviour moving from an account to its type.

**Editorial inference.** These parts are this repository's own reasoning, not the owner's or the authors': weighing the cost of changing several copies against the cost of reading one shared function; using Ousterhout to build the shared code only from what the copies do; reading Fowler's example as "put shared logic with the thing it is about"; the requirement that copies do the same thing for the same reason; and the advice on forwarding wrappers.

## refactor-02

### Position

Treat increasingly brittle accommodations for edge cases as a signal to reconsider the underlying architecture. Investigate the cause before adding another special case.

### Reasoning

Code is built on assumptions about the situations it will handle, and an edge case that needs its own workaround is one those assumptions did not cover. One or two of these are normal. When the workarounds keep coming, and each new one breaks something or makes the next change harder, the original assumptions are probably wrong. Another workaround would leave that mistake in place, so find out which assumption is failing before you add one.

This differs from the usual warning against generalising too early. Google's code review guidance tells reviewers to watch for over-engineering, meaning flexibility built for needs nobody has shown. Repeated brittle special cases are a different signal, because the failures have already happened. Changing the structure then answers something you have seen in the code, and not something you have guessed might come.

John Ousterhout gives an example from a text editor. If the code uses a separate flag to record that nothing is selected, every place that checks the flag needs an extra branch. The useful question is whether the way the code normally represents a selection can already express "nothing selected". If it can, the flag and all its branches can go. For a recurring exception, this suggests trying a simpler model before adding another flag.

### Scope and limits

Act on special cases that have already happened and keep breaking things. A guess that some case might arise one day is no reason to restructure the code or build a general mechanism for it.

Some special cases are correct. If the business really treats one kind of customer or product differently, the special case is the right model, and removing it would introduce an error. The investigation may well conclude that, and then you keep the case.

The owner has not said how many special cases are too many, or what the better model should look like. Judge "increasingly brittle" from the code in front of you: look at whether new cases break old ones, or whether each one is harder to add than the last.

### Illustration

Editorial example. A shipping calculator assumes every line item is a physical product with a weight. It first gains a branch for items without a weight, then a flag for digital downloads, then another for gift cards, and each new branch has broken one of the others. Before adding a fourth, the team asks which assumption keeps failing, and finds that it is the assumption that every line item is a parcel. If each line item carries its own type and the calculator handles types, the three branches become three ordinary cases. The rule that orders to one country need a customs form is different, because it reflects a real requirement of shipping to that country, so it stays.

### Basis

**Owner.** The position: repeated brittle accommodations are a signal to reconsider the architecture, and the cause should be investigated before another special case is added.

**Source.** [Google, What to look for in a code review, Over-engineering](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md#L54-L61) cautions against generalising for imagined future needs. Ousterhout, [§6.8, pp. 48–49](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=12), examines the extra branches created by a separate flag for the absence of a text selection.

**Editorial inference.** These parts are this repository's own reasoning: treating repeated brittle exceptions as observed evidence that the model may be wrong, and setting that against Google's caution about imagined needs; turning Ousterhout's example into the question of whether the normal representation can already express the edge condition; and the point that genuine business distinctions stay.

## refactor-03

### Position

Delete superseded internal code once the replacement works and every caller has moved. Version control preserves the history. This applies to code whose callers are known and controlled.

### Reasoning

While the old implementation stays, anyone reading the code has to work out which version is in use, and has to keep the second one in mind when judging a change. That is the kind of cost [code-01](../code-design/principles.md#code-01) describes: it takes the reader's attention and gives nothing back, because the replacement works and no caller uses the old code. Deleting it loses nothing, because version control keeps the history and the old code can be fetched from there.

Delete only when two things are true: the replacement works, and every caller has moved to it. Until then the old code is still in use. To know that every caller has moved, you need to know who the callers are. Martin Fowler's note on published interfaces separates callers the maintainer controls from callers outside the maintainer's control. If you control every caller, you can find each one, move it and check that none is left. If outsiders call the code, you cannot do that, and deleting it could break code you will never see. So find out who calls the old code before you delete it.

### Scope and limits

This applies when every caller is known and controlled, as with an internal module used only by your own team's services. If the code may have callers you cannot see, such as projects that install your library, the owner's decision does not cover it and neither do the sources, which say nothing about what to do. Decide that case separately.

The `public` modifier tells you what the language lets other code call, and not who does call it. A public method in an application that only your team builds and deploys may have no callers outside it, while a public method in a library that other projects install may have many. So decide by finding out who the callers are, and not by how the code is declared.

Both conditions in the position apply. If the replacement does not work yet, or a caller has not moved, keep the old code.

### Illustration

Editorial example. A team replaces `legacy_export` with `export_report`. It moves every handler that called the old function, confirms that only the team deploys the application and that nothing outside the repository imports `legacy_export`, and deletes the old function in the same change. The history keeps it if anyone needs it. A public `parse` function in a client library that projects the maintainers have never seen have installed is a different case. The maintainers cannot tell who calls it, so this principle gives them no answer.

### Basis

**Owner.** The position: delete immediately once the replacement works and every caller has moved, rely on version control for the history, and apply this to code whose callers are known and controlled.

**Source.** [Fowler, Published Interface](https://martinfowler.com/bliki/PublishedInterface.html), final two paragraphs, separates callers under the maintainer's control from callers outside it. It supports the need to check who the callers are, but not the decision to delete straight after migration, which is the owner's.

**Editorial inference.** These parts are this repository's own reasoning: that keeping a second path costs readers attention; that unknown external consumers fall outside the condition the owner stated; and that a language-level `public` modifier alone cannot show whether outside callers exist. Neither the sources nor the owner say what to do about unknown consumers.
