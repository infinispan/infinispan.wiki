#Context
The current(as of Infinispan 6.0) eventing support in Infinispan has the following limitation: the registered listeners are local to the node where the event has produced. E.g. considering an distributed cache with _numOwners=2_ which runs on nodes {A,B,C,D,E} and _K_ being a key in the cache, with owners(K)={A,B}. A [@CacheListener](http://docs.jboss.org/infinispan/6.0/apidocs/org/infinispan/server/websocket/CacheListener.html) instance registered on node C does not receive notifications on any events related to the key _K_ such as the entry being created, removed or updated. It is only the **local** listeners in A and B which receive this notifications. 
This document describes an design approach for implementing **cluster** listeners: listeners that are to be notified on certain events disregarding where the events actually occurred. Resuming the previous example, a **cluster** listener registered on C can subscribe to notifications of events originated by adding, removing or updating _K_.

## Befits
There are several problems that **clustered** listeners help solving:
* [materialized views] (http://en.wikipedia.org/wiki/Materialized_view): for queries that are run very frequently against the grid, instead of repeating the query on every request, one can register a cluster listener that would define the query and keep track of the query result. This fits very nicely for situations where the query is run frequently but the result of the query is amended rarely. 
* [Complex Event Process (CEP)] (http://en.wikipedia.org/wiki/Complex_event_processing) because the listeners allow state, certain basic CEP conditions can be implemented within the listeners. For more complex state processing (or in order be allowed to define CEP logic dynamically) an proper CEP engine can be plugged in, such as [Drools](http://www.jboss.org/drools/)

#Suggested solution
For consistency and simplicity we plan to build the cluster listener logic on top of the existing  [@CacheListener](http://docs.jboss.org/infinispan/6.0/apidocs/org/infinispan/server/websocket/CacheListener.html) API. 

##API changes 

A new method is added on the `Cache` API to allow cluster listener registration: 
```java
/**
* Registers a clustered listener that will be notified on events that pass the filter condition.
* The listener object should be annotated the same way as local listeners are being annotated, using 
* the [@Listener] [@CacheListener](http://docs.jboss.org/infinispan/6.0/apidocs/org/infinispan/notifications/Listener.html). 
* Unlike a local listener, a cluster listener can only register for the following type of events: @CacheEntryModified, @CacheEntryRemoved and @CacheEntryCreated.
* @param filter decides which events should be feed to the cluster listener at the originating node, in order to reduce network traffic.
* @param converter creates a projection on the filtered entry's value, in order to reduce network traffic.
* This value will be returned e.g. by the CacheEntryCreatedEvent#getValue()
*/
Cache.addClusteredListener(Object listener, Filter filter, Converter converter);
```

```java
interface Filter<K,V> {
  boolean accept(K key, V value, Metadata metadata)
}
```

```java
/**
* Builds a projection of V which is send to the node where the listener is registered.
*/
interface Convertor<K,V,C> {
  C convert(K,V, Metadata metadata);
}


##Lifecycle


##Internals


#Related