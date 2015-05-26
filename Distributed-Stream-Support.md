# Intro
As of Infinispan 7, we have support for distributed entry retrieval using the EntryRetriever framework.  This retriever allows for distributed computation for filtering and conversion of entries.  This works well enough when the only desire is to a 1:1 representation of key and values.  However it may be more beneficial instead to perform more complex operations and allow for results that do not map 1:1 to the number of keys.

# Proposal
Infinispan 8 would add a new distributed based [stream](https://docs.oracle.com/javase/8/docs/api/java/util/stream/Stream.html) implementation.  Collections retrieved using keySet, entrySet and values would all support this.  

Currently Infinispan returns a CloseableIteratorSet, CloseableIteratorCollection for the previously mentioned methods.  A new InfinispanSet or InfinispanCollection (names to be decided) would be returned instead.  These new collections would return an InfinispanStream (names to be decided) when either the stream or parallelStream method is invoked.