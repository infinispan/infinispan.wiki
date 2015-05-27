# Intro
As of Infinispan 7, we have support for distributed entry retrieval using the EntryRetriever framework.  This retriever allows for distributed computation for filtering and conversion of entries.  This works well enough when the only desire is to a 1:1 representation of key and values.  However it may be more beneficial instead to perform more complex operations and allow for results that do not map 1:1 to the number of keys.

# Proposal
Infinispan 8 would add a new distributed based [stream](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html) implementation.  Collections retrieved using keySet, entrySet and values would all support this.  

Currently Infinispan returns a CloseableIteratorSet, CloseableIteratorCollection for the previously mentioned methods.  A new CacheSet or CacheCollection (names to be decided) would be returned instead.  These new collections would return a CacheStream (names to be decided) when either the stream or parallelStream method is invoked.

This is a possible definition of the CacheStream interface.

```java
interface CacheStream<R> extends Stream<R> {
    // This would disable sending multiple requests at the same time, which would reduce memory usage on the 
    // originator node as it has to keep intermediate data
    CacheStream<R> sequentialDistribution();
    // Will only run the stream on the given keys.  This is done before the stream is distributed or any cache
    // loader is used to reduce overhead as needed
    CacheStream<R> filterKeys(Set<?> keys);
    // Only entries that map to given segments are operated upon.  Similarly to filterKeys this is done 
    // before the stream is processed to reduce overhead
    CacheStream<R> filterKeySegments(Set<Integer> segments);
    // Controls how many keys are returns from a remote node at at time.  Note this option is ignored for
    // terminal operators that don't deal with 1:1 mappings with keys (such as count, reduce, collect etc.)
    CacheStream<R> distributedBatchSize(long batchSize);
    // Allows registration of a segment completion listener that is notified when a segment has completed
    // processing.  If the terminal operator has a short circuit this listener may never be called.
    CacheStream<R> segmentCompletionListener(SegmentCompletionListener listener);
    // When this is enabled keys or segments are not tracked and if a rehash occurs there may be some 
    // data that is not processed or possibly duplicated.  This will be faster in almost all cases but however
    // doesn't guarantee correctness under node failure.
    CacheStream<R> disableRehashAware();
}
```

The filterKeySegments and filterKeys methods are done before sending anything remote to verify that the proper segments are requested and only keys from those owners are requested.  These methods are also utilized as a KeyFilter for the cache loader filter to prevent reading other keys if the loader supports a given filter.

This new CacheStream would allow for all Stream methods except distinct and sorted are not supported (distinct likely will never be supported and sorted will be added later).  The usefulness of the limit and skip intermediate operations are also dubious, since until sorted is implemented it would be non deterministic which entries would be returned.  All operations would be normally performed on the node that owns the data.

### This table is a brief description of what each operation would do

| Method | Behavior |
|--------- | ------------ |
| allMatch | The node(s) would return false immediately if an entry doesn't match, otherwise matching segments are transmitted to originator. |
| anyMatch | The node(s) would return true immediately if an entry matches, otherwise non matching segments are transmitted to originator. |
| collect | The combiner is additionally ran locally to combine the various results from each node. |
| count | The node would return a long per segment instead of by key |
| distinct | This operation would be extremely costly in a distributed environment as all data up to that point of the stream must be read by a single node.  Due to the memory and performance constraints this method wouldn't be supported. |
| filter | This is ran on each data owner node |
| findAny | Returns the first value that is found and immediately terminates.  Intermittently transmits which segments were found to be empty (if a value is not yet found). |
| findFirst | Same as findAny|
| flatMap | This is ran on each data owner node |
| forEach | This method may require an extra method with an additional argument to run the consumer on the originator only?  Thinking this should be distributed only and if user wants local they can call .iterator().forEachRemaining() instead |
| forEachOrdered | This method can only be done locally as it requires to see the proper order.  We don't support sorting yet though. |
| limit | This would require sequential requests for each node to verify that we haven't reached the limit yet.  This could be optimized depending on the terminator, but at this time is probably not needed.  Yet again is this that needed without sorting? |
| map | This is ran on each data owner node |
| max | This would keep track of the maximum entry by segment.  When segment(s) is completed it would send the highest entry for the given segments to the originator.  The originator would then find the highest entry to return. |
| min | Same as max, but would find the minimal entry. |
| noneMatch | Same as all match, but inverted |
| peek | This method may require an extra method with an additional argument to run the consumer on the originator only? |
| reduce | The combiner would be ran again on the originator for all the responses from the nodes |
| skip | This would force sequential requests to various nodes for a segment until skip count was exhausted.  To be honest supporting this without sorting seems unneeded? |
| sorted | This is not supported, yet! |
| toArray | This is done locally only as we need to retrieve all values to populate it |

## General Algorithm for Rehash Aware Stream
Running the stream on each node independently is not that interesting.  The interesting part is how we track entries as they move between nodes due to the addition or removal of a new node.

### Originator steps:

1. Determines what segments it must request from both the requested segments and keys (if neither is provided then all keys are considered)
2. Depending on if parallel distribution is enabled it will either start local stream operations and if enabled will send a request to each node for the segments it owns.  If parallel distribution is disabled then the originator will send each request after each node has finished processing its data set.
3. If a node was found to be suspect this node will keep track of each key it has processed for the given segment and subsequently send a request to the new owner asking for it to perform its operation again without those keys.  Nodes that have partially retrieved segments would be prioritized first.

### Remote node steps:

1. We obtain a Stream from the cache (Flag.LOCAL_MODE forced).
2. We apply the given segment and/or key filter first.  Note that these are used on the originator to determine what nodes to request data from and then subsequently sent to target node to reduce data at the first possible step
3. Assuming that fault tolerance is enabled and we are using a terminal operator that requires key knowledge (ie. convert, reduce), we add in a custom map method to turn the CacheEntry\<K, V\> into a Entry\<K, CacheEntry\<K, V\>\>.  This is important as all subsequent user provided operations are performed on the CacheEntry itself.  With this we can track what returned values belong to which key so we don't process duplicate keys.  Note that keySet and values would be just Entry<K, K> and Entry<K, V>.  The originator would then have the duty of removing the Entry and its key.  We could also serialize this more efficiently if the key still exists in the resulting value.
4. All subsequent user provided stream operations are performed.
5. As values are found from the stream we send them back as they reach the buffer size (key aware terminal operators only).  See the above table for terminal operators that do not do this.
6. If a rehash occurs in the middle that given segment is considered suspect and on the next response to the originator will be told of it being so.  The node that owned that segment may or may not send back values for keys that map to the given segment.