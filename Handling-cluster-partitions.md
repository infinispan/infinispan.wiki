# Problem
It is possible and should be expected for a cluster to form multiple partitions. E.g. if the cluster has the initial topology {A,B,C,D,E}, because of a network issue (e.g. router crash) it is possible for the cluster to split into two partitions {A,B,C} and {D,E}. Assuming **DIST** mode with **numOwners=2**, both partitions end up holding a subset of data and can be in inconsistent state. Resuming the previous example, if in the original cluster the key **K** is owned by nodes D and E (numOwners=2), then after the split brain the {A,B,C} partition might consider **K** as null, which is incorrect (inconsistent).
At the moment Infinispan allows the users to be notified in the eventuality of a partition by registering [ViewChanged](http://docs.jboss.org/infinispan/6.0/apidocs/index.html?org/infinispan/notifications/class-use/Listener.html) listers but doesn't offer any support for the user to react to the partition e.g. by making the cluster as inactive in order to avoid inconsistent reads. 
This design documents a solution we consider for handling cluster partitions.

# Possible approaches
There are several approaches that can be taken for either mitigating or solving the partitioning problem:

1. Redundant networks
  * using two (or more) physical networks infrastructures the nodes in your cluster can significantly reduce the chance for partitions to happen. E.g. if the cluster is connected by two networks, each network having an availability rate of 99%, then the overall availability of the system is 99.99%. This redundancy can be configured at OS level through [IP bonding](http://www.cyberciti.biz/tips/linux-bond-or-team-multiple-network-interfaces-nic-into-single-interface.html) and doesn't require any additional Infinispan/JGroups configuration
  * note that this approach, whilst feasible for many situations doesn't avoid the possibility for the partition to happen entirely.
2. Partition merging
  * in this approach the partitions can progress individually accepting read/writes from the user application (might cause inconsistencies as described above). When the two partition discover each other as a result of the network healing, the state is merged. There are several approaches to merge the state: e.g. automatic (would require each entry to be versioned) or pass the merging logic to the application.
3. Primary partition
  * both partitions make a deterministic decision on which partition to stay active and which one to go in read-only mode (or even stop serving users entirely). The decision can be made based on quorum, e.g. the partition having **numMembers/2 + 1** nodes to win
  * when the network heals, the "loosing" partition can merge into the existing partition (which might have been modified in between) by wiping out its state and re-fetching it (state transfer)

# Our approach
In the first iteration we plan to enhance the support for partition detection and allow the user to react to a partition happening (custom policy) by making a partition as UNAVAILABLE (stop answering users' request), READ_ONLY or AVAILABLE. That is item 3 (Primary partition) as described in the previous section.

# Design

The partition handling policy is configured in the _availability_  section of the global configuration:
```xml
  <infinispan>
       <global>
           <availability>
               <!-- this is the handler that will be invoked on every node in order to handle partition.
                Nodes within the same partition are expected to react consistently to the partition change.
               --> 
               <partition-handling strategy="org.acme.MyPartitionStategy"/>
               <!-- The following might be added in the future release in order to control system's 
               availability when the persistent store is out...         
                < persistence-failure strategy="org.acme.MyPersistenceFailuerStrategy"/ >
               -->
           </availability>
       </global>
     ...
    </inifinispan>
```

```java
    interface PartitionContext {
        /**
         * returns the list of members before the partition happened.
        */
        View getPreviousView();
   
       /**
         * returns the list of members as seen within this partition.
        */
        View getCurrentView();
   
       /**
        * Returns true if this partition might not contain all the data present in the cluster before
        * partitioning happened. E.g. if numOwners=5 and only 3 nodes left in the other partition, then 
        * this method returns false. If 6 nodes left this method returns true.
        * Note: in future release for distributed caches, this method might do some smart computing based on 
        * segment allocations, so even if > numOwners nodes have left, this method might still return true.
        */
        boolean isDataLost();
    
        /**
        * Marks the current partition as read only (writes are rejected with a PartitionUnavailableException).
        **/   
        void currentPartitionReadOnly();
     
        /**
        * Marks the current partition as available or not (writes are rejected with a 
        *  PartitionUnavailableException).
        **/   
        void currentPartitionAvailable(boolean available);
    }
```

```java
    interface PartitionHandlingStrategy {
       /**
       * Might query the PartitionContext in order to determine if this is the primary partition, based on 
       * quorum and mark the partition unavailable/readonly.
       **/
       void handlePartition(PartitionContext pc);
     }
```

## To be further considered
The partition handling strategy is intended for the whole cache manager. Wouldn't it make more sense to have a per cache strategy? E.g. a certain cache might not even be affected by a partition (e.g. if asymmetric clusters are used).