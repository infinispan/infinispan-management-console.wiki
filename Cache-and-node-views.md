#Cache view

For caches, we have two statistics sections: the main stats section where we plan to display cluster-wide statistics for that particular cache and per Infinispan node cache statistics section where we would display statistics for that particular cache on each Infinispan node. Perhaps, it is better to include a screenshot:

[[images/cache-view.png]]


#Node view

For nodes, we also have two statistics sections: the main stats section where we plan to display aggregate stats for that particular Infinispan node and another section where we display statistics for each cache running on that particular Infinispan node. Perhaps, it is better to include a screenshot here as well:

[[images/node-view.png]]

It seems reasonable to have as much overlap between statistics on those two main sections (for both cluster and node views) not only for consistency but to be able to quickly diagnose if a particular Infinispan node is underperforming, if only a particular cache on a particular node is having issues and so on.

Here is the pool of stats/metric we have available in each stats group.

## Clusterwide cache stats:
       
* clusterwide-average-read-time         
* clusterwide-average-remove-time
* clusterwide-average-write-time        
* clusterwide-cache-loader-loads        
* clusterwide-cache-loader-misses
* clusterwide-time-since-start
* clusterwide-time-since-reset      
* clusterwide-hit-ratio              
* clusterwide-hits                   
* clusterwide-invalidations            
* clusterwide-misses                    
* clusterwide-number-of-entries        
* clusterwide-number-of-locks-available 
* clusterwide-passivations              
* clusterwide-read-write-ratio       
* clusterwide-remove-hits               
* clusterwide-remove-misses          
* clusterwide-stores                    
* clusterwide-activations     


## Per cache stats on each node:

* average-read-time
* average-remove-time
* average-replication-time
* average-write-time
* cache-loader-loads
* cache-loader-misses
* cache-loader-stores 
* remote-timeout
* invalidations
* remove-hits
* remove-misses
* replication-count
* replication-failures
* l1-lifespan
* hits           
* misses
* segments
* number-of-entries
* number-of-locks-available
* number-of-locks-held
* time-since-reset
* time-since-start
* prepares
* rollbacks
* passivations
* owners
* success-ratio



## Inifinispan aggregate node stats:

* average-read-time
* average-remove-time
* average-write-time
* created-cache-count
* define-cache-count
* running-cache-count
* evictions
* hit-ratio
* hits
* misses
* number-of-entries
* read-write-ratio
* remove-hits
* remove-misses
* running-cache-count
* stores
* time-since-reset
* time-since-start