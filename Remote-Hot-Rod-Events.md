This article outlines the design of event handling in Hot Rod protocol ([JIRA](https://issues.jboss.org/browse/ISPN-374)).
 
The idea is that Hot Rod servers should be able to notify remote clients of events such as cache entry modified, or cache entry deleted. Clients would opt in to listen to these events to avoid swamping all connected clients. It assumes that clients are able to maintain persistent connections to the servers.

# Events

The events of most interest for remote clients are cache update and cache removed.

# Client

## Add remote listener

A new operation at the client will enable remote listeners to be registered in all servers that a client is aware of. These listeners will be registered to listen for all events of interest in a cache. Clients must track these registration so that in case of a disconnect, they can resend remote listener registrations to servers.

> Optional Clients could also register for events in particular keys in a cache.

Upon adding a remote listener, the client must provide a _Source ID_ that identifies the client. This ID must have a dynamic part to it to avoid client resurrection issues. The ID will be used for the server to avoid sending events to clients that originated the events. This is particularly useful for clients that implement near-cache use cases.

Clients must ACK notifications sent by the server in order to guarantee delivery. This is required in order to support near cache use cases where updates must be consumed by connected clients.

## Remove remote listener

Remove listener registration from all servers in the cluster.

# Server

Server must track for each key or cache (depending on the interest), which clients are interested in events. It must also pending notifications for each client that have not been ACKed.