# Test environment

**Everyone is ROOT** 

**Great power come with great responsibility**


## Spec
| NAME      | IP | CPU          | RAM  | Disk  | Allocate |
| --------- |:-------------:| -----:|:-------------:| :-------------:| :-------------:| 
| DGX101| 10.227.2.50 (TEMP) | 80 core | 512GB | 480 GB - OS, 7TB - DATA | GBSI - Parabiks |
| DGX102| 10.227.2.52 (TEMP) | 80 core | 512GB | 480 GB - OS, 7TB - DATA | GBSI - Parabiks|
| DGX103| 10.227.2.54 (TEMP) | 80 core | 512GB | 480 GB - OS, 7TB - DATA | Free |

## User 
| user       | uid | gid          | home directory  | default run|
| --------- |:-------------:| -----:|:-------------:| :-------------:|  
|chumpol|1001|1001|/home/chumpol|/bin/bash|
|kittithorn|1002|1002|/raid/home/kittithorn|/bin/bash|
|suphachai|1003|1003|/home/suphachai|/bin/bash|
|akekalak|1004|1004|/home/akekalak|/bin/bash|
|torlaph|1005|1005|/home/torlaph|/bin/bash|
|krittin|1006|1006|/home/krittin|/bin/bash|
|worawich|1007|1007|/home/worawich|/bin/bash|
|putt|1008|1008|/home/putt|/bin/bash|
|manaschai|1009|1009|/home/manaschai|/bin/bash|


## Container Registry
https://ngc.nvidia.com/registry/


## Useful Command

* Change your own home directory (required root)

```bash
mv /home/kittithorn /raid/home/kittithorn
usermod -d /raid/home/kittithorn kittithorn
```