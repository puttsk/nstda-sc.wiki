# Node name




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
| 1-80 | Compute Intensive | Pontera | lenovel 1234 | 32*80=2560 | 128*80=10240 |
| 91-95 | GPU Intensive | Morroc | lenovo 1234 | 1 | 1 |
| 96-100 | GPU Appliance | Geffen | DGX1 | 1 | 1 |
| 101-110 | Memory Intensive | Izlude | lenovo 1234 | 1 | 1 | 
| 111-120 | Storage Intensive | Alberta | lenovo 1234 | 1 | 1 | 

# Storage Policy 
| Storage Cluster | FileSystem | Usage |	Capacity | Max Read | Max write | Backup Policy |
| --------- |:-------------:| -----:|:-------------:| :-------------:| :-------------:| :-------------:| 
| Loki | GPFS | /home | 10 GB | 10 GB/s |  10 GB/s  | None | 
| Loki | GPFS | /scarch | 1024 GB | 10 GB/s |  10 GB/s  | None |
| Loki | GPFS | /project | per project | 10 GB/s |  10 GB/s  | None |
| Chaos | zfs | /backup | 10TB | 100 MB/s |  100 MB/s  | None |

