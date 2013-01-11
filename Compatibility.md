# Compatibility, branches, and you 

In general, the master branch of priam coordinates with the current major version of the apache-cassandra project. The version numbers in priam branch names also correlate to the version of cassandra it works with. Thus the priam 1.1 branch works with apache-cassandra 1.1, priam 1.0 works with cassandra 1.0 (and 0.8), and so on.

Current compatibility matrix (Jan 2013) is like this:
* priam master - cassandra 1.2 only
** Note: vnode deployments are not supported yet (currently under active development).
* priam 1.1 - cassandra 1.1 only
* priam 1.0/nflx-109 - cassandra 1.0 and 0.8