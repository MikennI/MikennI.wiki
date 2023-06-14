## Elastic Block Store

Amazon EBS or Elastic Block Store is basically a storage device (like a HDD) for EC2 instances. Amazon EBS is recommended for systems that require frequent updates over a long period of time. Below are some of the various kinds of EBS drives:

**General Purpose SSD Volume** (gp2 and gp3) - Best suited for medium workloads and test environments. Balances price and performance.

**Provisioned IOPS SSD Volumes** (io1 and io2) - Provide the best environment for I/O intensive workloads that are sensitive to storage and consistency. io2 volumes provide the highest levels of durability and performance.

**Throughput Optimized HDD Volumes** (st1) - provide low cost magnetic storage that defines performance in terms of throughput rather than IOPS. Useful for large, sequenced workloads.

**Cold HDD Volumes** (sc1) - the same as Throughput volumes only difference being that it is more suited for cold data; meaning data that is accessed infrequently.

***

### EBS Snapshots

EBS Snapshots basically backup an EBS drive's file contents, not the total space of the drive. They are also incremental backups meaning that only data updated/added after the last snapshot is saved - not the entire backup.

Snapshots can be archived, restored from a recycle bin, and opened via fast snapshot restore (fsr). Fast snapshot restore allows a snapshot to have no latency on the first use (this costs money).

### Multi-Attach

EBS Multi attach allows an EBS volume to attached to multiple instances in the same availability zone. The max number of instances this can be done with is **16**.

### EBS Instance Store

EBS Instance store is a short term ephemeral drive that is used for things such as caches, scratch data, and other temporary content. Basically - it is for data that changes frequently. **Instance stores are ephemeral because all data is lost when the instance is powered off**.

### Elastic File Storage (EFS)

EFS is a set it and forget it storage system in which files can be accessed across multiple AZ's and instances. The advantage of this is that it is much quicker to set up and run, only downside is that it costs more money.

EFS-IA (which is a part of EFS) is basically a tool that holds inactive files that were originally in EFS. For example if a file is not accessed for 30 days, it is sent to EFS-IA which is a place where files can be stored for cheaper.
