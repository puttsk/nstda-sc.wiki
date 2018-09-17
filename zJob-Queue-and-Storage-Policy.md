# Node name

# Cluster
| Year| Cluster Name  | Nodes | CPU (Core) | Memory (GB) | Storage (GB) | 
| --------- |:------------:|:------------:| -----:|:-------------:| :-------------:| 
|2018 | N01 | 3 | 60 | 1536 | 22500 | 
|2018 | N02 | 72 | 2720 | 3648 | 15680 | 
|2019 | N03 | - | - | - | - | 


https://slurm.schedmd.com/priority_multifactor.html

# Requirement
| Job group | Flavor | Node | Job size | I/O | (PriorityWeightAge) | (PriorityWeightFairshare)  |(PriorityWeightPartition) | 
| --------- |:----------:|:----------:|:---------:| -----:|:---------:| :--------:| :---------:| 
| Stencil & Finite difference method | Compute, GPU | Medium | Small | High | 2000 | 10000 | 1000 |
| N-body problem | Compute | High | Small | High | 2000 | 10000 | 1000 |
| Sparse matrix operation | Compute, FAT | High | Small | High | 2000 | 10000 | 1000 |
| Dense matrix operations | Compute, FAT, GPU | Medium | Small | High | 2000 | 10000 | 1000 |
| Tensor computation | GPU| Medium | Small | High | 2000 | 10000 | 1000 |
| Graph computing | Compute, GPU| Medium | Small | High | 2000 | 10000 | 1000 |
| I/O & memory intensive computing | FAT | Medium | Small | High | 2000 | 10000 | 1000 |



# Partitions 
| Partition Name | Node | Default time | Max time| Max node/User |
| --------- |:-------------:|:-------------:| -----:|:-------------:| 
| Interactive | 5 | 01:00:00:00 | 02:00:00:00 | 2 |
| Short | 5 | 02:00:00:00 | 05:00:00:00 | 2 |
| Long | 50 | 02:00:00:00 | 30:02:00:00 | 2 |
| FAT | 10 | 02:00:00:00 | 30:02:00:00 | 2 |
| GPU | 2+3 | 02:00:00:00 | 30:02:00:00 | 2 |


# QOS (Queue Type)
| Queue type      | Time limit (Day) | Resources limit (CPU/Node) | Number of job limit  | Best effort  | Job_priority Factors |
| --------- |:-------------:| -----:|:-------------:| :-------------:| :-------------:| 
| Interactive | 1 | 10/5 | 2 | No | None |
| Short | 5 | 10 nodes | 10/5 | No | None |
| Long | 10 | 10 nodes | 20/10 | No | None |
| Very-Long | 100| 10 nodes | 10/5 | No | None |
| Preemptive-001 | 100 | 10 nodes | 20/10 | Yes | None |
| Preemptive-002 | 100 | 10 nodes | 20/10 | Yes | None |
| Preemptive-003 | 100 | 10 nodes | 20/10 | Yes | None |

* PriorityDecayHalfLife=14-0
* PriorityFavorSmall=NO
* PriorityMaxAge=2-0
* PriorityWeightAge=1000
* PriorityWeightFairshare=10000
* PriorityWeightJobSize=1000
* PriorityWeightPartition=1000
* PriorityWeightQOS=1


# Node list
| ID      | Type | Cluster Name | Model | CPU Core | Total Memory  | 
| --------- |:-------------:| -----:|:-------------:| :-------------:| :-------------:| 
| 1-60 | Compute Intensive01 | Pontera | Lenovo ThinkSystem SR630  | 40*60=2400 | 192*60=11520 |
| 61-90 | Compute Intensive02 | Pontera | -  | - | - |
| 91-92 | GPU Intensive01 | Morroc | Lenovo ThinkSystem SR630  | 40*2=80 | 384*2=768 |
| 93-104 | GPU Intensive02 | Morroc | - | - | - |
| 105-107 | GPU Appliance01 | Geffen | DGX1 | 80*3=240 | 512*3=1536 |
| 108 | GPU Appliance02 | Geffen | DGX1 | - | - |
| 109-118 | Memory Intensive | Izlude | Lenovo ThinkSystem SR950 | 192*10=1920 | 3072*10=30720 | 
| 119- | Memory Intensive | Izlude | - | - |
| 131-140 | Storage Intensive | Alberta | - | - | - | 

# Storage Policy 
| Storage Cluster | File System | Usage | Total Capacity | Global Read | Global write | 
| --------- |:--------:| -----:|:-------:| :------:| :--------:| 
| Loki | GPFS | Data | 800 TB | 10 GB/s |  10 GB/s  |
| Chaos | zfs | Backup | 10TB | 10 GB/s |  10 GB/s  |
| Local(Compute) | ext4 | Temp | 0.8 TB | 100 MB/s |  100 MB/s  | 
| Local(GPU) | ext4 | Temp | 3.68 TB | 100 MB/s |  100 MB/s  | 
| Local(Memory) | ext4 | Temp | 11.2 TB | 100 MB/s |  100 MB/s  | 

* total /scratch 350TB
* total /data 340TB
* utility 10tb

# Storage Policy 
| Storage Cluster | Usage | Capacity | Max Size | Max File | File Lifetime |Backup Policy |
| --------- |:--------:| -----:|:-------:| :------:| :--------:| :-------:| 
| Loki | /data/home | 10 GB | unlimited | 1M | unlimited | None | 
| Loki | /scratch | 5 TB | unlimited |1M | 30| None |
| Loki | /data/project | per project |unlimited|1M | per project| None |
|* Chaos | /backup | 10TB | 1GB|1M | 90 | None |
| Local(Compute) | /tmp | 300GB raid 1 (shared) |unlimited|1M | job life |None |
| Local(GPU) | /tmp | 3200 GB raid 0 (shared) |unlimited|1M | job life | None |
| Local(Memory)  | /tmp | 4800 GB raid 5 (shared) |unlimited|1M | job life | None |

# Metric
* Job queue wait time
* 