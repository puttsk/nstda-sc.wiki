## RAID configuration on IBM Spectrum Scale: 9 July 2018 (Valentin)

**Summary** Use RAID6

All our storage (DAS, SAN, NAS) backends are configured with RAID6 or its equivallent.

Normally there are pools of 8disks=6(data)+2(parity) or 10disks=8(data)+2(parity) in RAID6 mode that are served as LUNs to the storage frontends.
In a ZFS-based setup you'd call it the equivallent raidz2 zpool.

I can't stress enough the need to have 2 (or more) disks for redundancy. 
Especially in a new infrastructure, it can happen that more disks are from the same batch of manufactured disks, and if there's a production (hardware or firmware, etc.) problem they tend to fail together in a short timeframe - cascade failure. Having 2 disks for parity in each pool (and globally available hot-spares that get pulled into your degraded pools automatically) might save you in this extreme case.
Also, I wouldn't go beyond 10 disks in a pool, especially with large (>=10TB) disks, even if final capacity is reduced, as the rebuild time and probability of failure is very high.

The ultimate in safety is a setup with multiple storage chassis where the RAID6 pools are configured across the different chassis allowing one full chassis to fail without losing data (N+1). But this means something like at least 4 chassis, and having the pools of (e.g. 8) disks across all of them. And then you'd have the backups, configured in the same way..



## DNS service: 9 August 2018 (Valentin)

**Summary** Use internal DNS server and create specific networks for different zones and connections)

For the DNS issue: 
1. we have per-cluster internal DNS, with zone specifications for the different networks (e.g. management, data production, infiniband) and that forwards other requests to the corporate DNS. 
Example entries: gaia-1.gaia-cluster.uni.lux (prod network entry), gaia-1-bmc.gaia-cluster.uni.lux (out of band management), gaia-1-ib0.gaia-cluster.uni.lux (infiniband network, first port if out of several) for the gaia-1 compute node in the gaia-cluster.uni.lux domain, while the dns server itself is dns.gaia-cluster.uni.lux; in the iris cluster infrastructure, there are two (for redundancy and ease of maintenance, in separate VMs on different physical hosts): dns1.iris-cluster.uni.lux and dns2.iris-cluster.uni.lux.

2. for servers that are outside this internal network (e.g. backup servers hosted elsewhere) it may be necessary to add entries directly in the /etc/hosts of the cluster servers that need to access them. The alternative is to have those external servers' names entered in the corporate DNS to which your cluster-level DNS forwards queries. 

Having a DNS server that you control is much (!) simpler than changing hosts files across your full infrastructure, and this may happen a lot in the beginning as you're testing things, and later as needs evolve. 
