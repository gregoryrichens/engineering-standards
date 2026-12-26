# Distributed systems

This covers operations that cross a network to another system, where a failure can leave you unsure whether the operation took effect.

## distribution-01

### Position

When a payment outcome is uncertain, show the user that verification is in progress and check automatically. Never risk a second charge by assuming the first attempt failed. The owner made this decision for payments.

### Reasoning

A payment outcome is uncertain when the application has sent a charge to the payment provider and then lost track of it. The request may have timed out, the connection may have dropped, or the application may have crashed before the reply arrived. The provider may have charged the card, may have rejected the charge or may still be processing it, and the application can't tell which. If the application treats the silence as a failure and sends the charge again, a user whose first payment went through is charged twice. If it tells the user that the payment failed, the user may pay again themselves, with the same result. So the application tells the user it is confirming the payment, and finds out what happened to the first attempt before anything else is charged.

A failed transaction in your own database is different, because the database can tell you that the transaction had no effect. The PostgreSQL documentation describes the case where the database cancels a transaction because it conflicted with another one that ran at the same time. The database rolls the cancelled transaction back, so none of its changes are kept, and the application can run it again, as long as the transaction did nothing outside the database. The documentation adds that the retry must repeat the whole transaction, including the logic that decided which statements to run and which values to use, because the data those decisions were based on may have changed. That guarantee covers only what the database itself stored.

A timeout from a remote provider gives you no such guarantee. The gRPC proposal for client retries points out that an error can reach the client after the server has already carried out the request. An error therefore tells you that something went wrong, but not that nothing happened. Whether it is safe to send the request again depends on what the operation does: reading a balance twice is harmless, while charging a card twice is not.

An idempotency key is meant to make a repeat safe. It is an identifier sent with the request so that the provider can recognise a second copy and return the result of the first instead of charging again. The Stripe Node SDK's documentation says that, from version 13, the SDK retries eligible requests by default and adds idempotency keys where appropriate. A setting like that is not enough on its own to show that another charge is safe. It helps only if the same identity is sent with every attempt, and only if the component that applies the charge recognises it. If the application later builds a fresh request, for example after a restart or because the user pressed the button again, the new request carries a new key, and the provider treats it as a new payment.

Martin Kleppmann, Alastair Beresford and Boerge Svingen show how this works in a payment system built on an event log, where each request is recorded as an event and later components read the events and carry them out. After a crash, the system may process a request again and record it a second time. The components that carry out the payment recognise that the duplicate carries the identifier of the original event, and they skip it, so the payment is applied once. The caller learns the result by reading the outcome recorded for the original event. The identifier works because it travels with every attempt to the component that makes the change. An ID that exists only in your own database, such as an order number the provider never receives, tells you nothing about what the provider did, because the provider has no way to match a repeat against it.

The check therefore asks the provider about the original payment, using an identity the provider knows, before the application submits a new payment. It needs no event log.

### Scope and limits

The owner's decision is about payments. Using the same approach for other operations whose outcome is unknown and whose repetition would cause harm, such as booking a seat or sending an order to a supplier, is this repository's interpretation.

The decision does not stop you retrying a transaction that your own database has rolled back. The rollback covers only the database's own changes, so anything the transaction did outside the database, such as calling a payment provider, still has to be checked before it is repeated.

### Illustration

Editorial example. A checkout service asks its payment provider to charge £40 for an order, and the connection times out. The payment library retries automatically with the same idempotency key, which the provider recognises as the same payment, but the retry times out as well. The service does not mark the order as failed or show "Payment failed, please try again". It records the payment as pending, shows the user "We're confirming your payment", and starts a background job that asks the provider for the status of the original payment, using the identifier the provider received with the first request. When the provider reports that the payment succeeded, the service confirms the order. Only if the provider reports that the original payment failed does the service offer the user another attempt. In the same service, an update to stock levels that the database cancels because of a conflict can simply be run again as a whole transaction, because the database rolled the cancelled attempt back.

### Basis

**Owner.** The position: when a payment outcome is uncertain, show the user that verification is in progress, check automatically and never risk a second charge by assuming the first attempt failed. The owner made the decision for a payment scenario.

**Source.** [PostgreSQL, Serialization Failure Handling](https://github.com/postgres/postgres/blob/dee477fc3c25975d5d72206abcfbf2152ff8dc29/doc/src/sgml/mvcc.sgml#L1869-L1882) explains that retrying a failed transaction must repeat the decisions that selected its statements and values. [gRPC A6, Retryable Status Codes](https://github.com/grpc/proposal/blob/c4878b17998926131ab7693007e6739708f99575/A6-client-retries.md#L115-L119) explains that an error can follow successful execution and that whether a repeat is safe depends on what the operation does. [Stripe Node SDK, Network retries](https://github.com/stripe/stripe-node/blob/82fcffbb9d570af555a919c449a485c17cbbf265/README.md#L316-L318) documents a default retry for eligible requests from version 13, with idempotency keys added where appropriate. Kleppmann, Beresford and Svingen, [Online Event Processing](https://martin.kleppmann.com/papers/olep-cacm.pdf#page=5), *Communications of the ACM*, May 2019, pp. 46–47, payment steps 4–6 and crash recovery, show that reprocessing after a crash can record duplicate events, that the components which apply the payment use the original event identifier to suppress the duplicates, and that the caller reads the result from the recorded outcome.

**Editorial inference.** Applying the decision to operations other than payments is this repository's interpretation. So are the points that a database rollback says nothing about a remote side effect, that a client library's retry setting cannot on its own show that another charge is safe, and that an identity protects against a repeat only if it survives retries and reaches the component that applies the charge. Checking the original payment before considering another submission is this repository's application of the owner's rule, and it does not require an event log.
