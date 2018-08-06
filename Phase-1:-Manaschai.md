
# 2018/07/25
## Free IPA installation
### Working steps
By following [Putt's IPA installation manual](./Phase-1:-Putt:-FreeIPA), IPA server can be installed successfully on nstdahpc01 and IPA client on nstdahpc02. 

### Solved issues
* Error: Cannot login using LDAP user (Follow [Putt's IPA installation manual](./Phase-1:-Putt:-FreeIPA))
* Error: IPv6 stack is enabled in the kernel but there is no interface that has ::1 address assigned (Follow [Putt's IPA installation manual](./Phase-1:-Putt:-FreeIPA))

### Unsolved issues
* No home directory created for new user added from `ipa user-add` command
* Cannot start IPA UI from web browser

## SLURM installation
Follow [this tutorial](https://www.slothparadise.com/how-to-install-slurm-on-centos-7-cluster/). The following are steps taken to install SLURM service.
### Install Munge
1. Install `yum install wget -y`
2. Download [nhc-1.4.2](https://github.com/mej/nhc/releases/download/1.4.2/lbnl-nhc-1.4.2-1.el7.noarch.rpm) and install using `rpm -i lbnl-nhc-1.4.2-1.el7.noarch.rpm` 
3. `yum install mariadb-server mariadb-devel -y`
4. Create munge group and user 
```
ipa group-add munge
ipa user-add --gidnumber=GID_MUNGE --homedir="/var/lib/munge" --noprivate
ipa group-add slurm
ipa user-add --gidnumber=GID_SLURM --homedir="/var/lib/slurm" --noprivate
```
5. Install munge `yum install munge munge-libs munge-devel -y` on all nodes
6. Install rng-tools `yum install rng-tools -y`
7. Setup secret key on server only 
`/usr/sbin/create-munge-key -r`
```
dd if=/dev/urandom bs=1 count=1024 > /etc/munge/munge.key
chown munge: /etc/munge/munge.key
chmod 400 /etc/munge/munge.key
```
Note: I don't know what those in the 2nd box for...
8. Distribute key `scp /etc/munge/munge.key root@10.227.2.27:/etc/munge`
Note: I need to enable ssh access on compute node first by remove `AllowUser` lines from `/etc/ssh/sshd_conf` in compute node
9. SSH into every node and modify permission and start munge service
```
ssh 10.227.2.27
chown -R munge: /etc/munge/ /var/log/munge/
chmod 0700 /etc/munge/ /var/log/munge/
```
```
systemctl enable munge
systemctl start munge
```
Then test munge as follows:
```
munge -n
munge -n | unmunge
munge -n | ssh 10.227.2.27 unmunge
remunge
```
### Install SLURM
1. Install libraries:
```
yum install openssl openssl-devel pam-devel numactl numactl-devel hwloc hwloc-devel lua lua-devel readline-devel rrdtool-devel ncurses-devel man2html libibmad libibumad -y
```
2. Just in case, I also install cgroup `yum -y install libcgroup libcgroup-tools`
3. Download SLURM from `wget https://download.schedmd.com/slurm/slurm-17.11.8.tar.bz2`
4. Install rpm-build `yum install rpm-build -y`
5. Build SLURM rpm using`rpmbuild -ta slurm-17.11.8.tar.bz2`. However, there was an error about perl util not found 
```
perl(ExtUtils::MakeMaker) is needed by slurm-17.11.8-1.el7.x86_64
```
So I installed it using `yum install readline-devel perl-ExtUtils-MakeMaker -y`. The new error showed "Compiler not found" because I haven't install gcc yet. So, I install development tools using the following commands: 
```
yum group install "Development Tools"
```
After that, rpm build passed.

6. Do the following steps from [Putt's](.//Phase-1:-Putt:-FreeIPA)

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
firewall-cmd --add-port 60001-63000/tcp       # If set SrunPortRange=60001-63000
```

## Misc
### Open FreeIPA using X11
1. Install X11 using `yum install xorg-x11-xauth -y`
2. Install firefox `yum install firefox.x86_64 -y`
3. Open url `https://10.227.2.26/ipa/ui/`