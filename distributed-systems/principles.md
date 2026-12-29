# Distributed systems

This covers operations that cross a network to another system, where a failure can leave you unsure whether the operation took effect.

## distribution-01

When a payment's outcome is uncertain, check it automatically and show the customer "Checking payment". Allow a new charge only once you know the first attempt cannot go through.

**Example:** After a timeout, use the original payment ID to query the provider. If the payment is still pending, keep the retry button disabled.

[Sources](references/sources.md#distribution-01)
