#Context
The current(as of Infinispan 6.0) eventing support in Infinispan has the following limitation: the registered listeners are local to the node where the event has produced. E.g. considering an distributed cache with _numOwners=2_ which runs on nodes {A,B,C,D,E} and _K_ being a key in the cache, with owners(K)={A,B}. A [@CacheEntryCated](http://docs.jboss.org/infinispan/6.0/apidocs/org/infinispan/notifications/cachelistener/annotation/CacheEntryCreated.html) listener registered on node C won't be notified in this event

#Suggested solution

##API

##How it works internally


#Related

