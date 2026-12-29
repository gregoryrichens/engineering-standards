# Architecture

This covers where to draw module boundaries: which to set at the start and which to leave until the code shows a need.

## architecture-01

Set the obvious boundaries between domains at the start, and let smaller module boundaries emerge as patterns appear in the code. This doesn't decide whether the domains are deployed together or separately.

**Example:** Bookings and payments can be separate from the first day. Keep the steps inside bookings as functions until the code shows that one of them needs its own module.

[Sources](references/sources.md#architecture-01)
