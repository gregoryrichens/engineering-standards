# Code design

How to shape code so that the people and agents who read it can understand and change it. Seven decisions, `code-01` to `code-07`.

Each section is complete on its own. **Position** is the owner's decision, stated at the strength the owner gave it. **Reasoning** explains why, using the sources named in **Basis**. **Scope and limits** says where the decision stops applying. **Illustration** is always an editorial example: it shows one way the decision might look, and nothing in it is a rule. **Basis** separates what the owner stated, what a source supports and what is editorial inference. Text marked "editorial" is the interpretation of this repository's editors, not the owner's or an author's.

## code-01

### Position

Optimise for the context a reader needs to understand a change. People remain involved even when agents write most of the code, so the reader may be either. Bloated or scattered implementations cost human attention and make agents repeat computation. Judge a convention by whether it improves comprehension for both.

### Reasoning

A change is only as safe as the reader's grasp of what it touches. When an implementation is padded, or its parts are spread across many places, the reader has to assemble the picture before they can judge the change. For a person that costs attention and raises the chance of an error while changing the code. For an agent it costs repeated work: locating and loading the related context again each time it is needed.

This gives a test for conventions. A convention earns its place by making a change easier to understand for people and agents. Familiarity and tidiness are not the test.

Google's review guidance treats difficulty in understanding code quickly, and the risk of introducing errors when changing it, as signs of complexity. John Ousterhout asks who needs to know a detail. In his text editor example the effect of a key is hidden in a text class, so the author of the user interface has to read that class to predict what a key will do. Giving the interface author control of the affected range removes that extra lookup. Editorial application: judge an abstraction by what a caller can safely decide without opening another file.

### Scope and limits

This is a test for choosing between conventions. It is not a convention itself and prescribes no layout, size or style. Editorial reading: bloat and scatter are both costs, and neither fewer lines nor fewer files is the aim in itself.

The agent cost is the owner's design judgement. The sources do not measure it, and no saving in tokens, time or money is claimed. Do not use this principle to justify a specific figure.

Where a later principle in this domain addresses a particular choice, such as entry points, file layout, naming or comments, follow that principle. Use this one to decide cases the others do not reach.

### Illustration

Editorial example. A feature's retry behaviour is set in four places: a constant in one file, an override in another, a decorator on the call and an environment variable. To change it, a person must find all four, and an agent must locate and load each of them every time it touches the feature. Gathering the decision into one place reduces both costs. That is one fix among several, and the example sets no rule about retries.

### Basis

**Owner.** The position, including the claim that bloated and scattered implementations cost human attention and repeated agent computation. The owner's addition that an agent repeatedly locating and loading related context is a cost to weigh is a design judgement.

**Source.** [Google, What to look for in a code review, Complexity](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md#L46-L61) treats difficulty understanding code quickly, and the risk of errors during change, as signs of complexity. [Ousterhout, *A Philosophy of Software Design*, 2nd ed., §6.4, pp. 43–44](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=7) explains a mechanism for reducing cognitive load.

**Editorial inference.** Using the text editor example to judge abstractions by what a caller can decide without opening another file is ours. Neither source measures agent token costs, and extending the concern to agents rests on the owner's judgement alone.

## code-02

### Position

Keep entry points declarative. Main files, route handlers and orchestrators should read as a sequence of domain operations. Move raw loops, complex conditionals, regular expressions and data transformations one level down, behind well-named functions or cohesive submodules.

### Reasoning

The entry point is where a reader decides which operation deserves a closer look. If it reads as the steps of the domain, in the domain's own words, the reader can make that decision in one pass. If it is full of parsing and looping, the mechanics compete with the sequence and the reader has to read all of it to find the step they care about.

Moving mechanics down does not need a new file. Moving them into a well-named function in the same module achieves the same result straight away, and a submodule is for mechanics that form a cohesive responsibility of their own (see [code-03](#code-03)).

Martin Fowler's catalogue shows why the same refactoring can run in either direction. Extract Function moves the details of printing an invoice into a named operation. Inline Function removes a predicate that merely restates a comparison. Editorial selection rule: extract a domain step when its name lets the caller reason about the workflow without opening it, and remove indirection when it only sends the reader elsewhere. Either way, keep low-level mechanics out of the entry point.

D. L. Parnas separates two things that are easy to confuse. A flowchart shows the order in which steps execute. A module boundary assigns responsibility for a decision. An orchestrator can therefore read in domain order without creating a separate file or module for every verb.

### Scope and limits

This applies to the places that sequence operations: main files, route handlers and orchestrators. It does not ask for every function to read as a list of steps.

A function that only restates or forwards to the next name adds a lookup and hides no mechanics. Do not add one. If one exists, Inline Function is the remedy.

A processing step does not automatically deserve its own module. Execution order is not ownership of a changeable decision. A module needs a decision of its own to hide, and "it happens at this point in the sequence" is not one. This is an editorial application of Parnas's distinction.

Each level that mechanics move down is one more step on the path from entry point to execution, and the ceiling in [code-04](#code-04) still applies. Names should also disclose effects, as [code-05](#code-05) requires, so the sequence is honest about what it does.

### Illustration

Editorial example. A sign-up handler parses the request body with a regular expression and nested conditionals, loops over the fields, builds a record and sends a welcome message. Rewritten, it reads: read the sign-up request, create the account, send the welcome message. The parsing sits in the function that reads the request, in the same file if it is short. If `create_account` did nothing but call `account_service.create_account`, it would add a name and hide nothing, so it would be better removed or given real work. None of this calls for one file per step.

### Basis

**Owner.** The position. The owner does not say how far down to move mechanics, or whether a function or a module should receive them.

**Source.** [Fowler, Extract Function](https://refactoring.com/catalog/extractFunction.html) moves the details of printing an invoice into a named operation. [Fowler, Inline Function](https://refactoring.com/catalog/inlineFunction.html) removes a predicate that merely restates a comparison. The catalogue shows the two as inverse transformations. [Parnas, On the Criteria To Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623), pp. 1056 and 1058, "The Criteria" and "Conclusion", separates execution order from the assignment of responsibility for a decision.

**Editorial inference.** The rule for choosing between extraction and inlining, the judgement that a forwarding wrapper adds a lookup without hiding anything, and the application of Parnas's distinction to orchestrators are ours.

## code-03

### Position

Organise by feature or domain. Keep related helpers together and avoid one function per file. Consider extracting a file when a sub-responsibility grows beyond roughly 150–200 lines, or when it is shared across domains. The range refers to the responsibility and is approximate. Crossing it does not force a split.

### Reasoning

Every extra file a reader must discover and open costs attention. An agent also spends context and compute reconstructing the relationships between pieces. Keeping the pieces of a feature together makes the likely scope of a change easier to see.

John Ousterhout weighs the cost of learning several tightly coupled functions against reading one cohesive implementation. Splitting by length alone can increase total complexity, so a split has to buy something more than shorter pieces.

D. L. Parnas supplies the test for what "together" should mean. In his keyword index several stages depend on the same representation of a line, so a change to storage spreads through the first design. When one module owns that representation and exposes operations on lines, the other modules can keep working. The test for locality is which readers or components must learn a fact when it changes. Putting files in one folder is not enough if each of them separately encodes the same decision.

The same test explains why sharing across domains is a reason to extract. Editorial reading: if several domains rely on one decision, one owner for it keeps each domain from encoding it again. Keeping everything local does not mean refusing to share.

The owner applies the same locality to this repository. The explanation of a source sits beside the decision it informs. A longer discussion moves into that domain's `references` folder only when the added detail would obscure the rule, and the conclusion stays in the principle.

### Scope and limits

The 150–200 line range is the owner's approximate cue to examine a responsibility. It is not a measurement of a file, and reaching it does not force a split. A cohesive responsibility of 170 lines can stay whole. The range refers to a code responsibility. It sets no length requirement for documents.

Genuine sharing across domains can justify extraction sooner than the range would. Editorial reading: sharing here means several domains depend on the same behaviour or decision, so that a change to it must reach all of them. Code that merely looks alike has not been shown to be shared.

The range is a separate matter from the three-hop ceiling in [code-04](#code-04). The range prompts a question about extracting a file. The ceiling limits how far a reader travels to trace an operation. Extracting a file adds a place to look, so check the path too.

Avoiding one function per file is the opposite failure. Splitting pieces apart because each is small, and they then have to be read together, increases the cost this principle exists to reduce.

### Illustration

Editorial example. A checkout feature keeps its handler, its validation and its pricing helpers in one folder. A reader changing the discount rules finds the related code beside it and does not search through folders grouped by kind, such as `controllers`, `models` and `utils`. In this repository, a change to the reasoning behind a code-design rule is made beside that rule, in the code-design domain. The root index only routes a reader to the section, so changing an explanation leaves navigation and every other domain untouched.

### Basis

**Owner.** The position, including the approximate 150–200 line cue and its qualification that crossing it forces no split. The owner supplied the range. No external study is claimed for it. The owner also extends the locality convention to this repository's own documentation.

**Source.** [Ousterhout, 2nd ed., §§9.8–9.9, p. 76](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=14) weighs the cost of learning several tightly coupled functions against reading one cohesive implementation, and shows that splitting by length alone can increase total complexity. The discussion concerns functions and modules. [Parnas, pp. 1054–1056](https://doi.org/10.1145/361598.361623), "What Is Modularization?", "Changeability" and "Comprehensibility", shows a change in storage spreading when several stages share a representation, and a single owning module preventing it.

**Editorial inference.** Applying Ousterhout's argument to file layout, applying it to domain documentation, reading Parnas's test as the meaning of "together", and the account of what counts as genuine sharing are ours.

## code-04

### Position

Cap abstraction depth at three hops from entry point to execution. A reader should never have to chase an operation through more than three files or wrapper layers. An abstraction earns its place by hiding complexity without making the execution path harder to trace.

### Reasoning

Each hop is a place the reader must open and keep in mind before they reach the code that does the work. A layer that only passes a call along costs a hop and hides nothing. An abstraction is worth its hop when it hides real complexity, and the path stays easy to follow.

Two ideas called "depth" are easy to confuse here. John Ousterhout's module depth is the amount of work hidden behind an interface. The owner's ceiling is the distance a reader travels to trace an operation. They measure different things. A single operation can hide a great deal of mechanics and be one hop from its caller. A chain of forwarding layers can be long and hide nothing.

Ousterhout favours depth over brevity when a split would leave pieces that cannot be understood separately. The owner's ceiling does not conflict with that. Put the complexity inside deep operations, and do not stack layers in front of them.

### Scope and limits

The number three is the owner's. No outside authority is claimed for it, and the sources neither support nor dispute it. The owner states it as a ceiling, not as a preference. The owner gave no exceptions.

The ceiling measures the trace from entry point to execution. It does not measure how well a module hides its decisions. Editorial reading: a short path can still leak a representation to every caller, so information hiding needs its own review.

The owner's wording is "files or wrapper layers" and does not say whether the entry point counts as the first hop, or how to count several wrappers in one file. Editorial reading: if a path sits at or near the limit, treat that as a prompt to remove a layer and not as an argument about how to count.

The 150–200 line cue in [code-03](#code-03) is a separate decision. It concerns when to examine a responsibility for extraction, and the ceiling concerns the length of a trace.

### Illustration

Editorial example. A request handler calls `OrderController.create`, which calls `OrderService.create`, which calls `OrderManager.create`, which calls `OrderRepository.create`, where the row is finally written. Three of the four layers forward the call unchanged. Removing two of them leaves a trace of two files and loses nothing the reader needed. In contrast, a payments module that holds request signing, retries and provider error handling may be one hop from the handler. It is deep but still easy to trace, and that is the pattern the owner's rule protects.

### Basis

**Owner.** The position and the ceiling of three hops. The owner states that an abstraction must hide complexity without making the path harder to trace. No outside authority is claimed for the number.

**Source.** [Ousterhout, 2nd ed., §9.8, p. 76](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=14) favours depth over brevity when a split makes the pieces impossible to understand separately.

**Editorial inference.** Distinguishing the amount of work hidden behind an interface from the distance a reader travels, and judging the two uses of depth compatible, is ours. So is the reading that a short path can still leak a representation, and the advice on paths near the limit.

## code-05

### Position

Choose names that communicate the result and any state change or external I/O. A caller should be able to anticipate the effects of an operation without opening its implementation.

### Reasoning

A caller decides whether to invoke an operation from its name. If the name does not disclose that the operation changes state or reaches outside the program, the caller has to open the implementation to learn what calling it does. That is the lookup [code-01](#code-01) is meant to remove.

Naming always involves a trade-off. Google's review guidance balances a name that fully describes what an item does against the cost of reading a long name. The owner settles part of that trade-off. External access and mutation affect the caller's decision to invoke an operation, so they should be disclosed even when the name gets longer.

### Scope and limits

What cannot be left out is the result, any state change and any external I/O. The position does not ask a name to narrate every step. Editorial reading: for details beyond those, the balance in the Google passage still applies, so a name should not grow longer than a caller's decision needs.

The position sets no naming convention, such as verb prefixes or capitalisation, and does not govern what a function should do. It governs what its name says.

When an obligation after the call cannot be expressed in the name, first try types and structure. If a caller obligation is still essential and cannot be inferred, [code-07](#code-07) governs whether a comment is justified.

### Illustration

Editorial example. A function named `generate_receipt` builds a receipt and also emails it to the customer. A developer who wants to preview the receipt sends an email by accident. Naming the two operations `build_receipt` and `email_receipt`, or naming the combined one `build_and_email_receipt`, lets the caller anticipate the effect before calling. The example does not say that functions must do only one thing.

### Basis

**Owner.** The position, including that result, state change and external I/O are the effects a name must communicate.

**Source.** [Google, What to look for in a code review, Naming](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md#L82-L86) balances a complete description of what an item does against the cost of reading its name.

**Editorial inference.** Reading the owner's position as the part of that trade-off that cannot be given up, and saying how it relates to the balance for other detail, is ours.

## code-06

### Position

Pass dependencies, configuration and state explicitly through typed arguments. Avoid global singletons, implicit context and dynamic mechanisms that make the flow difficult to trace statically.

### Reasoning

Editorial reasoning, drawn from the owner's aim. The owner wants dependencies to be visible where a reader traces an operation. A typed input shows what an operation needs and lets the caller supply it deliberately. Hidden state does the opposite: to understand the operation, the reader has to find where the state is initialised and in what order things run, which may be in files far from the code they are reading. That is the cost [code-01](#code-01) describes, and it falls on agents and people alike.

Dynamic mechanisms have a similar effect on tracing. If an operation is reached by a lookup that only resolves at run time, a person following the code and a tool searching it statically cannot see where the flow goes.

### Scope and limits

No source is cited for this principle. It rests on the owner's position and the reasoning above.

The position covers an operation's dependencies, configuration and state. It does not name a framework or technique, and plain arguments satisfy it. The owner gave no exceptions, and the owner's statement does not address languages without static types.

Where a case is unclear, the test is the owner's aim. Can a reader see, at the point where they trace the operation, what it depends on, without finding initialisation elsewhere? This is an editorial reading of the position.

### Illustration

Editorial example. A function `calculate_total(order)` reads the tax rate from a module-level settings object that the application loads at start-up. A reader of the call sees no sign that tax rates matter, and has to find the loading code to know what the result depends on. Passing the rates as a typed argument puts the dependency in the signature and lets the caller choose what to supply. A handler that is looked up from a string at run time is a second case: a search for the handler's name finds nothing.

### Basis

**Owner.** The position only. The wording "typed arguments" and the three things to avoid are the owner's.

**Source.** None. No external passage is claimed for this principle.

**Editorial inference.** The reasoning about visibility, hidden initialisation and static tracing, and the test for unclear cases, is ours.

## code-07

### Position

Set an exceptionally high bar for comments. First examine the architecture, file organisation, names and implementation. Retain a comment only when it communicates something essential to comprehension that those choices cannot adequately convey.

### Reasoning

A comment is more text for every reader to take in. Routine narration of what the code does spends their context and tells them nothing new. A comment that explains difficult code also treats the symptom. The owner's order is to ask first whether a better structure, file organisation or name would remove the difficulty, and to keep a comment only for what is left.

Google's review guidance points the same way, with a gentler test. It encourages simplifying code before commenting, reserves comments mainly for information the code cannot express, and allows explanation of difficult algorithms or regular expressions. It also separates interface documentation from implementation commentary. The owner applies a stricter test. Difficulty is a reason to try a better name or structure first, and a comment remains only if it communicates something essential.

**The disagreement.** John Ousterhout is more favourable to interface comments. He argues that a useful interface comment can spare a caller from inspecting a method body, and that encoding the whole contract in a name can harm readability. The strict policy is the owner's own, and it sets a higher threshold than his.

**The resolution.** Improve names, types and boundaries first. If a caller obligation is still essential and cannot be inferred from them, a precise comment at the boundary can cost less context than making every reader open the implementation. Such a comment meets the owner's test because it conveys something essential that the other choices cannot. This is an editorial application of the test, and it keeps the comment policy consistent with [code-01](#code-01).

### Scope and limits

The owner's wording is a high bar, not a ban. A comment can stay if it passes the test.

Implementation commentary that repeats what the code or its names already say fails the test. A contract comment at a boundary can pass it, but only when types and names have been tried and cannot carry the obligation.

The policy is the owner's and is stricter than the sources' general guidance. Do not cite Google's or Ousterhout's more permissive positions as the owner's.

### Illustration

Editorial example. A name can disclose that a function reserves stock. If the caller must release the reservation after a failed checkout and the interface cannot express that obligation, document it once at the boundary. A comment repeating that the function reserves stock adds nothing.

### Basis

**Owner.** The exceptionally high bar, the order of examination and the retention test.

**Source.** [Google, What to look for in a code review, Comments](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md#L88-L105) encourages simplification, reserves comments primarily for information code cannot express, allows explanations of difficult algorithms or regular expressions, and distinguishes interface documentation from implementation commentary. [Ousterhout, 2nd ed., §12.6, p. 100](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=16) argues that a useful interface comment can spare a caller from inspecting a method body, and that encoding the whole contract in a name can harm readability.

**Editorial inference.** The resolution, that a precise boundary comment may cost less context than reading the implementation and so passes the owner's test, is ours. It follows from the owner's test and from code-01, and is not stated by either source.
