E lara/chronicle/Agorna Direct buffer, https://github.com/tools4j/e lara

+:

1. very loosely coupled parallel style which provides excellent horizontal scalability and resilience to systems failure.

2. easy to serialize the events to make an Audit Log. Events are replay-able

3. two focused models, one for updates and another for queries

-:

1. The reader systems are liable to be out of sync with the master (and each other) due to differences in timing with event propagation.

2. Packaging up every change to an application as an event is an interface style that not everyone is comfortable with

***


Design principle/rules:

1. Command Query Response Segregation (CQRS) and Event Sourcing:
a log of every state change the system makes, held immutably, which in turn leads to two related patterns, Command Query Response Segregation (CQRS) and Event Sourcing, designed to help systems scale and be less prone to corruption.

2. journal the whole fact as it arrived.
3. Do not break events up into subevents
4. the rule of thumb is record exactly what you receive, immutably.
5. Writing Through a Database into a Kafka Topic with Kafka Connect. CDC support in Kafka Connect
6. Query a Read-Optimized View/MemoryImage/Precomputed Cache
7. event-sourced view (which applied your query criteria) === projection, data is sourced directly from the log and can be regenerated at any time.
***
8. Event Sourcing is the foundation for Parallel Models or Retroactive Events.

9. An aggregate consists of one or more entities along with their associated value objects. 
* processCommand: Command -> Seq<Events>
* applyEvent: Event -> Aggregate<?>


Terminology:
**CQRS (Command Query Responsibility Segregation) separates the write path from the read path and links them with an asynchronous channel**

1. In contrast to an update-in-place persistence model like CRUD (create, read, update, delete), the validated order is represented as an entirely new event, being appended to the log rather than overwriting the existing order
 
2. Command Sourcing === replay from original commands
3. Event Sourcing === rederives the service’s current state from just the post-processed events in the log
4. Materialized views are used as a performance optimization so, instead of a query being computed when a user needs data, the query is precomputed and stored
5. **Aggregate**(root): a wrapping entity of your event of domain model. e.g. an Order is an aggregate of a set of line items. domain-driven-design (DDD) concept that fits well within event sourcing. **To put it as briefly as possible: you apply a command to an aggregate which then produces one or more events.**

6. write-ahead logging:  providing atomicity and durability (two of the ACID properties) in database systems. The changes are first recorded in the log, which must be written to a stable storage before converted unto a disk.

7. CDC makes use of a native “eventing” interface it is (a) very efficient, as the connector is monitoring a file or being triggered directly when changes occur, rather than issuing queries through the database’s main API, and (b) very accurate, as issuing queries through the database’s main API will often create an opportunity for operations to be missed if several arrive, for the same row, within a polling period.

***
Use case: OrderRequest
1. Actor:Receiver write OrderRequestEvent to messaging/datastore
2. Actor:Validator read OrderRequestEvent from messaging/datastore
3. Actor:Validator validate OrderRequestEvent and write OrderValidatedEvent to messaging/datastore

Use case: Query (Query)
1. OrderView read OrderValidatedEvent from messaging/datastore

***
Command/known issue:
1. Immediately write data is unable to read.

Ans: 

“Collapsing CQRS with a Blocking Read”, there are strategies for addressing this problem

2. Avoid reading from data store to form another aggregate when only receive a single event without the previous aggregate details.

Ans: 

i. You are not recording the actual event. 

ii. Erodes performance benefits of CQRS as looking up the data store. 

iii. Best way is to record what you received. new aggregation is done on READ  

