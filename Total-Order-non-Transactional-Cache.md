#Summary

Use the total order protocol to handle commands in non transactional cache.

#Changes in configuration:

* `transaction-protocol` attribute will be removed from `<transaction>` tag.
* `TOTAL_ORDER` option will be added `locking-mode`.

#Description (for a normal scenario):

A client invoked a write operation in node `N`:
* `N` sends a total order message to all the owners with the write operation;
* All owners deliver the write operation and perform it;
* `N` waits for all the replies and returns the result back to the client;

**Why it works?**

Since the write operations are deliver in total order by all the owners of the key(s), then when the write operation is deliver, it sees the same state and performs the same steps, generation the same new state.

**Note:**
In the initial version, the commands are processed directly in the JGroups thread. If it justifies, a new non-transactional total order manager may be created and the operations start to be processed in the remote executor service.

**Optimizations:**
The originator does not need to wait for all the replies. The reply can be marked as `STABLE` or `UNSTABLE` (or other name; the goal is to mark as unstable the replies from commands processed during the state transfer). Then, the originator waits:

1. for the first reply is the reply is marked as `STABLE`, or it is an exception, or `IGNORE_RETURN_VALUE` is set and the operation is non-conditional;
2. for the first non-null reply when the reply is marked as `UNSTABLE`.