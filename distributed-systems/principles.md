# Distributed systems

This covers what to do when a payment request fails without telling you whether the customer was charged.

## distribution-01

When a payment's outcome is uncertain, check it automatically and show the customer "Checking payment". Allow a new charge only once you know the first attempt cannot go through.

**Example:** After a timeout, use the original payment ID to query the provider. If the payment is still pending, keep the retry button disabled.

[Sources](references/sources.md#distribution-01)
