## Background

With [ISPN-374](https://issues.jboss.org/browse/ISPN-374), remote listeners were introduced allowing Hot Rod clients 
to receive notifications of cache events happening in the cluster.
In order to receive those events, the Hot Rod client internally registers itself with a single server from the cluster, which in turn will act as the proxy for all events happening on other nodes. 

#### Fail-over

If the server where the listener was registered goes down, the Hot Rod client automatically registers itself with another server, thus providing transparent fail-over.

#### At-most-once deliver

During a fail-over, more precisely between the time the server previously holding the listener goes down and the time a new listener registration happens in another server, the events that happened while the listener was being setting up will not be replayed to the client by default, making the notification subsystem in this situation a "at-most-once" delivery.

#### At-least-once deliver

In order to avoid loosing events during fail-over, a client can configure a listener with ```includeCurrentState=true```, causing it to send the entire state of the cluster upon listener registration. Before sending the state, a fail-over event will be generated in order to signal to the client that the listener registration changed and thus allow for any client-side action.
The usage of ```includeCurrentState=true``` makes the notification subsystem 'at-least-once', since duplicated messages will be received in case of fail-over, but no state should be lost.

## Issues

#### State vs Event

The eventset that is sent when using ```includeCurrentState=true``` actually represents the cache state at the moment of the registration of the listener, so it does not accurately replay events that occurred previously in the cache. Example, consider the following history between client and servers:

REGISTER LISTENER ON SERVER1   
CACHE.PUT(K,V)   
CACHE.PUT(K,V2)  
SERVER1 GOES DOWN    <-- Begin fail-over  
CACHE.REMOVE(K)  
CACHE.PUT(K,V3)  
CACHE.PUT(K,V4)  
REGISTER LISTENER ON SERVER2  <-- End fail-over  

The client would receive two notifications before the fail-over in this scenario: CREATED(K,V) and MODIFIED(K,V2). After the fail-over another event with CREATED(K,V4) is sent since this was the state when the listener was registered for the second time. The removal of K and further change to (K,V3) would be collapsed.

This behavior is sufficient for near caches that are just interested in the state, not on 
the actually event history that led to the state. This is not true for Continuous queries where
the fact that an entry is removed from a matching query is meaningfull.

#### Performance
For large caches and large number of listeners, the includeCurrentState can be overkill. 


## The proposal

In order to broaden usage scope of remote listener by addressing the above issues, a storage of events
would be required. 
  
Each cache would be associated with an event storage cache that would persist the events.   

The event storage would be DIST for redundancy, and writes would be forced to be local-only to reduce latency.   

The cache where events are originated from and the event storage cache would need to have matching consistent hashes 
(```SyncConsistentHashFactory```?) so that remote writes are avoided.  

The event storage would need to be bounded in size (configurable) so that it can be used to replay events that happened only during fail-over windows.  

Upon client listener registration, a usage of ```includeCurrentState=true``` will cause the server to replay events contained in the event storage instead of all state.

































