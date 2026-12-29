# Code design

This covers how to shape code so that the people and agents who read it can understand and change it.

## code-01

Write and organise code so that a person or an agent needs to read as little as possible to understand a change. When choosing between conventions, pick the one that makes the code easier for both to follow.

[Sources](references/sources.md#code-01)

## code-02

Main files, route handlers and other code that coordinates work should read as a list of the steps being carried out. Put loops, complicated conditions, regular expressions and data transformations one level down, in well-named functions or modules.

**Example:** A sign-up handler reads the request, creates the account and sends a welcome email. The parsing goes in its own function, which can stay in the same file.

[Sources](references/sources.md#code-02)

## code-03

Organise code by feature or domain, keep related helpers together and avoid giving each function its own file. Consider a separate file when one responsibility grows beyond roughly 150–200 lines or several domains share it, but don't split code just because it reaches that length.

[Sources](references/sources.md#code-03)

## code-04

A reader should never have to go through more than three files or wrapper layers to get from an entry point to the code that does the work. Add a layer only when it hides complexity and the path stays easy to follow.

[Sources](references/sources.md#code-04)

## code-05

Name a function so that callers can tell what it produces, what state it changes and whether it reads or writes anything outside the program, without opening its code.

**Example:** `generate_receipt` is the wrong name for a function that also emails the receipt. `build_and_email_receipt` tells the caller that an email will be sent.

[Sources](references/sources.md#code-05)

## code-06

Pass a function's dependencies, configuration and state to it as typed arguments. Avoid global singletons, implicit context and dynamic mechanisms that make it hard to follow the program by reading the code.

[Sources](references/sources.md#code-06)

## code-07

Before writing a comment, try to make the code clear through its architecture, file organisation, names and implementation. Keep a comment only when it tells the reader something essential that the code can't express well enough.

**Example:** If a caller must release reserved stock after a failed checkout and the interface can't show that, say so in a comment. Don't write one to say that `reserve_stock` reserves stock.

[Sources](references/sources.md#code-07)
