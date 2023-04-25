<!-- information about microservices -->

### Transactional outbox pattern

**Problem**
How to atomically update the database and send messages to a message broker?

**Solution**
The service that sends the message first stores the message in the database as part of the transaction that updates the business entities. A separate process then sends the messages to the message broker.

### Transaction log tailing Pattern

**Problem**
How to publish messages/events into the outbox in the database to the message broker?

**Solution**
Tail the database transaction log and publish each message/event inserted into the outbox to the message broker.