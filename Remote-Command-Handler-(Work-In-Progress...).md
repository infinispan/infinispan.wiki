# Summary

In clustered caches, the data if always replicated other nodes. When a node receives a command, the command is always processed immediately. However, this approach have some problems because some commands are not independent (depending on other events or the updates conflict between them) that will make the thread enter in a waiting state. The worst scenario occurs when all threads are waiting a none of them are available to notify them. In this scenario, the cluster blocks and exceptions start to be thrown.

# Goal 

Implement a "smarter" algorithm to handle remote commands.

# Algorithm

In the following, it explains how the remote commands are handled.

## Introducing the `RemoteLockCommand`, the `RemoteLockOrderManager` and the `LockLatch`

The `RemoteLockCommand` is the interface that the `RpcCommands` must implement to be handled by this algorithm. The interface has a single method to return the key(s) to lock, `Collection<Object> getKeysToLock()`

The `RemoteLockOrderManager` main goal is to order conflicting commands. Two or more commands conflict if they update in one or more common key(s). Since the lock can only be acquired by a single command, the `RemoteLockOrderManager` will define which command advances while the others are queued. The interface only has a single method, `LockLatch order(RemoteLockCommand)`

The `LockLatch` is a latch that notifies when the command can be processed and notifies when the command is done with its work. It has two methods:

* `boolean isReady()`: returns `true` when it likely to acquire the `Lock` uncontented.
* `void release()`: when it is done with its work. This will notify queued command and they are processed if ready.

When the command is ready, it is sent to the executor service to be processed.

## How handling is made?

### Read Command

No changes are made. When a read command is delivered, it is processed directly in the JGroups thread.

### Non-Transactional Cache

We have two types of write commands: the ones delivered by the primary owner, which has the goal to lock the key and send the update to the backup owners; and the ones delivered by the backup owner. Since the later ones does not block (i.e. they don't need an external event), they are processed immediately in the JGroups threads. 

The commands delivered by the primary owner requires a little more work since they communicate with the backup owners synchronously. Also, they need to acquire the lock on the key. For these reason, they are sent to the `RemoteLockOrderManager` to be ordered.

**State Transfer**
No changes needed neither special code. If the command if processed in the wrong topology id, an exception is thrown and the command is retried. The `LockLatch` and the `Lock` are release anyway.

**Update: 16/09**
Needs to be implemented for the `PutMapCommand` and the `ClearCommand`.

### Transactional Cache

**Update: 16/09**
Not implemented yet... (TODO)

#### Pessimist Caches

In pessimistic caches, the algorithm should handle the following commands:

* `LockControlCommnad` 
* `PrepareCommand`
* `RollbackCommand`