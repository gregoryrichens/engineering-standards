# Product development

This covers how to tell a first integration, an experiment and an agreed release apart, how early to put working software in front of users, and how to plan what comes after the first release.

## product-01

### Position

The owner and team agree the first feature, or set of features, and then deliver a walking skeleton in which those agreed features really work together. Product priorities decide which features are included. Simplifying how the first version is built gives nobody the authority to reduce the agreed features.

### Reasoning

A walking skeleton is a first version of the system that is small but real. Its components are the real ones and they are connected, so that at least one thin path of behaviour runs through all of them. Alistair Cockburn's *Walking Skeleton* describes a message that travels around a ring of connected components. At first that single journey is all that works, but the team learns early whether the real parts fit together, and later work extends a system that already runs instead of joining separate pieces at the end.

The owner separates choosing the features from deciding how to build them. The first implementation can be cruder than the final one, as long as the agreed features still work with each other. If an outcome that the product promised is removed to make the first version easier to build, the product itself has changed. That is a product decision, so it belongs to the owner and is not an engineering shortcut.

A milestone can serve three different purposes, and it helps to know which one is meant:

- **Integration.** The real components are connected and a path through them works. Cockburn's skeleton is this.
- **Experiment.** Someone outside the team uses it so that the team can learn something. Henrik Kniberg's *Making sense of MVP* illustrates this with a customer who wants a car and is first given a skateboard. The skateboard isn't what they asked for, but trying it tells the team what the customer needs. He distinguishes that kind of release from one that early adopters would willingly use.
- **Agreed release.** The first version that delivers what the owner promised.

An experiment can test an assumption early, but it cannot meet a release commitment when that commitment needs more outcomes working together than the experiment has. One increment can serve all three purposes at once. Even so, a system whose parts are connected can still fail to deliver what users were promised, so check those outcomes separately.

### Scope and limits

The skeleton is the maintained first integration, so build it with the habits you would use for production code, and add regression tests so that earlier behaviour keeps working as the system grows. A throwaway spike does not count. A spike answers a feasibility question and is then discarded, which makes it useful before or beside the skeleton but not a replacement for it.

The skeleton's architecture is allowed to change as the team learns. What must be kept is that the real components stay connected and that behaviour which worked keeps working.

### Illustration

Editorial example. The owner and team agree that the first release of a booking service lets a customer search for a venue, pay a deposit and receive a confirmation email. To get something running, the team builds the first version with one venue, one payment method and a plain-text email, but the search, the payment and the email are the real ones and they work together. They add a regression test that follows a booking from search to email. Someone then suggests leaving out the confirmation email to ship sooner. The team doesn't make that call itself, because a customer who pays and hears nothing no longer gets the promised outcome, so it goes to the owner. In the same project, a script that checks whether the payment provider accepts a currency is a spike. It is useful, and the team throws it away once it has the answer. A page that shows a handful of customers real search results, to see whether they understand them, is an experiment. Neither of them is the skeleton or the release.

### Basis

**Owner.** The position: agree the first features according to product priorities, deliver a walking skeleton in which they really work together, and treat simplifying the implementation as no authority to reduce the agreed scope. The owner also supplies the qualification that an experiment cannot satisfy a release commitment that needs more connected outcomes, and uses "walking skeleton" in this sense.

**Source.** Cockburn, *Walking Skeleton*, the opening definition, the message-ring account and the closing comparison with a spike, supports a first integration that can be very narrow, real components that stay connected, earlier behaviour that keeps working as the system evolves, and a spike that is discarded once it has answered a feasibility question. Kniberg, [Making sense of MVP](https://blog.crisp.se/2016/01/25/henrikkniberg/making-sense-of-mvp), 25 January 2016, "Second example" and "Improving on MVP", supports separating a release the team can learn from and a release that early adopters will willingly use, and considers experiments smaller than the skateboard.

**Editorial inference.** Sorting a milestone into integration, experiment and agreed release is this repository's interpretation, as is the point that one increment can serve several purposes while connection alone does not show that the promised outcomes work. So is the advice to build the skeleton with production habits and regression tests.

## product-02

### Position

Bias product development towards action. The team first establishes the objectives and standards it needs in order to begin responsibly, then puts working software into use early. As real limitations appear in use, it extends the standards and improves the system.

### Reasoning

A wrong assumption about what users need often stays hidden until someone tries to use the software. If the team spends months preparing before anyone uses it, those months pass without the team learning whether the product works.

The US Digital Services Playbook, play 4, ties early delivery to feedback gathered while there is still time to change the service. The owner wants the same loop: release something real, watch what happens, and change course while changing is still cheap.

The team still agrees what the product is for and what quality the work must meet before it starts, because without that it can't tell whether an early version is good enough to put in front of people. It only needs enough of this to begin. Use then shows what was missing, and the team adds to the standards as it finds real limitations.

### Scope and limits

How much you need to settle before starting depends on what could go wrong. A product that handles people's money needs more in place before its first users than a prototype of an internal report does.

There is no fixed deadline for the first release. Put the software into use as soon as the objectives and standards allow.

To check whether software is really in use, ask whether a user can complete the intended task with it, and whether watching them could show the team that an assumption was wrong.

### Illustration

Editorial example. A team is building an expenses tool for one finance department. Before writing code, it agrees what the tool is for, which is letting staff claim and managers approve, and the standards it must meet, such as keeping receipts inside the company's own storage and being usable with a screen reader. It does not write a specification for every report the department might want. It gives the first working version to a small group, and within a few weeks learns that people claim in batches at the end of the month, not one at a time, and that approvals queue up as a result. The team adds a standard for how long an approval may wait, and reshapes the claim form. If it had waited until the whole design was complete, it would have built the one-at-a-time flow in full before finding this out.

### Basis

**Owner.** The position: bias towards action, establish the objectives and standards needed to begin responsibly, put working software into use early, extend the standards and improve the system as actual limitations emerge, and recognise that exhaustive preparation can consume the time needed to learn whether the product works.

**Source.** The [US Digital Services Playbook, play 4, opening and checklist items 1–2](https://github.com/usds/playbook/blob/f5d71f1939efe87db9f0be414bcfa7c489e01c19/_plays/04.md#L6-L10), ties early delivery to feedback while there is still time to adjust the service. The playbook also sets a three-month target. That target is the playbook's and is not part of the owner's decision.

**Editorial inference.** The test that a user can complete the intended task and reveal a mistaken assumption is this repository's way of saying what "in use" means. The explanation of why wrong assumptions stay hidden, and the advice on how much to settle before starting, are also this repository's interpretation.

## product-03

### Position

Plan beyond the walking skeleton from the start of the product. The roadmap should set out how the initial features will develop and when additional features enter the product, and it should be revised in light of experience.

### Reasoning

If the roadmap stops at the first release, the team has no plan for what to do next at the moment it has learned the most from users. So plan the later work from the beginning, and adjust it as you learn.

The owner asks the roadmap to separate two kinds of work: improving features the product already has, and introducing new ones. They are different commitments. An improvement changes something that users already rely on, while a new feature adds something they have not had before. For each later milestone, the roadmap says how existing features improve, which new capabilities arrive and which journeys that already worked must still work. A journey here means a task a user carries out from start to finish, such as finding an item and paying for it. Naming the journeys to protect means the team knows what a regression test must keep checking when the system changes.

Cockburn's account of a client-server system shows extending and strengthening going on together. The team added functionality while strengthening the connected system underneath it, and it reworked the architecture in steps as it learned. The US Digital Services Playbook, play 4, supports the same habit by calling for frequent improvements and a prioritised backlog of work.

### Scope and limits

This applies once the first features have been agreed under [product-01](#product-01), and it covers the work that follows.

A single milestone can contain both improvements and new features. What matters is that the roadmap says which is which.

### Illustration

Editorial example. The first release of an online grocery service lets people browse, fill a basket, pay and choose a delivery slot. Its roadmap already lists the next two milestones. The first improves a feature that exists, by showing only the delivery slots that are free for the customer's postcode, and adds one new capability, suggesting substitutes for items that are out of stock. It also names a journey that must keep working: browsing, filling a basket and paying with a saved card. The second milestone adds recurring orders. Once the service is live, the team sees that customers abandon their orders at the slot choice, so it brings a further slot improvement forward and moves recurring orders later. Revising the order is what the roadmap is for, and the saved-card journey is still checked at each milestone.

### Basis

**Owner.** The position: plan beyond the walking skeleton from the beginning, lay out how the initial features will develop and when additional features enter, and revise the intended sequence in light of experience. The owner also requires the roadmap to distinguish improvements to existing capabilities from newly introduced features.

**Source.** The [US Digital Services Playbook, play 4, checklist items 4–6](https://github.com/usds/playbook/blob/f5d71f1939efe87db9f0be414bcfa7c489e01c19/_plays/04.md#L12-L14), calls for frequent improvements and a prioritised backlog. Cockburn, *Walking Skeleton*, the client-server account and the discussion of incremental rearchitecture, shows a team extending functionality while strengthening the connected system and reworking its architecture in steps.

**Editorial inference.** Describing, for each later milestone, how existing features improve, which capabilities arrive and which working journeys must stay intact is this repository's reading of the owner's planning obligation. So is the advice to keep the architecture open to revision as the team learns.
