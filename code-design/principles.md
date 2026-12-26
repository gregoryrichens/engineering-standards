# Code design

This covers how to shape code so that the people and agents who read it can understand and change it.

## code-01

### Position

Optimise for the context a reader needs to understand a change. People remain involved even when agents write most of the code, so the reader may be a person or an agent. Bloated or scattered implementations cost people attention and make agents repeat computation. Judge a convention by whether it improves comprehension for both.

### Reasoning

Someone changing code can only judge whether the change is safe if they understand what it touches. If the implementation is padded, or its parts are spread across many places, they have to piece the picture together before they can start. A person pays for that in attention and is more likely to make a mistake. An agent pays by locating and loading the same related context again each time it needs it.

So when you are choosing between two conventions, ask which one makes a change easier to understand for both kinds of reader. Familiarity and tidiness are not reasons in themselves.

Google's review guidance calls code complex when it is hard to understand quickly or when changing it is likely to introduce errors, which is the same cost seen from the reviewer's side. John Ousterhout gives a way to apply it: ask who needs to know a given detail. In his text editor example, what a key press does is decided inside a text class, so whoever writes the user interface has to read that class to predict the result. If the interface author controls the range of text that is affected, that extra reading disappears. Applied to your own code, this means judging an abstraction by what its caller can safely decide without opening another file.

### Scope and limits

This principle helps you choose between conventions. It does not prescribe a layout, a size or a style. Bloat and scatter both cost the reader something, so fewer lines and fewer files are not goals in themselves. A short file that sends the reader to five others can be harder to follow than a longer one that holds everything.

The cost to agents is the owner's design judgement. The sources don't measure it, so don't quote a saving in tokens, time or money on the strength of this principle.

When a later principle covers a specific choice, such as entry points, file layout, naming or comments, follow that one. Use this principle for the cases the others don't reach.

### Illustration

Editorial example. A feature's retry behaviour is set in four places: a constant in one file, an override in another, a decorator on the call and an environment variable. To change it, a person has to find all four, and an agent has to locate and load each of them every time it touches the feature. Gathering the decision into one place reduces both costs. That is one possible fix among several.

### Basis

**Owner.** The position, including the judgement that an agent repeatedly locating and loading related context is a cost worth weighing.

**Source.** [Google, What to look for in a code review, Complexity](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md#L46-L61) treats code that is hard to understand quickly, and likely to cause errors when changed, as complex. [Ousterhout, *A Philosophy of Software Design*, 2nd ed., §6.4, pp. 43–44](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=7) explains how to reduce what a reader has to know. Neither source measures agent costs.

**Editorial inference.** Using the text editor example as a test for abstractions is this repository's interpretation.

## code-02

### Position

Keep entry points declarative. Main files, route handlers and orchestrators should read as a sequence of domain operations. Move raw loops, complex conditionals, regular expressions and data transformations one level down, behind well-named functions or cohesive submodules.

### Reasoning

The entry point is where a reader decides which operation deserves a closer look. If it lists the steps of the domain in the domain's own words, such as read the request, create the account and send the welcome message, the reader can pick the step that matters in one pass. If parsing, loops and conditionals are mixed in with those steps, the reader has to read all of it to find the one they care about.

Moving the mechanics down does not need a new file. Putting them in a well-named function in the same module has the same effect straight away. Create a submodule only when the mechanics form a responsibility of their own (see [code-03](#code-03)).

Martin Fowler's catalogue shows that the same refactoring can run in either direction. Extract Function takes the details of printing an invoice and puts them in a named function. Inline Function does the reverse, removing a small function whose body only restates a comparison. So extract a domain step when its name lets the caller understand the workflow without opening it, and inline a function when all it does is send the reader somewhere else. In both cases, keep low-level mechanics out of the entry point.

D. L. Parnas separates two things that are easy to confuse. A flowchart shows the order in which steps run, while a module boundary gives one module responsibility for a decision that may change. A step happening second is therefore not a reason for it to be a module. An orchestrator can read in domain order without a separate file for every verb.

### Scope and limits

This applies to the places that sequence operations: main files, route handlers and orchestrators. It doesn't ask every function to read as a list of steps.

A function that only calls the next function under a new name adds a lookup and hides nothing, so don't add one. If one already exists, Inline Function removes it.

The order in which steps run doesn't by itself justify a module for each step. A module is worth having when it owns a decision that could change and keeps it from spreading, and "it happens at this point in the sequence" is not such a decision.

Each level that mechanics move down is one more hop on the path from entry point to execution, and the ceiling in [code-04](#code-04) still applies. Names should also disclose effects, as [code-05](#code-05) requires, so that the sequence tells the reader honestly what it does.

### Illustration

Editorial example. A sign-up handler parses the request body with a regular expression and nested conditionals, loops over the fields, builds a record and sends a welcome message. Rewritten, it reads: read the sign-up request, create the account, send the welcome message. The parsing sits inside the function that reads the request, in the same file if it is short. If `create_account` did nothing except call `account_service.create_account`, it would add a name and hide nothing, so it should be removed or given real work. None of this needs one file per step.

### Basis

**Owner.** The position: entry points read as domain steps, and mechanics move down behind well-named functions or submodules.

**Source.** [Fowler, Extract Function](https://refactoring.com/catalog/extractFunction.html) moves the details of printing an invoice into a named operation, and [Fowler, Inline Function](https://refactoring.com/catalog/inlineFunction.html) removes a predicate that merely restates a comparison, so the catalogue treats the two as inverses. [Parnas, On the Criteria To Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623), pp. 1056 and 1058, "The Criteria" and "Conclusion", separates the order in which steps execute from the assignment of responsibility for a decision.

**Editorial inference.** This repository chose the rule for deciding between extracting and inlining, and the view that a forwarding wrapper adds a lookup without hiding anything. Applying Parnas's distinction to orchestrators is also its interpretation.

## code-03

### Position

Organise by feature or domain. Keep related helpers together and avoid one function per file. Consider extracting a file when a sub-responsibility grows beyond roughly 150–200 lines, or when it is shared across domains. The range refers to the responsibility and is approximate. Crossing it does not force a split.

### Reasoning

Every extra file that a reader has to find and open costs attention, and an agent also spends context and compute working out how the pieces relate. Keeping the pieces of a feature together makes it easier to see how far a change is likely to reach.

John Ousterhout weighs the cost of learning several tightly coupled functions against the cost of reading one cohesive implementation. Splitting code only because it is long can increase the total complexity, so a split has to buy something more than shorter pieces.

D. L. Parnas supplies a test for what "together" should mean. In his keyword index program, several stages depend on how a line of text is stored, so a change to the storage format forces a change in every stage of the first design. When one module owns the line representation and offers operations on lines, the other modules keep working after the change. The test for locality is therefore which readers or components must learn about a fact when it changes. Putting files in one folder is not enough if each of them separately builds in the same decision.

The same test explains why sharing across domains is a reason to extract. If several domains rely on one decision, giving it one owner stops each domain from building it in again. Keeping everything local does not mean refusing to share.

The owner applies the same idea to this repository's documentation. The explanation of a source sits next to the decision it informs. A longer discussion goes into that domain's `references` folder only when the extra detail would bury the rule, and the conclusion stays with the principle.

### Scope and limits

The 150–200 line range is the owner's approximate prompt to look at a responsibility. It is not a measurement of a file, and reaching it never forces a split. A cohesive responsibility of 170 lines can stay whole. The range applies to code and sets no length for documents.

Genuine sharing across domains can justify extracting sooner than the range would. Here, sharing means that several domains depend on the same behaviour or decision, so that a change to it has to reach all of them. Code that merely looks alike has not been shown to be shared.

The range is separate from the three-hop ceiling in [code-04](#code-04). The range prompts the question of whether to extract a file, while the ceiling limits how far a reader travels to trace an operation. Extracting a file adds a place to look, so check the path as well.

Putting one function in each file is the opposite failure. If pieces are split apart because each is small, and a reader then has to read them together, the split increases the cost this principle exists to reduce.

### Illustration

Editorial example. A checkout feature keeps its handler, its validation and its pricing helpers in one folder. A developer changing the discount rules finds everything related next to the rules, and doesn't have to search folders grouped by kind, such as `controllers`, `models` and `utils`. If the pricing helpers later grow past about 200 lines and the subscription feature starts using the same pricing rules, that is the moment to move them into a shared pricing module that both features call.

### Basis

**Owner.** The position, including the approximate 150–200 line range and the point that crossing it forces no split. The owner supplied the range, and no outside study supports it. The owner also decided that this repository's documentation follows the same locality.

**Source.** [Ousterhout, 2nd ed., §§9.8–9.9, p. 76](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=14) weighs the cost of learning several tightly coupled functions against reading one cohesive implementation, and shows that splitting by length alone can increase total complexity. His discussion is about functions and modules. [Parnas, pp. 1054–1056](https://doi.org/10.1145/361598.361623), "What Is Modularization?", "Changeability" and "Comprehensibility", shows a storage change spreading through several stages that share a representation, and a single owning module preventing it.

**Editorial inference.** Applying Ousterhout's argument to file layout, reading Parnas's test as the meaning of "together", and the account of what counts as genuine sharing are this repository's interpretation.

## code-04

### Position

Cap abstraction depth at three hops from entry point to execution. A reader should never have to chase an operation through more than three files or wrapper layers. An abstraction earns its place by hiding complexity without making the execution path harder to trace.

### Reasoning

Each hop is another place the reader has to open and keep in mind before they reach the code that does the work. A layer that only passes a call along costs a hop and hides nothing. An abstraction is worth its hop when it hides real complexity and the path stays easy to follow.

Two ideas that both get called "depth" are easy to mix up here. John Ousterhout's module depth is how much work is hidden behind an interface. The owner's ceiling is how far a reader has to travel to trace an operation. A single operation can hide a great deal of mechanics and still be one hop from its caller, and a chain of forwarding layers can be long and hide nothing.

Ousterhout prefers depth to brevity when splitting a module would leave pieces that can't be understood separately. That doesn't conflict with the owner's ceiling. Put the complexity inside deep operations, and don't stack extra layers in front of them.

### Scope and limits

The number three is the owner's, and no outside authority is claimed for it. The sources neither support nor dispute it. The owner states it as a ceiling, not as a preference.

The ceiling measures the trace from entry point to execution. It doesn't measure how well a module hides its decisions, and a short path can still leak a representation to every caller, so review information hiding separately.

The owner's wording is "files or wrapper layers". It is undecided whether the entry point counts as the first hop, and how to count several wrappers in one file. So if a path is at or near the limit, remove a layer instead of arguing about how to count.

The 150–200 line prompt in [code-03](#code-03) is a separate decision. It concerns when to look at a responsibility for extraction, while this ceiling concerns the length of a trace.

### Illustration

Editorial example. A request handler calls `OrderController.create`, which calls `OrderService.create`, which calls `OrderManager.create`, which calls `OrderRepository.create`, where the row is finally written. Three of the four layers pass the call along unchanged. Removing two of them leaves a trace of two files, and the reader loses nothing they needed. A payments module that handles request signing, retries and provider error handling is different. It can be one hop from the handler, and it is both deep and easy to trace, which is the pattern the owner's rule protects.

### Basis

**Owner.** The position and the ceiling of three hops. The owner requires that an abstraction hide complexity without making the path harder to trace.

**Source.** [Ousterhout, 2nd ed., §9.8, p. 76](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=14) prefers depth to brevity when a split would leave pieces that can't be understood separately.

**Editorial inference.** Separating the work hidden behind an interface from the distance a reader travels, and treating the two meanings of depth as compatible, is this repository's interpretation. So are the point that a short path can still leak a representation and the advice about paths near the limit.

## code-05

### Position

Choose names that communicate the result and any state change or external I/O. A caller should be able to anticipate the effects of an operation without opening its implementation.

### Reasoning

A caller decides whether to invoke an operation by reading its name. If the name doesn't show that the operation changes state or reaches outside the program, the caller has to open the implementation to find out what calling it does. That is the extra lookup [code-01](#code-01) aims to remove.

Naming always involves a trade-off. Google's review guidance balances a name that fully describes what an item does against the cost of reading a long name. The owner settles part of that trade-off. Reaching outside the program and changing state both affect whether a caller should invoke the operation, so a name must disclose them even when that makes it longer.

### Scope and limits

The result, any state change and any external I/O must always appear in the name. Beyond those, a name doesn't have to narrate every step, and the balance in the Google guidance still applies, so a name shouldn't grow longer than a caller needs to decide whether to call it.

This principle sets no naming convention, such as verb prefixes or capitalisation, and doesn't govern what a function should do. It governs what its name tells the caller.

If an obligation that follows the call can't be expressed in the name, first try types and structure. If a caller obligation is still essential and can't be inferred, [code-07](#code-07) decides whether a comment is justified.

### Illustration

Editorial example. A function named `generate_receipt` builds a receipt and also emails it to the customer. A developer who only wants to preview the receipt sends an email by accident. If the two operations are named `build_receipt` and `email_receipt`, or the combined one is named `build_and_email_receipt`, the caller can see the effect before calling.

### Basis

**Owner.** The position, including that the result, state changes and external I/O are the effects a name must communicate.

**Source.** [Google, What to look for in a code review, Naming](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md#L82-L86) balances a complete description of what an item does against the cost of reading its name.

**Editorial inference.** Reading the owner's position as the part of that trade-off that cannot be given up, and relating it to the balance that applies to other detail, is this repository's interpretation.

## code-06

### Position

Pass dependencies, configuration and state explicitly through typed arguments. Avoid global singletons, implicit context and dynamic mechanisms that make the flow difficult to trace statically.

### Reasoning

The owner wants dependencies to be visible at the place where a reader traces an operation. A typed argument shows what the operation needs and lets the caller supply it deliberately. Hidden state works the other way. To understand the operation, the reader has to find where the state is initialised and in what order things run, which may be in files far from the code they are reading. That is the cost [code-01](#code-01) describes, and it falls on agents and people alike.

Dynamic mechanisms make tracing harder in a similar way. If an operation is reached through a lookup that only resolves at run time, neither a person following the code nor a tool searching it statically can see where the flow goes.

### Scope and limits

No outside source supports this principle. It rests on the owner's position and the reasoning above, which is this repository's own.

The position covers an operation's dependencies, configuration and state. It names no framework or technique, and plain arguments satisfy it.

Where a case is unclear, ask the question behind the owner's aim: can a reader see, at the point where they trace the operation, what it depends on, without having to find initialisation elsewhere?

### Illustration

Editorial example. A function `calculate_total(order)` reads the tax rate from a module-level settings object that the application loads at start-up. A reader of the call sees no sign that tax rates matter, and has to find the loading code to learn what the result depends on. If the rates are passed in as a typed argument, the dependency appears in the signature and the caller chooses what to supply.

### Basis

**Owner.** The position, including the wording "typed arguments" and the three things to avoid.

**Source.** None. No outside passage supports this principle.

**Editorial inference.** The reasoning about visibility, hidden initialisation and static tracing, and the question for unclear cases, are this repository's interpretation.

## code-07

### Position

Set an exceptionally high bar for comments. First examine the architecture, file organisation, names and implementation. Retain a comment only when it communicates something essential to comprehension that those choices cannot adequately convey.

### Reasoning

A comment is more text that every reader has to take in. A comment that narrates what the code does spends the reader's context and tells them nothing new. A comment that explains difficult code also treats the symptom and leaves the cause. So the owner's order is to ask first whether a better structure, file organisation or name would remove the difficulty, and to keep a comment only for what is left.

Google's review guidance points the same way with a gentler test. It encourages simplifying code before commenting and reserves comments mainly for information the code can't express, while allowing explanations of difficult algorithms or regular expressions. It also separates documentation of an interface from commentary on the implementation. The owner applies a stricter test: difficulty is a reason to try a better name or structure first, and a comment stays only if it communicates something essential.

John Ousterhout is more favourable to comments on interfaces. He argues that a good interface comment can save a caller from reading a method's body, and that putting a whole contract into a name can make the code harder to read. The owner's policy is stricter than his.

The two fit together like this. Improve names, types and boundaries first. If a caller still has an essential obligation that nobody could infer from them, a precise comment at the boundary can cost less context than making every reader open the implementation. Such a comment meets the owner's test, because it conveys something essential that the other choices can't, and it keeps the comment policy consistent with [code-01](#code-01).

### Scope and limits

The owner's wording is a high bar and not a ban, so a comment can stay if it passes the test.

Commentary on the implementation that repeats what the code or its names already say fails the test. A comment about the contract at a boundary can pass it, but only after types and names have been tried and can't carry the obligation.

The policy is the owner's and is stricter than the general guidance in the sources. Don't cite Google's or Ousterhout's more permissive positions as if they were the owner's.

### Illustration

Editorial example. A name can show that a function reserves stock. If the caller must release the reservation after a failed checkout, and the interface can't express that obligation, write it once as a comment at the boundary. A comment that only repeats that the function reserves stock tells the reader nothing.

### Basis

**Owner.** The exceptionally high bar, the order of examination and the test for keeping a comment.

**Source.** [Google, What to look for in a code review, Comments](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md#L88-L105) encourages simplification, reserves comments mainly for information code can't express, allows explanations of difficult algorithms or regular expressions, and separates interface documentation from implementation commentary. [Ousterhout, 2nd ed., §12.6, p. 100](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=16) argues that a good interface comment can save a caller from reading a method's body, and that putting a whole contract into a name can make code harder to read.

**Editorial inference.** The point that a precise boundary comment can cost less context than reading the implementation, and so passes the owner's test, is this repository's interpretation. It follows from the owner's test and from code-01, and neither source states it.
