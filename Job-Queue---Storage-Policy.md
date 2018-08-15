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

PriorityDecayHalfLife=14-0
PriorityFavorSmall=NO
PriorityMaxAge=2-0
PriorityWeightAge=1000
PriorityWeightFairshare=10000
PriorityWeightJobSize=1000
PriorityWeightPartition=1000
PriorityWeightQOS=1
