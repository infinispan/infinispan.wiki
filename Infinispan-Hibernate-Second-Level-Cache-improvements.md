# WORK IN PROGRESS, DOCUMENT NOT FINISHED...

This wiki contains ideas for improvement in the Infinispan-based Hibernate Second-Level Cache implementation that address both performance improvements and lacking functionality.

# Local vs Clustered

The current implementation provides a single region factory implementation, `InfinispanRegionFactory`, regardless of whether Hibernate is clustered or not. To be able to address performance improvement in different scenarios, it would help to separate the region into two regions, once for local, single node, scenarios and another for clustered multi-node environments. By doing so, each region could make the most of each use case, e.g. 

* Apply context flags relevant to the use case.
* Avoid `putForExternalRead` starting a new transaction when using local caches and `read-only` entities.

# Missing concurrent strategies

Currently Infinispan-based 2LC implementation only supports `read-only` and `transactional` concurrency strategies, and hence neither `read-strict` and `read-write-non-strict` are implemented. These two strategies are used when no JTA transaction manager is available and entities/collections need to be updated.

Implementing these concurrency strategies for local caches is relatively straightforward. For clustered environments though, you want to avoid having partially applied updates around the cluster, and using a transaction manager avoids that. Once quick way to get around this issue would be to configure the entity/collection cache with a batching transaction manager.

# Avoid Transactions

In the current set up, transactional Infinispan caches are needed when running Hibernate 2LC in a cluster or when using Hibernate locally with entities that need updating. Big performance improvements could be achieved if no transactions would be required to keep the cache consistent. 

For a fully non-transactional implementation to work, the following use cases would need to be addressed:

* Avoid updates overriding deletes: Once an entity/collection has been inserted, it can only be updated or deleted. Once it's deleted, it needs to be inserted again and hence it cannot be updated. Having tombstones within  Infinispan is one way to avoid this.
* Avoid older updates overriding newer updates: Once transactions are disabled, versioning information provided by the entity/collection itself (often dictated by the DB) can indicate which version of the entity/collection is newer than the other, and hence avoid this problem.
* Avoid partial cluster wide updates: When running in a cluster, there's a possibility that an update might not be applied in all nodes. When that happens and transactions are enabled, there's a rollback phase that makes sure no such thing happens. With transactions disabled, there's no rollback phase. If the cache is synchronous, the caller would get a failure but it'd its responsibility to either retry the update or remove the entity/collection from the cache cluster wide, which could again be partially applied. If the cache would be asynchronous, the failure would go unnoticed. So, the question would be, how would a node detect that when an entity/collection is retrieved from the cache, it's stale because the database contains a newer version? The cache is there to avoid having to go the database...

# Better `putFromLoad` implementation

One of the most complex areas within the current Infinispan-based Hibernate 2LC implementation is the `putFromLoad` validator which was added to solve [HHH-4520](https://hibernate.atlassian.net/browse/HHH-4520). Effectively, it validates whether entity/collection that has been read from the database can be allowed to be put in the cache, an operation commonly known as `putFromLoad`.

To speed up `putFromLoad` operations, Infinispan uses a `[putForExternalRead](http://infinispan.org/docs/7.2.x/user_guide/user_guide.html#_putforexternalread_operation)` operation that speeds up put calls when putting data that comes from an external source. A key aspect of this operation is that it does not participate on an ongoing transaction, so there can be situations when `putForExternalRead` could store stale data in the 2LC. Example:

* Transaction 1 (T1) reads collection, results in cache miss.
* T1 goes to database to read collection
* Transaction 2 (T2) reads collection, cache miss, results in cache miss.
* T2 goes to database to read collection
* T2 calls Infinispan's `putForExternalRead` to store the collection
* T2 removes or updates collection
* T1 does Infinispan putForExternalRead to store *stale* collection

The way Infinispan 2LC implementation gets around this, while still using `putForExternalRead` is by doing the following:

...