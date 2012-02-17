Priam supports both snapshot and incremental backups for Cassandra SSTable files and uses S3 to save these files.

## Snapshot or complete backup
Priam leverages Cassandra's snapshot feature to have an eventually consistant backup.  Cassandra's snapshot feature flushes data to disk and hard links all SSTable files into a snapshot directory. These files are then picked up by Priam and uploaded to S3. 

http://www.datastax.com/docs/1.0/operations/backup_restore

In addition to that Priam also allows throttling the Mb/s which are read from disk.  Snapshots are run on a daily basis for the entire cluster, at a specific time, Ideally during non-peak hours. Although snapshotting across cluster is not guaranteed to produce consistant backup of cluster, consistency is resumed upon restore by Cassandra and running repairs. Snapshots can also be triggered on demand via Priam's REST API during upgrades and maintenance operations.

## Incremental backup

When incremental backups are enabled in Cassandra, hard links are created for all new SSTables created in the incremental backup directory, SSTables are immutable files and hence they can be safely copied to an external source. Priam scans this directory frequently for incremental SSTable files and uploads to S3. When restoring data, user provides Priam with the start and end time's for the restore, Priam downloads all the keyspace snapshot files along with any incremental (if enabled) from S3 and orchestrates the stopping and starting of the Cassandra process. During this process we also backup the nodes schema file's but we remove the ring information where the original backup happened to have a clean cluster after restore, this allows us to restore the cluster with 1/2 the size of the existing cluster (Skipping alternate nodes) and run repair to regain the data which was skipped. Restoring to a different sized cluster is supported only for the Keyspaces with replication factor more than 1.

## Compression

## Throttling



