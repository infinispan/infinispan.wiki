# Intro
As of Infinispan 7, we have support for distributed entry retrieval using the EntryRetriever framework.  This retriever allows for distributed computation for filtering and conversion of entries.  This works well enough when the only desire is to a 1:1 representation of key and values.  However it may be more beneficial instead to perform more complex operations and allow for results that do not map 1:1 to the number of keys.

# Proposal
Infinispan 8 would add a new distributed based [stream](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html) implementation.  Collections retrieved using keySet, entrySet and values would all support this.  

Currently Infinispan returns a CloseableIteratorSet, CloseableIteratorCollection for the previously mentioned methods.  A new CacheSet or CacheCollection (names to be decided) would be returned instead.  These new collections would return an CacheStream (names to be decided) when either the stream or parallelStream method is invoked.

This is a possible definition of the CacheStream interface.

```java
interface CacheStream<R> extends Stream<R> {
    // This would enable sending requests to all other remote nodes compared to one at a time
    CacheStream<R> parallelDistribution();
    // Only segments in the set would be used
    CacheStream<R> filterKeySegments(Set<Integer> segments);
    // Not sure we can do generics here while supporting values collection
    CacheStream<R> filterKeys(Set<Object> keys);
    // Controls how many keys are returned 
    CacheStream<R> distributedBatchSize(int batchSize);
    CacheStream<R> segmentCompletionListener(SegmentCompletionListener listener);
    // When this is enabled keys are not tracked and if a rehash occurs there may be some data that is
    // not processed or possibly duplicated
    CacheStream<R> disableRehashAware();
}
```

The filterKeySegments and filterKeys methods are done before sending anything remote to verify that the proper segments are requested and only keys from those owners are requested.  These methods are also utilized as a KeyFilter for the cache loader filter to prevent reading other keys if the loader supports a given filter.
