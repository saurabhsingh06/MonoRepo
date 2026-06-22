# Table of contents
* **[What is kafka?](#what-is-kafka)**
* **[Why kafka exists](#why-kafka-exists)**
* **[Events](#events)**
* **[Topic](#topic)**


# What is Kafka?

Apache Kafka is a distributed event streaming platform used to build real-time data pipelines and event-driven applications at massive scale.

Think of Kafka as a highly scalable, fault-tolerant, and durable central nervous system for data in an organization.

### Before Kafka, systems used:
- Direct API calls (REST/gRPC)
- Databases for communication
- Traditional message brokers  

### Think of Kafka as:

Applications  
&nbsp; &nbsp; ↓  
Kafka  
&nbsp; &nbsp;  ↓  
Applications

&nbsp;

# Why Kafka Exists?
Most developers make a mistake: they learn Topics, Partitions, and Consumers first.

The real question is:

What problem was Kafka created to solve?

If you understand that, every Kafka concept will make sense naturally.

### Before Kafka
Imagine an e-commerce system.

When an order is placed:
- Order Service creates order
- Calls Payment Service
- Payment Service processes payment
- Calls Inventory Service
- Inventory updates stock
- Calls Notification Service
- Notification sends email

This is called synchronous communication.

### Problems kafka solves
- **Problem 1:** Tight Coupling - Suppose notification service fails then order will not be places or any of these service fails order will not be place

    - Order creation may fail even though:
        - Payment succeeded
        - Inventory updated  
        because Notification failed.  
        A non-critical service can break the entire flow.

- **Problem 2:** Data Loss  
    Suppose Order Service sends:  
    ```{"orderId": 1001}```  
    to Analytics Service.  
- Analytics is down.
- Message disappears.
- Later: Analytics missed that order forever.
- No replay.
- No recovery.
- No audit trail.

&nbsp;

# Events
In **Apache Kafka**, an **event** is a record of something that happened in a system.

Think of it as a message or a fact that describes an action, such as:

- "User signed up"
- "Order placed"
- "Payment completed"
- "Temperature changed to 30°C"


Here's how the main properties of a Kafka event appear (often called a "record" in Kafka):

| Field      | Description                                                                                       | Example                            |
|------------|---------------------------------------------------------------------------------------------------|------------------------------------|
| Key        | Identifier for the event's source. Determines partitioning.                                       | `userId = 123`                     |
| Value      | The payload or data itself—the action or fact.                                                    | `{ "name": "Alice", "action": "signup" }` |
| Timestamp  | When the event occurred. Not always when it was written to Kafka.                                 | `2023-09-07T13:45:10Z`             |
| Headers    | Optional metadata, such as trace IDs, message type, or other information for consumers/producers. | `{ "traceId": "abc-123" }`         |

> **Summary:**  
A Kafka event (record) is thus a tuple of these fields:  
**Key, Value, Timestamp, Headers**


&nbsp;

# Topic
A **Topic** in Kafka is a named category or feed to which records (events) are sent by producers. You can think of a topic as a logical channel to which events about a particular thing are published and from which interested consumers can read.

**Example Topics:**
- `user-events`
- `order-events`
- `payment-events`
- `inventory-events`

Here’s how it works in practice:

**1. Producing Events to a Topic**

When an application (producer) wants to send some data, it chooses the relevant topic. For instance, if a new order is created:

```
Producer (Order Service)
      |
      v
  "order-events" topic
```

**2. Consuming Events from a Topic**

Applications (consumers) subscribe to a topic to receive events. For example, a fulfillment service might consume from "order-events":

```
"order-events" topic
      |
      v
Consumer (Fulfillment Service)
```

- **One topic can have many producers:** Multiple order microservices can all send events to "order-events".
- **One topic can have many consumers:** Analytics, fulfillment, and notification services can all read the same order data from "order-events".
- **Topic is NOT a Queue** Kafka Topic behaves more like an append-only log.
- **Topic Retention** Kafka keeps data for a configured period.

    Example:

    7 days  
    30 days  
    90 days  
    365 days  

    After retention expires  
    Old events deleted



**Summary:**  
A topic groups related events and decouples producers from consumers—producers don’t need to know who will consume events, and consumers don’t need to know who produced them.



&nbsp;
# What is a Kafka Cluster?
A Kafka Cluster is:  
A collection of Kafka brokers that work together to store, replicate, and serve data.

**Example:**

```
Kafka Cluster

+---------+
| Broker 1|
+---------+

+---------+
| Broker 2|
+---------+

+---------+
| Broker 3|
+---------+
```

All brokers together form one Kafka cluster.

### How one should decide no of brokers?