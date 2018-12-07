Command Query Response Segregation (CQRS) and Event Sourcing:

a log of every state change the system makes, held immutably, which in turn leads to two related patterns, Command Query Response Segregation (CQRS) and Event Sourcing, designed to help systems scale and be less prone to corruption.

1. In contrast to an update-in-place persistence model like CRUD (create, read, update, delete), the validated order is represented as an entirely new event, being appended to the log rather than overwriting the existing order


*******
Use case: OrderRequest
Actor:Receiver write OrderRequestEvent to messaging/datastore
Actor:Validator read OrderRequestEvent from messaging/datastore
Actor:Validator validate OrderRequestEvent and write OrderValidatedEvent to messaging/datastore
----
Use case: Query
OrderView read OrderValidatedEvent from messaging/datastore
