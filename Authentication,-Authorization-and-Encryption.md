# Introduction

Security within Infinispan needs to be implemented at several layers:

* within the core library, to provide coarse and fine-grained access control to CacheManagers, Caches and data and to provide encryption of data
* over remote protocols, to obtain credentials from remote clients and to secure the transport using encryption
* between nodes in a cluster, so that only authorized nodes can join and to secure the transport using encryption

TBC