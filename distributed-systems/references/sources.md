# Distributed systems sources

## distribution-01

- [PostgreSQL, Serialization Failure Handling](https://github.com/postgres/postgres/blob/dee477fc3c25975d5d72206abcfbf2152ff8dc29/doc/src/sgml/mvcc.sgml#L1869-L1882). It says that when the database cancels a transaction because of a conflict, the application has to retry the whole transaction, including the logic that decides what to do.
- [gRPC A6, Retryable Status Codes](https://github.com/grpc/proposal/blob/c4878b17998926131ab7693007e6739708f99575/A6-client-retries.md#L115-L119). It explains how a server can finish a request even though the caller receives an error.
- [Stripe Node SDK, Network retries](https://github.com/stripe/stripe-node/blob/82fcffbb9d570af555a919c449a485c17cbbf265/README.md#L316-L318). It describes how Stripe's library retries failed requests that are safe to retry, and adds idempotency keys where appropriate to prevent duplicates.
- [Kleppmann, Beresford and Svingen, Online Event Processing](https://martin.kleppmann.com/papers/olep-cacm.pdf#page=5), *Communications of the ACM*, May 2019, pp. 46–47, payment steps 4–6 and crash recovery. It describes a payment system that uses the original request's ID to avoid processing the same payment twice after a crash.
