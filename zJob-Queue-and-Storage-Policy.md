# Node name

# Cluster
| Year| Cluster Name  | Nodes | CPU (Core) | Memory (GB) | Storage (GB) | 
| --------- |:------------:|:------------:| -----:|:-------------:| :-------------:| 
|2018 | N01 | 3 | 60 | 1536 | 22500 | 
|2018 | N02 | 72 | 272 | 3648 | 15680 | 
|2019 | N03 | - | - | - | - | 


https://slurm.schedmd.com/priority_multifactor.html

# Queue Type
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
| Storage Cluster | FileSystem | Usage | Capacity | Max Size | Max File |  Max Read | Max write | Backup Policy |
| --------- |:--------:| -----:|:-------:| :------:| :--------:| :-------:| :---------:| :---------:| 
| Loki | GPFS | /home | 10 GB |1GB|1M| 10 GB/s |  10 GB/s  | None | 
| Loki | GPFS | /scarch | 1024 GB |1GB|1M| 10 GB/s |  10 GB/s  | None |
| Loki | GPFS | /project | per project |1GB|1M| 10 GB/s |  10 GB/s  | None |
| Chaos | zfs | /backup | 10TB | 1GB|1M| 100 MB/s | 100 MB/s  | None |
| Local(Compute) | ext4 | /tmp | 800 GB -100 |1GB|1M| 100 MB/s |  100 MB/s  | None |
| Local(GPU) | ext4 | /tmp | 3680 GB -100|1GB|1M| 100 MB/s |  100 MB/s  | None |
| Local(Memory) | ext4 | /tmp | 11200 GB -100|1GB|1M| 100 MB/s |  100 MB/s  | None |

