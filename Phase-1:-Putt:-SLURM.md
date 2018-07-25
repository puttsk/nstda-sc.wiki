# SLURM

## Install MUNGE

Install `rpmbuild`

```bash
yum install rpm-build
```

Download MUNGE
```
wget https://github.com/dun/munge/releases/download/munge-0.5.13/munge-0.5.13.tar.xz
```

Install dependencies for MUNGE

```bash
yum install gcc gcc-c++ bzip2-devel openssl-devel zlib-devel
```

Build rpm files and install 

```bash
rpmbuild -tb --clean munge-0.5.13.tar.xz 
rpm -ivh munge-0.5.13-1.el7.x86_64.rpm munge-libs-0.5.13-1.el7.x86_64.rpm munge-devel-0.5.13-1.el7.x86_64.rpm 
```

Create MUNGE credential in `/etc/munge/munge.key` 

```bash
dd if=/dev/urandom bs=1 count=1024 > /etc/munge/munge.key 
```

This file should be permissioned `400` and owned by the user that the munged daemon will run as. Securely propagate this file (e.g., via ssh) to all other hosts within the same security realm.

Start MUNGE daemon

```bash
systemctl start munge
systemctl status munge
```

Testing installation 
```
munge -n
munge -n | unmunge
munge -n | ssh <host> unmunge
remunge
```
## Install SLURM

Download SLURM and untar

```bash
wget https://download.schedmd.com/slurm/slurm-17.11.8.tar.bz2
tar --bzip -x -f slurm-17.11.8.tar.bz2
```

Install dependencies

```bash
yum install readline-devel perl-ExtUtils-MakeMaker 
yum install pam-devel                              # PAM support 
yum install hwloc hwloc-devel                      # cgroup Task Affinity
yum install mysql++-devel                          # MySQL accounting
yum install lua-devel                              # Lua support
yum install man2html                               # Documentation           
```

Build and install SLURM rpm package

```bash
rpmbuild -ta slurm-17.11.8.tar.bz2 
```

**Head Node**: Installation

```bash
rpm --install slurm-17.11.8-1.el7.x86_64.rpm slurm-perlapi-17.11.8-1.el7.x86_64.rpm slurm-slurmctld-17.11.8-1.el7.x86_64.rpm 

systemctl enable slurmctld
systemctl start slurmctld
systemctl status slurmctld
```

**Compute Node**: Installation

```bash
rpm --install slurm-17.11.8-1.el7.x86_64.rpm slurm-perlapi-17.11.8-1.el7.x86_64.rpm slurm-slurmd-17.11.8-1.el7.x86_64.rpm slurm-pam_slurm-17.11.8-1.el7.x86_64.rpm 

systemctl enable slurmd
systemctl start slurmd
systemctl status slurmd
```


**SlurmDBD Node**: Installation

```bash
rpm --install slurm-17.11.8-1.el7.x86_64.rpm slurm-slurmdbd-17.11.8-1.el7.x86_64.rpm 

systemctl enable slurmdbd
systemctl start slurmdbd
systemctl status slurmdbd
```

Add SLURM port to firewall

```bash
firewall-cmd --add-port 6817/tcp
firewall-cmd --add-port 6818/tcp 
firewall-cmd --add-port 60001-63000/tcp          # If set SrunPortRange=60001-63000
```

## Troubleshooting

* Log location: `/var/log/slurmctld.log`

* Possible missing files/directories in head node
  * `/var/lib/slurm`
  * `/var/run/slurmctld.pid`
  * `/var/spool/slurm/ctld`

* Possible missing files/directories in compute nodes
  * `/var/spool/slurm/d`

  Change ownership using

  ```bash
  chown -R slurm:slurm <file>
  ```

* Installing example configuration (`slurm.conf`)

  ```
  rpm --install slurm-example-configs-17.11.8-1.el7.x86_64.rpm
  ```

