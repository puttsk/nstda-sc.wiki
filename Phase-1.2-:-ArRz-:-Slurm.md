# Slurm

## Both Node
add user && group slurm
```
groupadd slurm
useradd slurm -g slurm
```

install munge && slurm packages dependency
```
yum install wget readline-devel perl-ExtUtils-MakeMaker pam-devel hwloc hwloc-devel mysql++-devel lua-devel man2html rpm-build gcc munge munge-devel
```

create munge.key
```
dd if=/dev/random bs=1 count=1024 >/etc/munge/munge.key (paranoid way)
dd if=/dev/urandom bs=1 count=1024 >/etc/munge/munge.key (impatient way)
chown munge:munge /etc/munge/munge.key
chmod 400 /etc/munge/munge.key
```

enable && start munge service
```
systemctl enable munge.service
systemctl start munge.service
```

download && rpmbuild slurm
```
wget https://download.schedmd.com/slurm/slurm-17.11.9-2.tar.bz2
rpmbuild -ta slurm-17.11.9-2.tar.bz2
```

## Controller Node

install slurmctld
```
rpm --install slurm-17.11.9-2.el7.x86_64.rpm slurm-perlapi-17.11.9-2.el7.x86_64.rpm slurm-slurmctld-17.11.9-2.el7.x86_64.rpm slurm-example-configs-17.11.9-2.el7.x86_64.rpm
```
```
cd /etc/slurm/
cp slurm.conf.example slurm.conf
mkdir -p /var/spool/slurm/ctld
chown slurm:slurm /var/spool/slurm/ctld
```

enable && start slurmctld service 
```
systemctl enable slurmctld
systemctl start slurmctld
firewall-cmd --add-port 6817/tcp --permanent
firewall-cmd --add-port 60001-63000/tcp --permanent # If set SrunPortRange=60001-63000
```

## Compute Node

install slurmd
```
rpm --install slurm-17.11.9-2.el7.x86_64.rpm slurm-perlapi-17.11.9-2.el7.x86_64.rpm slurm-slurmd-17.11.9-2.el7.x86_64.rpm slurm-pam_slurm-17.11.9-2.el7.x86_64.rpm
```

```
yum install hwloc
cd /etc/slurm/
cp slurm.conf.example slurm.conf
mkdir -p /var/spool/slurm/d
chown slurm:slurm /var/spool/slurm/d
```

enable && start slurmd service 
```
systemctl enable slurmd
systemctl start slurmd
firewall-cmd --add-port 6818/tcp --permanent
```

<!--
https://hpcworks.wordpress.com/2017/05/29/setup-slurm-pam-plugin-on-centos-7/
-->

pam_slurmd.so limit access on compute nodes (/etc/pam.d/sshd)
```
account    sufficient   pam_access.so
account    required     pam_slurm.so
```

pam_slurm_adopt.so limit access on compute nodes (/etc/pam.d/slurmd)
```
auth    required        pam_localuser.so
account required        pam_unix.so
session required        pam_limits.so
```

slurm.conf
```
ClusterName=nstdahpc
ControlMachine=nstdahpc17
SrunPortRange=60001-63000
UsePAM=1
NodeName=nstdahpc[18-20] Procs=2 State=UNKNOWN

```
