# Code design

This covers how to shape code so that the people and agents who read it can understand and change it.

## code-01

### Position

Optimise for the context a reader needs to understand a change. People remain involved even when agents write most of the code, so the reader may be a person or an agent. Bloated or scattered implementations cost people attention and make agents repeat computation. Judge a convention by whether it improves comprehension for both.

### Reasoning

Someone changing code can only judge whether the change is safe if they understand what it touches. If the implementation is padded, or its parts are spread across many places, they have to piece the picture together before they can start. A person pays for that in attention and is more likely to make a mistake. An agent pays by locating and loading the same related context again each time it needs it.

So when you are choosing between two conventions, pick the one that makes a change easier to understand for both kinds of reader, even if the other is more familiar or looks tidier.

John Ousterhout, in *A Philosophy of Software Design*, suggests asking who needs to know each detail. In his text editor example, a text class decides what a key press does, so whoever writes the user interface has to read that class to predict the result. When the interface author chooses which text is affected, they no longer need to read it. You can test your own abstractions the same way, by asking whether a caller can use them safely without opening another file.

### Scope and limits

Having fewer lines or fewer files doesn't always help. A short file that sends the reader to five others can be harder to follow than a longer one that holds everything.

The cost to agents is the owner's judgement and hasn't been measured, so don't use this principle to claim a saving in tokens, time or money.

When a later principle covers a specific choice, such as entry points, file layout, naming or comments, follow that one. Use this principle for the cases the others don't reach.

### Illustration

Editorial example. A feature's retry behaviour is set in four places: a constant in one file, an override in another, a decorator on the call and an environment variable. To change it, a person has to find all four, and an agent has to locate and load each of them every time it touches the feature. Gathering the decision into one place reduces both costs.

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

The steps an entry point lists don't each need their own module. D. L. Parnas points out that a flowchart shows the order in which steps run, while a module takes responsibility for a decision that may change. Create a module when there is such a decision to contain, for example how sign-up data is validated, so that changing it affects only that module.

### Scope and limits

This applies to code that coordinates other operations, so an ordinary function doesn't have to read as a list of steps.

Moving code down adds a hop between the entry point and the code that does the work, so keep the whole path within the limit in [code-04](#code-04). Give each function a name that shows its effects, as [code-05](#code-05) asks, because the reader is relying on those names instead of reading the code.

### Illustration

Editorial example. A sign-up handler parses the request body with a regular expression and nested conditionals, loops over the fields, builds a record and sends a welcome message. Rewritten, it reads: read the sign-up request, create the account, send the welcome message. The parsing sits inside the function that reads the request, in the same file if it is short. If `create_account` did nothing except call `account_service.create_account`, it would add a name and hide nothing, so it should be removed or given real work.

### Basis

**Owner.** The position: entry points read as domain steps, and mechanics move down behind well-named functions or submodules.

**Source.** [Fowler, Extract Function](https://refactoring.com/catalog/extractFunction.html) moves the details of printing an invoice into a named operation, and [Fowler, Inline Function](https://refactoring.com/catalog/inlineFunction.html) removes a predicate that merely restates a comparison, so the catalogue treats the two as inverses. [Parnas, On the Criteria To Be Used in Decomposing Systems into Modules](https://doi.org/10.1145/361598.361623), pp. 1056 and 1058, "The Criteria" and "Conclusion", separates the order in which steps execute from the assignment of responsibility for a decision.

**Editorial inference.** This repository chose the rule for deciding between extracting and inlining, and the view that a forwarding wrapper adds a lookup without hiding anything. Applying Parnas's distinction to orchestrators is also its interpretation.

## code-03

### Position

Organise by feature or domain. Keep related helpers together and avoid one function per file. Consider extracting a file when a sub-responsibility grows beyond roughly 150–200 lines, or when it is shared across domains. The range refers to the responsibility and is approximate. Crossing it does not force a split.

### Reasoning

Every extra file that a reader has to find and open costs attention, and an agent also spends context and compute working out how the pieces relate. Keeping the pieces of a feature together makes it easier to see how far a change is likely to reach.

Splitting a file only because it is long can make the code harder to understand. John Ousterhout points out that when several functions depend closely on each other, a reader has to learn all of them anyway, so one cohesive implementation can be easier to follow than several separate pieces.

Keeping files in the same folder isn't enough if each one has the same decision written into it. D. L. Parnas shows this with a program that builds a keyword index. In his first design, several stages depend on how a line of text is stored, so changing the storage means changing all of them. When one module handles the storage and the others ask it for the lines they need, the others keep working. When you decide where code belongs, ask what else would have to change if a decision changed, and keep that decision in one place.

This is also why code that several domains depend on should be extracted. If each domain has its own copy of a decision, they all have to change together.

The owner applies the same idea to this repository's documentation. The explanation of a source sits next to the decision it informs. A longer discussion goes into that domain's `references` folder only when the extra detail would bury the rule, and the conclusion stays with the principle.

### Scope and limits

Treat 150–200 lines as a prompt to check whether a responsibility should be split, because the number is approximate. If 170 lines do one job that makes sense as a whole, leave them together. The range applies to code and sets no length for documents.

Extract sooner when several domains depend on the same behaviour and a change to it has to reach all of them. Code that only looks similar can stay where it is.

Each extracted file is another place the reader has to open, so check that the path still fits the limit in [code-04](#code-04).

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

A reader tracing an operation has to open each layer and remember it before they reach the code that does the work. If a layer only passes the call along, they have spent that effort and learned nothing. A layer is worth adding when it takes care of something complicated that the caller no longer has to think about.

Limiting hops doesn't mean keeping each module small. John Ousterhout warns against splitting code into pieces that can't be understood separately, even if the pieces are shorter. A module can do a great deal of work and still be one hop from its caller, so put the complexity inside it instead of adding layers in front of it.

### Scope and limits

The limit of three is the owner's own and doesn't come from published research.

It is undecided whether the entry point counts as the first hop, or how to count several wrappers in one file. If a path is close to the limit, remove a layer instead of arguing about the count.

A short path can still cause problems if callers depend on how a module stores its data, so check for that separately when you review a module.

### Illustration

Editorial example. A request handler calls `OrderController.create`, which calls `OrderService.create`, which calls `OrderManager.create`, which calls `OrderRepository.create`, where the row is finally written. Three of the four layers pass the call along unchanged. Removing two of them leaves a trace of two files, and the reader loses nothing they needed. A payments module that handles request signing, retries and provider errors is worth its hop, because the handler can call it directly and never needs to know how any of that works.

### Basis

**Owner.** The position and the ceiling of three hops. The owner requires that an abstraction hide complexity without making the path harder to trace.

**Source.** [Ousterhout, 2nd ed., §9.8, p. 76](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=14) prefers depth to brevity when a split would leave pieces that can't be understood separately.

**Editorial inference.** Ousterhout's idea of depth is about how much work a module hides, and the owner's limit is about how far a reader has to travel. Treating the two as compatible is this repository's interpretation, and so is the advice about paths near the limit and about callers that depend on stored data.

## code-05

### Position

Choose names that communicate the result and any state change or external I/O. A caller should be able to anticipate the effects of an operation without opening its implementation.

### Reasoning

A caller decides whether to invoke an operation by reading its name. If the name doesn't show that the operation changes state or reaches outside the program, the caller has to open the implementation to find out what calling it does. That is the extra lookup [code-01](#code-01) aims to remove.

Longer names take longer to read, so Google's review guidance balances describing an item fully against keeping its name readable. The owner decides one part of that balance. Always show state changes and external access, even when the name gets longer, because they affect whether the caller should use the operation at all.

### Scope and limits

Leave other details out of the name unless the caller needs them to decide whether to call the operation.

Sometimes the caller has to do something after the call, such as release a resource. If the name can't show that, try to express it through types or structure first. [code-07](#code-07) explains when a comment is justified.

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

When an operation takes what it needs as typed arguments, a reader can see what it depends on, and the caller chooses what to supply. When it reads hidden state instead, the reader has to find where that state is set up and in what order things run, often in files far from the code they are reading. That costs people and agents the extra searching that [code-01](#code-01) describes.

Dynamic mechanisms make tracing harder in a similar way. If an operation is reached through a lookup that only resolves at run time, neither a person following the code nor a tool searching it statically can see where the flow goes.

### Scope and limits

Plain function arguments are enough, so you don't need a special framework to follow this.

When a case is unclear, ask whether someone reading the operation can see what it depends on without searching for where it is set up.

### Illustration

Editorial example. A function `calculate_total(order)` reads the tax rate from a module-level settings object that the application loads at start-up. A reader of the call sees no sign that tax rates matter, and has to find the loading code to learn what the result depends on. If the rates are passed in as a typed argument, the dependency appears in the signature and the caller chooses what to supply.

### Basis

**Owner.** The position, including the wording "typed arguments" and the three things to avoid.

**Source.** None.

**Editorial inference.** The reasoning about visibility, hidden initialisation and static tracing, and the question for unclear cases, are this repository's interpretation.

## code-07

### Position

Set an exceptionally high bar for comments. First examine the architecture, file organisation, names and implementation. Retain a comment only when it communicates something essential to comprehension that those choices cannot adequately convey.

### Reasoning

Everyone who opens the code has to read its comments. A comment that repeats what the code does takes their attention without telling them anything. A comment that explains confusing code leaves the code confusing, so first try to remove the difficulty with a better structure, file layout or name, and write a comment only for what is left.

Google's review guidance also encourages simplifying code before commenting on it, but it accepts comments that explain difficult algorithms or regular expressions. The owner is stricter, so difficulty alone isn't enough to justify a comment.

John Ousterhout is more favourable to comments on interfaces. He argues that a good one can save the caller from reading a method's body, and that putting everything into the name can make code harder to read. The owner's test leaves room for this when a caller must do something that names and types can't show. A precise comment on the function then costs less than making every caller read the implementation.

### Scope and limits

This is a high bar and not a ban. Once you have tried names and types, keep a comment that tells callers about an obligation they couldn't otherwise discover. Remove one that repeats what the code or its names already say.

Don't cite Google or Ousterhout as the source of this rule, because both allow more comments than the owner does.

### Illustration

Editorial example. A name can show that a function reserves stock. If the caller must release the reservation after a failed checkout, and the interface can't express that obligation, write it once as a comment at the boundary. A comment that only repeats that the function reserves stock tells the reader nothing.

### Basis

**Owner.** The exceptionally high bar, the order of examination and the test for keeping a comment.

**Source.** [Google, What to look for in a code review, Comments](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md#L88-L105) encourages simplification, reserves comments mainly for information code can't express, allows explanations of difficult algorithms or regular expressions, and separates interface documentation from implementation commentary. [Ousterhout, 2nd ed., §12.6, p. 100](https://web.stanford.edu/~ouster/cgi-bin/aposd2ndEdExtract.pdf#page=16) argues that a good interface comment can save a caller from reading a method's body, and that putting a whole contract into a name can make code harder to read.

**Editorial inference.** The point that a precise boundary comment can cost less context than reading the implementation, and so passes the owner's test, is this repository's interpretation. It follows from the owner's test and from code-01, and neither source states it.
