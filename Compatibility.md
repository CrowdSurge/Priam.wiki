# Compatibility, branches, and you 

Current compatibility matrix (March 2016) is like this:
* priam master - Cassandra 2.0.
  * Note: vnode deployments are not supported yet, but you can use priam for the "one token per node" paradigm (basically, everything before vnodes).
* priam 3.x - Cassandra 2.1 - 2.2
* priam 1.2 - Cassandra 1.2 only
* priam vnodes - a Work In Progress that is integrating c* 1.2's vnodes into priam. DO NOT USE IN PRODUCTION, it's far from ready (August 2013).
* priam 1.1 - Cassandra 1.1 only, **no longer under active devleopment**
* priam dse - this was an experimental branch to get the basic integration with Datastax Enterprise going. That work was rolled up into the proper 1.1 branch (as of early March 2013).
* priam 1.0/nflx-109 - Cassandra 1.0 and 0.8, **no longer under active devleopment**