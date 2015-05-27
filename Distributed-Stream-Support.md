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
    CacheStream<R> filterKeys(Set<?> keys);
    // Controls how many keys are returned 
    CacheStream<R> distributedBatchSize(int batchSize);
    // Allows registration of a segment completion listener that is notified when a segment has completed
    // processing and will not be requested again.
    CacheStream<R> segmentCompletionListener(SegmentCompletionListener listener);
    // When this is enabled keys or segments are not tracked and if a rehash occurs there may be some 
    // data that is not processed or possibly duplicated.
    CacheStream<R> disableRehashAware();
}
```

The filterKeySegments and filterKeys methods are done before sending anything remote to verify that the proper segments are requested and only keys from those owners are requested.  These methods are also utilized as a KeyFilter for the cache loader filter to prevent reading other keys if the loader supports a given filter.

This new CacheStream would allow for all Stream methods except distinct and sorted are not supported (distinct likely will never be supported and sorted will be added later).  All operations would be ran on the owner node for the given data.  Any exceptions or special cases are noted in the table below.

| Method | Behavior |
|--------- | ------------ |
| allMatch | The node(s) would return false immediately if an entry doesn't match, otherwise matching segments are transmitted to originator. |
| anyMatch | The node(s) would return true immediately if an entry matches, otherwise non matching segments are transmitted to originator. |
| collect | The combiner is additionally ran locally to combine the various results from each node. |
| count | The node would return a long per segment instead of by key |
| distinct | This operation would be extremely costly in a distributed environment as all data up to that point of the stream must be read by a single node.  Due to the memory and performance constraints this method wouldn't be supported. |
| findAny | Returns the first value that is found and immediately terminates.  Intermittently transmits which segments were found to be empty (if a value is not yet found). |
| findFirst | Same as findAny|
| forEach | This method may require an extra method with an additional argument to run the consumer on the originator only? |
| forEachOrdered | Same as forEach |
| limit | |
| max | This would keep track of the maximum entry by segment.  When segment(s) is completed it would send the highest entry for the given segments to the originator.  The originator would then find the highest entry to return. |
| min | Same as max, but would find the minimal entry. |
| noneMatch | Same as all match, but inverted |
| reduce | The combiner would be ran again on the originator for all the responses from the nodes |
| skip | This would force sequential requests to various nodes for a segment until skip count was exhausted.  To be honest supporting this without sorting seems unneeded? |
| sorted | This is not supported, yet! |
| toArray | This is done locally only as we need to retrieve all values to populate it |
