Priam supports both snapshot and incremental backups for Cassandra SSTable files and uses S3 to save these files.

## Snapshot or complete backup
Priam leverages Cassandra's snapshot feature to have an eventually consistant backup.  Cassandra's snapshot feature flushes data to disk and hard links all SSTable files into a snapshot directory. These files are then picked up by Priam and uploaded to S3.  Although snapshotting across cluster is not guaranteed to produce consistant backup of cluster, consistency is resumed upon restore by Cassandra and running repairs. 
Priam uses Quartz to schedule all tasks.  Snapshot backups are run as a recurring task.  They can also be triggered via REST API (refer API section), which is useful during upgrades or maintenance operations.  
Snapshots are run on a daily basis for the entire cluster, at a specific time, Ideally during non-peak hours. Priam's backup.hour property allows you to set daily snapshot time (refer properties). The snapshot backup orchestrates invoking of Cassandra 'snapshot' JMX command, uploading files to S3 and cleaning up the directory.  

**meta.json**
All SSTable files are uploaded individually to S3 with built in retries on failure.  Upon completion, the meta file (_meta.json_) is uploaded which contains reference to all files that belong to the snapshot.   This is then used for validation during restore.   

## Incremental backup
When incremental backups are enabled in Cassandra, hard links are created for all new SSTables created in the incremental backup directory. Since, SSTables are immutable files they can be safely copied to an external source. Priam scans this directory frequently for incremental SSTable files and uploads to S3. 

## Backup file path
To identify backup files and to avoid collision, Priam organizes the files in S3 by including time, keyspace name, token, date, DC/region and cluster name. Here is the general format:
`<App Prefix>/<Region or DC>/<Cluster name>/<Token>/<Date & Time>/<File type>/<Keyspace>/<FileName>`

Here are valid file types (refer AbstractBackupPath.BackupFileType):
`SNAP - Snapshot file
META - Meta file for all snapshot files
SST - Incremental SSTable file
`

Here is a sample snapshot file in S3:
` test_backup/eu-west-1/cass_test/37809151880104273718152734159458104939/201202142346/SNAP/MyKeyspace/MyCF-g-265-Data.db`

## Compression

## Throttling
In addition to that Priam also allows throttling the Mb/s which are read from disk. 

## Restore
When restoring data, user provides Priam with the start and end time's for the restore, Priam downloads all the keyspace snapshot files along with any incremental (if enabled) from S3 and orchestrates the stopping and starting of the Cassandra process. During this process we also backup the nodes schema file's but we remove the ring information where the original backup happened to have a clean cluster after restore, this allows us to restore the cluster with 1/2 the size of the existing cluster (Skipping alternate nodes) and run repair to regain the data which was skipped. Restoring to a different sized cluster is supported only for the Keyspaces with replication factor more than 1.
## References

* More on Cassandra's backup feature on [Datastax blog here.](http://www.datastax.com/docs/1.0/operations/backup_restore ): 
