== Goal

Make Infinispan a Debezium source connector.
Improve as much as possible change event capture minimizing the risk of change loss.
The state in Kafka must be eventually consistent with the Infinispan state.

This proposal also integrates lightly with Infinispan: it does not require a native event log system in Infinispan.

== Proposal

The total order would not be global across the system but per key.
The accepted order will be the one eventually captured in Kafka.

Integrate Debezium as a library and Infinispan interceptor in each node.
That Debezium library will collect changes and write them in a Kafka queue.

Each node has a Debezium connector instance embedded that listens to the
operations happening (primary and replicas alike).
This can be done via an Infinispan interceptor sending the events to a queue.
That queue is listened by a Debezium thread.
All of this process is happening async compared to the operation.

Per key, a log of operations is kept in memory (it contains the key, the
operation, the operation unique id and a ack status.

If on the key owner, the operation is written by the Debezium connector
to Kafka when it has been acked (whatever that means is where I'm less
knowledgable and needs to be clarified).

On a replica, the kafka partition is read regularly to clear the
in-memory log from operations effectively stored in Kafka.
If the replica becomes the owner, it reads the kafka partition to see
what operations are already in and writes the missing ones.

There are a few cool things:

- few to no change in what Infinispan does
- no global ordering simplifies things and frankly is fine for most
 Debezium cases. In the end a global order could be defined after the
 fact (by not partitioning for example). But that's a pure downstream
 concern.
- everything is async compared to the Infinispan ops
- the in-memory log can remain in memory as it is protected by replicas
- the in-memory log is self cleaning thanks to the state in Kafka

This model works as long as we don't lose two owners consecutively before enough replicas have caught up (queue change wise).

== What happens when two owners die too fast

We're in trouble.

== Alternative

Rely on a full fledge log handled by Infinispan itself: see [Gustavo's proposal](https://github.com/infinispan/infinispan/wiki/Remote-Listeners-improvement-proposal).
On that front, it looks like a full fledge log is more complex to get right and we can start with proposal Deelog before exploring the full-fledge log.

== Opened questions

How to capture transaction