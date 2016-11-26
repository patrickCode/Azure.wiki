## Contents
1. Introduction and Definitions


### Enterprise Service Bus
An Enterprise Service Bus (ESB) is a software architecture model used for designing and implementing the interaction and communication between mutually interacting software applications in Service Oriented Architecture.

### Message Bus
A Message Bus is combination of common data model, a common command set, and a messaging infrastructure to allow different systems to communicate through a shared set of services. 
	- Enterprise Integration Patterns

### Internet Service Bus
The Internet Service Bus (ISB) links devices to each other's, devices to local servers, Web Sites to Web Sites, and ESBs to ESBs, and  is itself is an ESB. The ESB is a platform for "do-it-yourself" composite applications and business processes. The ISB is also an example of Software as a Service (SaaS)
	- The Architecture Journal (2007)

### Capabilities of Messaging Bus
	- Communication Channel (sending and receiving messages)
	- Load Levelling - Act as a buffer between sender and receiver.
	- Temporal Decoupling

### Azure Brokered Messaging
Messaging Entities
	- Namespace
		○ Queue - Point to Point messaging. FIFO pattern
		○ Topics - Message send to Topics will be broadcasted to the Subscriptions. Publish-Subscribe Messaging.
			§ Subscriptions - Messages are received from subscriptions

Features
	- Publish-Subscribe. Messages can be broadcasted to multiple receivers based on routing rules in the messaging entities.
	- Dead Lettering. Invalid or Poison messages can be moved to a dead-letter queue.
	- Message Sessions. Related messages can be grouped together in sessions and processed together.
	- Request-Response Correlation. Response messages can be correlated with the appropriate request messages to allow for asynchronous two-way communication.
	- Message Deferral. Messages can be preserved on a messaging entities and retrieved later for processing.
	- Scheduled enqueue Time. Messages can be sent to a Messaging Entity and then enqueued at a specified time.
	- Duplicate Detection. Duplicate messages can be ignored by a messaging entity.
	- Message Expiration. Messages can be configured to expire after a specified duration.

Service Bus Protocols
	- AMQP (Advanced Messaging Queuing Protocol). Used by Service Bus SDK.
	- HTTP. Provides communication where firewalls may limit connectivity on other protocols