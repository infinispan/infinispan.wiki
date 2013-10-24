This article outlines the design of event handling in Hot Rod protocol ([JIRA](https://issues.jboss.org/browse/ISPN-374)).
 
The idea is that Hot Rod servers should be able to notify remote clients of events such as cache entry modified, or cache entry deleted. Clients would opt in to listen to these events to avoid swamping all connected clients. It assumes that clients are able to maintain persistent connections to the servers.

# Client

## Add remote listener

A new operation at the client will enable remote listeners to be registered in all servers that a client is aware of. These listeners will be registered to listen for all events of interest in a cache. Clients must track these registration so that in case of a disconnect, they can resend remote listener registrations to servers.

> Optional Clients could also register for events in particular keys in a cache.

Upon adding a remote listener, the client must provide a _Source ID_ that identifies the client. This ID must have a dynamic part to it to avoid client resurrection issues. The ID will be used for the server to avoid sending events to clients that originated the events. This is particularly useful for clients that implement near-cache use cases.

Clients must ACK notifications sent by the server in order to guarantee delivery. This is required in order to support near cache use cases where updates must be consumed by connected clients.

Clients will need to send periodic heartbeats (i.e. ping commands) to either one or all the servers (TBD) so that serves know if the clients are still active. This is important for garbage collection process on the server side of non-ACKd notifications. Hearbeat messages will only be sent when no client requests are being sent to the server. Sending cache operations to servers should be considered heartbeat in itself.

## Remove remote listener

Remove listener registration from all servers in the cluster.

# Server

Server must track for each key or cache (depending on the interest), which clients are interested in events. It must also track pending notifications for each client that have not been ACKed. Clients that disconnect, or stop responding, will have these pending notifications garbage collected after a certain amount of time.

As a result of a server failure, some events for committed data might not be sent to clients. This would have a negative impact on the client since a server failure could lead to clients storing stale data in a near-cache use case for remote events. So there needs to be an alternative way to send these events to clients. This could either be by having multiple servers track notifications for a particular key (iow, not just the primary owner of the key), or by having pending notifications be stored in a local cache that writes through to a local single file cache store (TBD).

# Events

The events of most interest for remote clients are cache update and cache removed. Events will not include value associated with cache keys to avoid overloading the network. Clients can, upon receiving an event, lazily retrieve the value associated with the key from the server. 