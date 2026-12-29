# Testing

This covers how to choose which tests to write, so that the tests you keep show that a feature works for the people who use it.

## testing-01

Write tests that show the feature meets its objectives and that users can complete the intended flow without friction or errors. Judge each test by the confidence it adds, and avoid piling up tests for every minor edge case.

**Example:** For a checkout, test the path from basket to confirmation. Skip most odd postcode formats, but test the rare failure that could charge a customer twice.

[Sources](references/sources.md#testing-01)
