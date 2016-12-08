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

### Event storage

In order to broaden usage scope of remote listener by addressing the above issues, a storage of events
would be required. 
  
Each cache would be associated with an off-heap bounded event storage cache that would persist the events with a monotonically increasing id. This cache will be indexed so that retrieval by id range is efficient.

The write to the event log would be async in order to not affect normal data writes.

### The client

The client would register a listener to the server and if it specifies ```includeState=true``` it will receive all the contents of the event storage cache before receiving the changes on the data. Otherwise, upon registration, it will receive back the id of the most recent event.

The client would then store locally the id of the last event consumed/received and would ask the server 
for the next events, passing back the last acknowledged id. The client can also be configured with a batch size (or a poll frequency) to control the events polling frequency.

This pull style architecture will allow the client to consume messages in its own pace, and if the client dies and comes back later, as long as the last id consumed is available, it can resume consuming messages from where it stopped.

Also, events would not be lost during a failover scenario: the events would continue to be saved on the server while the client registers a new listener to another server in the cluster, and when the listener is up and running, comsumption would be carried on from the last id.

### Open questions

Sync listeners? 
Event cache persistence?  


































