# Testing

This covers how to choose which tests to write, so that the tests you keep show that a feature works for the people who use it.

## testing-01

### Position

Choose tests that give confidence that the feature meets its objectives and that users can finish the intended flow without friction or errors. Don't accumulate tests for every minor edge case. Judge a test by the confidence it adds.

### Reasoning

A test is worth having when its result changes what you believe about the feature. If a test passes, you should be more sure that a user can do what the feature is for. If it fails, it should be because something a user would notice has gone wrong. Tests that do neither still cost time to write, run and update, and they make it harder to see which failures matter.

Test the feature from the side the user sees. The Testing Library guidance recommends exercising the parts of the interface that users interact with, because a test that works through the same surface a user does fails when the user's experience breaks. That guidance also accepts that a simulated environment is never the real one, so a passing test is evidence about the real feature and not proof of it. This is another reason to spend effort on the flows that matter most and not on covering every detail.

Google's code review guidance gives two questions to put to any test. First, would the test fail if the code under test had a real defect? A test that passes whatever the code does gives you nothing. Second, would the test fail if someone made a harmless internal change, such as renaming a private helper or reordering steps that give the same result? A test that does is a false alarm, and each one makes the team spend time on a failure that was not a bug, or learn to ignore failures.

A test that fails for a real defect and stays quiet through harmless changes adds confidence. A test that fails to catch defects, or breaks on harmless changes, adds only maintenance.

### Scope and limits

Rare failures with serious consequences can still deserve their own test. If an unusual case would lose a user's money or data, the confidence that a test for it adds is worth its cost even though few users will ever reach it. The decision is about how much confidence a test adds, not about how common the case is.

There is no coverage target. A percentage of lines or branches executed says what the tests ran, and not whether they would catch a defect, so don't set one as a goal or use it to decide whether to add a test.

The position is about which tests to write for a feature. It doesn't say how to structure test code or which tools to use.

### Illustration

Editorial example. A team is building a checkout. They write tests that go through the flow a customer follows: add an item, enter an address, pay and see the confirmation. These tests fail when any step stops working for the customer, and they still pass when the team renames internal functions or changes how the total is calculated, provided the customer sees the same result. The team does not add a test for each unusual way a postcode might be typed, because none of them tells them more about whether customers can check out. They do add one test that a payment which fails part-way never charges the customer twice, because that failure is rare and costly for the customer.

### Basis

**Owner.** The position: choose tests that give confidence in the feature's objectives and in the user's ability to complete the intended flow, avoid tests for every minor edge case, and judge a test by the confidence it adds. The owner sets no coverage target.

**Source.** [Testing Library, Guiding Principles](https://github.com/testing-library/testing-library-docs/blob/db5ce1e4dabd4c5bd65d51b7fa7e87e5dd05c52c/docs/guiding-principles.mdx#L7-L24) favours exercising the surfaces users interact with and recognises the limits of simulated environments. [Google, What to look for in a code review, Tests](https://github.com/google/eng-practices/blob/3bb3ec25b3b0199f4940b1aa75f0ac5c5753301c/review/reviewer/looking-for.md#L63-L80) asks whether a defect would make the test fail and whether an internal change would cause false alarms.

**Editorial inference.** Reading the two sources together as support for spending test effort on confidence in observable outcomes is this repository's interpretation. So is the advice that a rare failure with serious consequences may still deserve a targeted test.
