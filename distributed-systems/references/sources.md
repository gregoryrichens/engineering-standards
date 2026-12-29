# Distributed systems sources

## distribution-01

The owner made this decision for payments.

- [PostgreSQL, Serialization Failure Handling](https://github.com/postgres/postgres/blob/dee477fc3c25975d5d72206abcfbf2152ff8dc29/doc/src/sgml/mvcc.sgml#L1869-L1882): a transaction that the database cancels because of a conflict has been rolled back, and the application can run it again. The retry has to repeat the whole transaction, including the decisions that chose its statements and values. This covers only what the database itself stored, so it doesn't apply to a charge sent to a payment provider.
- [gRPC A6, Retryable Status Codes](https://github.com/grpc/proposal/blob/c4878b17998926131ab7693007e6739708f99575/A6-client-retries.md#L115-L119): an error can reach the caller after the server has already carried out the request, so a timeout doesn't show that a charge failed. Whether it is safe to send the request again depends on what the operation does.
- [Stripe Node SDK, Network retries](https://github.com/stripe/stripe-node/blob/82fcffbb9d570af555a919c449a485c17cbbf265/README.md#L316-L318): from version 13 the SDK retries eligible requests by default and adds idempotency keys where appropriate. A retry setting like this doesn't on its own show that a further charge is safe after a timeout.
- [Kleppmann, Beresford and Svingen, Online Event Processing](https://martin.kleppmann.com/papers/olep-cacm.pdf#page=5), *Communications of the ACM*, May 2019, pp. 46–47, payment steps 4–6 and crash recovery: after a crash a request can be recorded twice, and the components that apply the payment use the original event's identifier to skip the duplicate. The caller reads the result from the outcome recorded for the original event. This supports looking up the outcome of the first attempt, although the paper does it with an event log, which the principle doesn't require.
