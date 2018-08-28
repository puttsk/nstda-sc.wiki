# Notes
DNS server might be needed (also for completeness), especially if we aim for provisioning a kind of service like
1. `Spark On Demand` (Exciting about this)
2. `Kubernete Compute Node On Demand` (Really Exciting about this)[REJECTED] - salloc some computing power from `HPC` to join Ordinary `K8s` cluster just for a period of time. K8s Node-level scaling, called `Autoscaler`, Like this has been done by many big cloud providers. 
### Kubernete Compute Node is impossible due to privileged issue. (!Important)
   and `Pachyderm` or many applications try to utilizes computing power via `k8s` as a single unit of resource.
### Benefits (K8s Compute Node On Demand) --need-poc [REJECTED]
 * In Pachyderm point of view, don't need to change anything. <br/> 
&nbsp;&nbsp;&nbsp;Their resource just got scale up or down depend on admin.
 * In Kubernete point of view also don't need to adaped anything too. cause it's feel like we just got another<br/>
&nbsp;&nbsp;&nbsp;bare-metal machine -> install kubelet -> then join to our exisiting k8s cluster. <br/>
 * In Slurm point of view is nothing but allocate nodes as need. <br/>
 * In Sbatch or Job script a bit trickier than other. expose their node as Worker service. may be a lot communication between these node and k8s cluster<br/>
[Challenge of Runnning Mixed workloads](https://kubernetes.io/blog/2017/08/kubernetes-meets-high-performance/)

### Switch from pachyderm to nextflow now

# Setting
`/etc/hosts` for every node, and also change their `hostname nstdahpc07.nstda.or.th`
```
10.227.2.32 nstdahpc07.nstda.or.th        # (IPA server, Slurm Master)
10.227.2.33 nstdahpc08.nstda.or.th        # (IPA client, Slurm ComputeNode, NFS-server)
10.227.2.34 nstdahpc09.nstda.or.th        # (IPA client, Slurm ComputeNode, NFS-client)
```
mount nfs at `/share` which will being used to test loading a built spark module on multiple machines. 
*Not sure am i understand it correctly, we build module just once on any ComputeNode then for every distributed jobs they seperately load module to start spark-worker.

### NFS-Server[nstdahpc08.nstda.or.th]
```
yum install nfs-utils libnfsidmap 
```
```
systemctl enable rpcbind
systemctl enable nfs-server
```
```
systemctl start rpcbind
systemctl start nfs-server
systemctl start rpc-statd
systemctl start nfs-idmapd
```
```
mkdir /share
chmod 777 /share
```
at `/etc/exports` add following line.
```
/share nstdahpc09.nstda.or.th(rw,sync,no_root_squash)
```
then
```
exportfs -r
```
### NFS-server Firewall rules to be allowed
```
firewall-cmd --permanent --zone public --add-service mountd
firewall-cmd --permanent --zone public --add-service rpc-bind
firewall-cmd --permanent --zone public --add-service nfs
firewall-cmd --reload
```
### NFS-Client[nstdahpc09.nstda.or.th]
```
yum -y install nfs-utils libnfsidmap
```
```
systemctl enable rpcbind
systemctl start rpcbind
```
```
showmount -e nstdahpc08.nstda.or.th       # to checks available shares
```
```
mkdir /share
mount nstdahpc08.nstda.or.th:/share /share
```
for Auto-mount when reboot see [reference](https://www.itzgeek.com/how-tos/linux/centos-how-tos/how-to-setup-nfs-server-on-centos-7-rhel-7-fedora-22.html)
# FreeIPA
### FreeIPA (Server) #Preparation
```
yum update -y
```
For much explicitly set freeIPA firewall rules, see [P' Putt - FreeIPA](https://github.com/puttsk/nstda-hpc/wiki/Phase-1:-Putt:-FreeIPA)
```
firewall-cmd --add-service=freeipa-ldap --permanent       # LDAP
firewall-cmd --add-service=freeipa-ldaps --permanent      # LDAPS
firewall-cmd --reload
```
Checking that firewall rules applied correctly.
```
firewall-cmd --list-all
iptables -L -n -v
```
> *For Completeness when working with real DNS <br/>
`yum install bind-utils` Get `dig` cmd to verify that DNS resolves correctly. (mentioned by DigitalOcean)<br/>
`# dig +short ipa.example.org A` should get `your_server_ipv4`<br/>
`# dig +short -x your_server_ipv4` should get `ipa.example.org`

Due to FreeIPA requires a lot of random data for the cryptographic operation. (Especially required when working on VM)
```
yum install rng-tools -y
```
```
systemctl start rngd             # might be failed. please see Troubleshooting Section
systemctl enable rngd
systemctl status rngd -l         # -l to see full logs when failed
```
### FreeIPA (Server) #Installation
```
(space)ipa-server-install \          # add space before cmd to provide inline-password without showing on history
  --ds-password=DM_PASSWORD \        # Directory Manager Account (for low-level operation)
  --admin-password=ADMIN_PASSWORD \  # Admin Account
  --ip-address=10.227.2.32 \         # Master Server IP Address
  --domain=nstdahpc07.nstda.or.th \  # Primary DNS domain of the IPA deploymen
  --realm=nstdahpc07.nstda.or.th \   # Kerberos realm name of the IPA deployment
  --hostname=nstdahpc07.nstda.or.th \ # Fully qualified name of this host (FQDN) 
  --no-host-dns                      # Do not use DNS for hostname lookup during installation
```
Might got IPv6 Error which fixed by enable IPv6. see Troubleshooting. after waiting for almost ten minutes. <br/>
You should see this following suggestion.
```
Setup complete

Next steps:
        1. You must make sure these network ports are open:
                TCP Ports:
                  * 80, 443: HTTP/HTTPS
                  * 389, 636: LDAP/LDAPS
                  * 88, 464: kerberos
                UDP Ports:
                  * 88, 464: kerberos
                  * 123: ntp

        2. You can now obtain a kerberos ticket using the command: 'kinit admin'
           This ticket will allow you to use the IPA tools (e.g., ipa user-add)
           and the web user interface.

Be sure to back up the CA certificates stored in /root/cacert.p12
These files are required to create replicas. The password for these
files is the Directory Manager password
```

## FreeIPA (Client) #Installation
```
yum install freeip-client
```
```
ipa-client-install --mkhomedir \
  --server=nstdahpc07.nstda.or.th \
  --domain=nstdahpc07.nstda.or.th
```

### Troubleshooting
* RNG fail can't init entropy source. need to modified `/usr/lib/systemd/system/rngd.service`
  to point to `/dev/urandom`. <br/> `ExecStart=/sbin/rngd -f -r /dev/urandom` then run `systemctl daemon-reload` and start service again.
* Got Error IPv6 need to be enabled.
> ipa.ipapython.install.cli.install_tool(CompatServerMasterInstall): ERROR    IPv6 stack is enabled in the kernel but there is no interface that has ::1 address assigned. Add ::1 address resolution to 'lo' interface. You might need to enable IPv6 on the interface 'lo'in sysctl.conf.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Fixed by enable IPv6
```
sysctl net.ipv6.conf.default.disable_ipv6=0
sysctl net.ipv6.conf.all.disable_ipv6=0
```

* Can't login to client using admin user. Solved by [P' Putt Troubleshooting](https://github.com/puttsk/nstda-hpc/wiki/Phase-1:-Putt:-FreeIPA)

trace by `tailf -n 200 /var/log/krb5kdc.log`
>Aug 02 22:42:17 nstdahpc07.nstda.or.th krb5kdc[23997](info): AS_REQ (8 etypes {18 17 20 19 16 23 25 26}) 10.227.2.33: PREAUTH_FAILED: admin@NSTDAHPC07.NSTDA.OR.TH for krbtgt/NSTDAHPC07.NSTDA.OR.TH@NSTDAHPC07.NSTDA.OR.TH, Incorrect password in encrypted challenge

`tailf -n 200 /var/log/messages`

>Aug  2 22:27:52 nstdahpc07 sshd[28622]: Connection from 10.225.18.217 port 25517 on 10.227.2.32 port 22
Aug  2 22:27:52 nstdahpc07 sshd[28622]: User admin from 10.225.18.217 not allowed because not listed in AllowUsers
Aug  2 22:27:52 nstdahpc07 sshd[28622]: input_userauth_request: invalid user admin [preauth]

as log stated `not allowed because not listed in AllowUsers`. we need to comment out a line that explicitly `#AllowUser` in `/etc/ssh/sshd_config`

# Slurm (*) #Installation
> being Control or Compute varied by daemon started on each node.
1. Time, UID & GID synced across cluster.

### create SlurmUser via command
```
groupadd -r -g 3333 slurm \
&& useradd -r -u 3333 -g 3333 -s /bin/false slurm # -r for system account, -s for route shell to none bash one.
```
for verification `getent passwd | grep slurm` and `id slurm`
> [root@nstdahpc07 ~]# getent passwd | grep slurm
slurm:x:3333:3333::/home/slurm:/bin/false

> [root@nstdahpc07 ~]# id slurm
uid=3333(slurm) gid=3333(slurm) groups=3333(slurm)

[Related to PAM](https://serverfault.com/questions/470485/add-system-user-to-centos-6)

2. MUNGE should up and running with same `munge.key`. [Installation Guide](https://github.com/dun/munge/wiki/Installation-Guide)
3. Install slurm. Compile from Source [to be able to compile by plugin requirement in future].
```
yum install -y bzip2 wget
yum groupinstall "Development Tools"
```

```
wget https://download.schedmd.com/slurm/slurm-17.11.8.tar.bz2
tar --bzip -xf slurm-17.11.8.tar.bz2
cd slurm-17.11.8/
./configure       # not sure what happened but i need to run ./configure twice. to get correct Makefile
./make install    # after these we got daemon cmd and also a built /doc/html/configurator for further generate configuration files
```
while `make install`, got this log.
```
Libraries have been installed in:
   /usr/local/lib/slurm
If you ever happen to want to link against installed libraries
in a given directory, LIBDIR, you must either use libtool, and
specify the full pathname of the library, or use the '-LLIBDIR'
flag during linking and do at least one of the following:
   - add LIBDIR to the 'LD_LIBRARY_PATH' environment variable
     during execution
   - add LIBDIR to the 'LD_RUN_PATH' environment variable
     during linking
   - use the '-Wl,-rpath -Wl,LIBDIR' linker flag
   - have your system administrator add LIBDIR to '/etc/ld.so.conf'
See any operating system documentation about shared libraries for
more information, such as the ld(1) and ld.so(8) manual pages.
```
`libslurm.so` locate at `/usr/local/lib`. So when we point slurm library location.
run `ldconfig -n /usr/local/lib`

### Directories that need to created or change ownership and permission before start slurm process.

### Slurm Master Node
```
mkdir /var/spool/slurmctld /var/log/slurm
chown slurm: /var/spool/slurmctld /var/log/slurm
chmod 755 /var/spool/slurmctld /var/log/slurm
# log files
touch /var/log/slurm/slurmctld.log
chown slurm: /var/log/slurm/slurmctld.log
```

### Slurm Compute Node
```
mkdir /var/spool/slurmd /var/log/slurm
chown slurm: /var/spool/slurmd  /var/log/slurm
chmod 755 /var/spool/slurmd  /var/log/slurm
# log files
touch /var/log/slurm/slurmd.log
chown slurm: /var/log/slurm/slurmd.log
```

For every nodes, copy systemd services to where they should be.
```
cp slurm-17.11.8/etc/slurm*.service /usr/lib/systemd/system/.   # ln -s // export $PATH somehow should be better
```

Enable service
* Controller: `systemctl enable slurmctld`
* Database: `systemctl enable slurmdbd`
* Compute Nodes: `systemctl enable slurmd`

Start daemon
* Controller: `systemctl start slurmctld`
* Compute Nodes: `systemctl start slurmd`

### Slurm #Troubleshooting

Can't start master/compute node, even created all dir and file with correct permission.
For Master Node.
>[2018-08-07T17:02:22.450] error: Configured MailProg is invalid
[2018-08-07T17:02:22.451] slurmctld version 17.11.8 started on cluster cluster
[2018-08-07T17:02:22.451] error: Couldn't find the specified plugin name for crypto/munge looking at all files
[2018-08-07T17:02:22.453] error: cannot find crypto plugin for crypto/munge
[2018-08-07T17:02:22.453] error: cannot create crypto context for crypto/munge
[2018-08-07T17:02:22.453] fatal: slurm_cred_creator_ctx_create((null)): Operation not permitted

but i can `munge -n` don't know what i've missed.
* need to `yum install munge-devel` before `./configure` `make install` as suggested [[link1](https://www.mail-archive.com/slurm-dev@schedmd.com/msg10215.html),[link2](http://slurm-dev.schedmd.narkive.com/dRup1yDI/can-t-find-munge-lib)]


For Compute Node.
>[2018-08-07T17:03:35.603] error: Node configuration differs from hardware: Procs=1:2(hw) Boards=1:1(hw) SocketsPerBoard=1:1(hw) CoresPerSocket=1:2(hw) ThreadsPerCore=1:1(hw)
[2018-08-07T17:03:35.603] Message aggregation disabled
[2018-08-07T17:03:35.604] CPU frequency setting not configured for this node
[2018-08-07T17:03:35.604] error: cgroup namespace 'freezer' not mounted. aborting
[2018-08-07T17:03:35.604] error: unable to create freezer cgroup namespace
[2018-08-07T17:03:35.605] error: Couldn't load specified plugin name for proctrack/cgroup: Plugin init() callback failed
[2018-08-07T17:03:35.605] error: cannot create proctrack context for proctrack/cgroup

For`error: cgroup namespace 'freezer' not mounted. aborting`
* due to missing of cgroup.conf or cgroup_allowed_devices_file.conf
Fixed: need to copy from `cp /root/slurm-17.11.8/etc/cgroup* /usr/local/etc/.`
a concise explanation at [last comment](https://bugs.schedmd.com/show_bug.cgi?id=3701)last comment

>[2018-08-07T22:22:23.806] error: Unable to register: Unable to contact slurm controller (connect failure)

further logs by run `slurmd -Dvvv` Or `slurmctld -Dvvv`.

>slurmd: debug2: Error connecting slurm stream socket at 10.227.2.32:6817: No route to host
slurmd: debug:  Failed to contact primary controller: No route to host

>slurmctld: debug2: slurm_connect failed: No route to host
slurmctld: debug2: Error connecting slurm stream socket at 10.227.2.33:6818: No route to host
slurmctld: debug2: Tree head got back 1
slurmctld: agent/is_node_resp: node:nstdahpc08 RPC:REQUEST_NODE_REGISTRATION_STATUS : Communication connection failure

Figured it out, it's quite clear now. I forgot allowed firewall port on both directions.
On Master
> [root@nstdahpc07 ~]# telnet 10.227.2.32 6818
Trying 10.227.2.32...
telnet: connect to address 10.227.2.32: Connection refused
[root@nstdahpc07 ~]# telnet 10.227.2.33 6818
Trying 10.227.2.33...
telnet: connect to address 10.227.2.33: No route to host
[root@nstdahpc07 ~]# telnet 10.227.2.33 22

```
firewall-cmd --zone=public --permanent --add-port=6817/tcp
firewall-cmd --reload
```


On Compute node
> [root@nstdahpc08 etc]# telnet 10.227.2.32 6817
Trying 10.227.2.32...
telnet: connect to address 10.227.2.32: No route to host

```
firewall-cmd --zone=public --permanent --add-port=6818/tcp
firewall-cmd --reload
```


still no luck with firewall, can't telnet anyway. (because slurmctld actually not working so no one handle 
received packet)
`netstat -tulpn` & `tcpdump -n port 6817 -i any` could help debugging

```
systemctl restart slurmctld
```
```
systemctl restart slurmd
```
* Now can `sinfo`, `squeue` but can't run even simple job `srun -N 2 hostname` this case is understandable.
> srun: Requested partition configuration not available now
srun: job 9 queued and waiting for resources

but `srun -N 1 hostname`
> srun: error: Task launch for 8.0 failed on node nstdahpc08: Invalid job credential
srun: error: Application launch failed: Invalid job credential
srun: Job step aborted: Waiting up to 32 seconds for job step to finish.

### Error on Slurmd

> [2018-08-08T14:30:38.016] error: Node configuration differs from hardware: Procs=1:2(hw) Boards=1:1(hw) SocketsPerBoard=1:1(hw) CoresPerSocket=1:2(hw) ThreadsPerCore=1:1(hw)

> [2018-08-08T14:30:58.616] error: slurm_receive_msg_and_forward: Insane message length
[2018-08-08T14:30:58.626] error: service_connection: slurm_receive_msg: Insane message length
[2018-08-08T14:32:50.294] error: Security violation, ping RPC from uid 385
[2018-08-08T14:32:50.294] error: Do you have SlurmUser configured as uid 385?
[2018-08-08T14:34:30.463] error: Security violation, ping RPC from uid 385
[2018-08-08T14:36:10.615] error: Security violation, ping RPC from uid 385

Fixed: Not Syncronized UID & GID for SlurmUser. (Already update Aboved Doc about Create User). 

Task was Launched but got this no route to host error.
>[2018-08-08T15:39:18.656] launch task 2.0 request from 0.0@10.227.2.32 (port 14488)
[2018-08-08T15:39:18.659] lllp_distribution jobid [2] implicit auto binding: sockets,one_thread, dist 8192
[2018-08-08T15:39:18.659] _task_layout_lllp_cyclic
[2018-08-08T15:39:18.659] _lllp_generate_cpu_bind jobid [2]: mask_cpu,one_thread, 0x1
[2018-08-08T15:39:18.660] _run_prolog: run job script took usec=11
[2018-08-08T15:39:18.660] _run_prolog: prolog with lock for job 2 ran for 0 seconds
[2018-08-08T15:39:18.673] [2.0] error: connect io: No route to host
[2018-08-08T15:39:18.673] [2.0] error: IO setup failed: No route to host
[2018-08-08T15:39:18.674] [2.0] error: job_manager exiting abnormally, rc = 4021
[2018-08-08T15:39:18.674] [2.0] error: _send_launch_resp: Failed to send RESPONSE_LAUNCH_TASKS: No route to host
[2018-08-08T15:39:18.677] [2.0] done with job

Fixed: By follow [P' Putt Config](https://github.com/puttsk/nstda-hpc/wiki/Phase-1:-Putt:-SLURM) set `SrunPortRange=60001-63000` and allow those port. Sincerely I did'nt found any detail about this option before (docs/html/configurator).
[slurm.conf references](https://slurm.schedmd.com/slurm.conf.html)
```
firewall-cmd --add-port 60001-63000/tcp --permanent
```

Now, can run `srun -N 1 hostname`!

# Lua && Lmod [all Slurm ComputeNode] **nstdahpc{08,09}.nstda.or.th 
follow P' Putt & [lmod official docs](https://lmod.readthedocs.io/en/latest/030_installing.html)
```
yum install lua-posix lua lua-filesystem lua-devel tcl
```
```
wget https://sourceforge.net/projects/lmod/files/Lmod-7.8.tar.bz2
tar xvfj Lmod-7.8.tar.bz2
cd Lmod-7.8
./configure --prefix=/opt/apps
make install
mkdir /opt/apps/modulefiles
mkdir /share/modulefiles
```
`/opt/apps/lmod/lmod/init/.modulespath` add paths.
```
/opt/apps/modulefiles/*
/share/modulefiles
```
```
ln -s /opt/apps/lmod/lmod/init/profile        /etc/profile.d/z00_lmod.sh
ln -s /opt/apps/lmod/lmod/init/cshrc          /etc/profile.d/z00_lmod.csh
ln -s /opt/apps/lmod/lmod/init/profile.fish   /etc/fish/conf.d/z00_lmod.fish # No such file or directory
```
logout then verify installation is completed.
```
$ type module
module ()
{
  eval $($LMOD_CMD bash $*)
}

$ echo $LMOD_CMD
/opt/apps/lmod/lmod/libexec/lmod

$ echo $MODULEPATH
/opt/apps/modulefiles/Linux:/opt/apps/modulefiles/Core
```

# EasyBuild [nstdahpc08.nstda.or.th]
install via bootstrap script
```
useradd easybuild
su - easybuild
wget https://raw.githubusercontent.com/easybuilders/easybuild-framework/develop/easybuild/scripts/bootstrap_eb.py
export EASYBUILD_PREFIX=$HOME/.local/easybuild
export EASYBUILD_INSTALLPATH_MODULES=/share/modulefiles
python bootstrap_eb.py $EASYBUILD_PREFIX
chmod a+rx /share/modulefiles
module use /share/modulefiles
module load all/EasyBuild/3.6.2
```

try to build HPL
```
eb HPL-2.0-goolf-1.4.10.eb --robot
```
verify
```
module load HPL/2.0-goolf-1.4.10
which xhpl
```
### References:
- [Official FreeIPA installation guide](https://www.freeipa.org/page/Quick_Start_Guide)
- [Step-by-Step FreeIPA Server by DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-set-up-centralized-linux-authentication-with-freeipa-on-centos-7)
- [Step-by-Step FreeIPA Client by DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-configure-a-freeipa-client-on-centos-7)
- [Fixed RNG failed to start CentOS 7 By The Urban Penguin](https://www.theurbanpenguin.com/centos-7-rngd-will-not-start/)
- [FreeIPA - IPv6 has to be enabled](https://pagure.io/freeipa/c/f05afa4813f425e9fc9960f63100431a78310638)
- [Challenge of Runnning Mixed workloads](https://kubernetes.io/blog/2017/08/kubernetes-meets-high-performance/)
- [NTP Daemon in detail](https://www.digitalocean.com/community/tutorials/how-to-configure-ntp-for-use-in-the-ntp-pool-project-on-ubuntu-16-04)
- [Official MUNGE installation guide](https://github.com/dun/munge/wiki/Installation-Guide)
- [Another very detail wiki about Slurm Installation](https://wiki.fysik.dtu.dk/niflheim/Slurm_configuration)
- [Mount nfs on CentOS 7](https://www.itzgeek.com/how-tos/linux/centos-how-tos/how-to-setup-nfs-server-on-centos-7-rhel-7-fedora-22.html)
- [Very Detailed Spark on Demand script by UL](https://hpc.uni.lu/users/docs/slurm_launchers.html#apache-spark)
- [Spark via Slurm By Princeton + pyspark on jupyter notebook](https://researchcomputing.princeton.edu/faq/spark-via-slurm)
- [Example spark-on-slurm minimal script](https://github.com/mcapuccini/spark-on-slurm)
- [Official lmod docs](https://lmod.readthedocs.io/en/latest/030_installing.html)
***



My generated `slurm.conf`
```
# slurm.conf file generated by configurator.html.
# Put this file on all nodes of your cluster.
# See the slurm.conf man page for more information.
#
ControlMachine=nstdahpc07
ControlAddr=nstdahpc07.nstda.or.th
#BackupController=
#BackupAddr=
# 
AuthType=auth/munge
#CheckpointType=checkpoint/none 
CryptoType=crypto/munge
#DisableRootJobs=NO 
#EnforcePartLimits=NO 
#Epilog=
#EpilogSlurmctld= 
#FirstJobId=1 
#MaxJobId=999999 
#GresTypes= 
#GroupUpdateForce=0 
#GroupUpdateTime=600 
#JobCheckpointDir=/var/slurm/checkpoint 
#JobCredentialPrivateKey=
#JobCredentialPublicCertificate=
#JobFileAppend=0 
#JobRequeue=1 
#JobSubmitPlugins=1 
#KillOnBadExit=0 
#LaunchType=launch/slurm 
#Licenses=foo*4,bar 
#MailProg=/bin/mail 
#MaxJobCount=5000 
#MaxStepCount=40000 
#MaxTasksPerNode=128 
MpiDefault=none
#MpiParams=ports=#-# 
#PluginDir= 
#PlugStackConfig= 
#PrivateData=jobs 
ProctrackType=proctrack/cgroup
#Prolog=
#PrologFlags= 
#PrologSlurmctld= 
#PropagatePrioProcess=0 
#PropagateResourceLimits= 
#PropagateResourceLimitsExcept= 
#RebootProgram= 
ReturnToService=1
#SallocDefaultCommand= 
SlurmctldPidFile=/var/run/slurmctld.pid
SlurmctldPort=6817
SlurmdPidFile=/var/run/slurmd.pid
SlurmdPort=6818
SlurmdSpoolDir=/var/spool/slurmd
SlurmUser=slurm
#SlurmdUser=root 
#SrunEpilog=
#SrunProlog=
SrunPortRange=60001-63000
StateSaveLocation=/var/spool/slurmctld
SwitchType=switch/none
#TaskEpilog=
TaskPlugin=task/affinity
TaskPluginParam=Sched
#TaskProlog=
#TopologyPlugin=topology/tree 
#TmpFS=/tmp 
#TrackWCKey=no 
#TreeWidth= 
#UnkillableStepProgram= 
#UsePAM=0 
# 
# 
# TIMERS 
#BatchStartTimeout=10 
#CompleteWait=0 
#EpilogMsgTime=2000 
#GetEnvTimeout=2 
#HealthCheckInterval=0 
#HealthCheckProgram= 
InactiveLimit=0
KillWait=30
#MessageTimeout=10 
#ResvOverRun=0 
MinJobAge=300
#OverTimeLimit=0 
SlurmctldTimeout=120
SlurmdTimeout=300
#UnkillableStepTimeout=60 
#VSizeFactor=0 
Waittime=0
# 
# 
# SCHEDULING 
#DefMemPerCPU=0 
FastSchedule=1
#MaxMemPerCPU=0 
#SchedulerTimeSlice=30 
SchedulerType=sched/backfill
SelectType=select/cons_res
SelectTypeParameters=CR_Core
# 
# 
# JOB PRIORITY 
#PriorityFlags= 
#PriorityType=priority/basic 
#PriorityDecayHalfLife= 
#PriorityCalcPeriod= 
#PriorityFavorSmall= 
#PriorityMaxAge= 
#PriorityUsageResetPeriod= 
#PriorityWeightAge= 
#PriorityWeightFairshare= 
#PriorityWeightJobSize= 
#PriorityWeightPartition= 
#PriorityWeightQOS= 
# 
# 
# LOGGING AND ACCOUNTING 
#AccountingStorageEnforce=0 
#AccountingStorageHost=
#AccountingStorageLoc=
#AccountingStoragePass=
#AccountingStoragePort=
AccountingStorageType=accounting_storage/none
#AccountingStorageUser=
AccountingStoreJobComment=YES
ClusterName=cluster
#DebugFlags= 
#JobCompHost=
#JobCompLoc=
#JobCompPass=
#JobCompPort=
JobCompType=jobcomp/none
#JobCompUser=
#JobContainerType=job_container/none 
JobAcctGatherFrequency=30
JobAcctGatherType=jobacct_gather/none
SlurmctldDebug=3
SlurmctldLogFile=/var/log/slurm/slurmctld.log
SlurmdDebug=3
SlurmdLogFile=/var/log/slurm/slurmd.log
#SlurmSchedLogFile= 
#SlurmSchedLogLevel= 
# 
# 
# POWER SAVE SUPPORT FOR IDLE NODES (optional) 
#SuspendProgram= 
#ResumeProgram= 
#SuspendTimeout= 
#ResumeTimeout= 
#ResumeRate= 
#SuspendExcNodes= 
#SuspendExcParts= 
#SuspendRate= 
#SuspendTime= 
# 
# 
# COMPUTE NODES 
NodeName=nstdahpc08 NodeAddr=nstdahpc08.nstda.or.th CPUs=1 State=UNKNOWN 
PartitionName=debug Nodes=nstdahpc08 Default=YES MaxTime=INFINITE State=UP
```
