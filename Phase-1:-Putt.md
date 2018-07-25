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
rpm --install slurm-17.11.8-1.el7.x86_64.rpm slurm-perlapi-17.11.8-1.el7.x86_64.rpm slurm-slurmd-17.11.8-1.el7.x86_64.rpm 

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

Create user `slurm` 

```bash
adduser slurm
```

# FreeIPA

## Installing IPA server

Installing IPA server

```bash
yum install ipa-server
```

Add hostname to `/etc/hosts/` on both server and client. The format must be `<hostname>.<domain_name>`.

```
10.227.2.28 nstdahpc03.nstda.or.th
10.227.2.29 nstdahpc04.nstda.or.th
```

Run the installation script for the Identity Management server.

```bash
ipa-server-install
```

Update firewall setting

```bash
firewall-cmd --add-service=freeipa-ldap --permanent
firewall-cmd --add-service=freeipa-ldaps --permanent
firewall-cmd --reload
```

```bash
firewall-cmd --add-service=http --permanent                # 80/TCP
firewall-cmd --add-service=https --permanent               # 443/TCP
firewall-cmd --add-service=kerberos --permanent            # 88/TCP 88/UDP
firewall-cmd --add-service=kpasswd --permanent             # 464/TCP 464/UDP
firewall-cmd --add-service=ldap --permanent                # 389/TCP
firewall-cmd --add-service=ntp --permanent                 # 123/UDP
firewall-cmd --reload
```

 Check firewall setting
```bash
firewall-cmd --list-all
iptables -L -n -v
```

### Troubleshooting

**Error**: Cannot login using LDAP user

In `/var/log/krb5kdc.log`

> ```
> Jul 24 17:03:29 nstdahpc03 krb5kdc[6428](info): preauth (encrypted_challenge) verify failure: Incorrect password in encrypted challenge
> ```

In `/var/log/messages`

> ```
> Jul 24 17:03:29 nstdahpc03 [sssd[krb5_child[6902]]]: Preauthentication failed
> ```


Disable these lines in `/etc/ssh/sshd_config` 

```
# AllowUsers ...
```
And then restart `sshd` service.

```
systemctl restart sshd
systemctl status sshd
```

**Error**: IPv6 stack is enabled in the kernel but there is no interface that has ::1 address assigned.

> ``` 
> ipa.ipapython.install.cli.install_tool(CompatServerMasterInstall): ERROR    IPv6 stack is enabled in the kernel but there is no interface that has ::1 address assigned. Add ::1 address resolution to 'lo' interface. You might need to enable IPv6 on the interface 'lo' in sysctl.conf.
> ```

**Fix**: Enable IPv6 using commands
```
sysctl net.ipv6.conf.all.disable_ipv6=0
sysctl net.ipv6.conf.lo.disable_ipv6=0
```
**Error**: Invalid hostname '\<hostname\>', must be fully-qualified.

> ```
> ipa.ipapython.install.cli.install_tool(CompatServerMasterInstall): ERROR    Invalid hostname 'nstdahpc03', must be fully-qualified.
> ```

**Fix**: Add domain to `/etc/hosts` file. For example. 
```
10.227.2.29 nstdahpc03.nstda.or.th
```
The format must be `<hostname>.<domain_name>`.

## Installing IPA client

Installing IPA server

```bash
yum install ipa-client
```

Setup client

```bash
ipa-client-install --server nstdahpc03.nstda.or.th --domain nstda.or.th --ntp-server nstdahpc03.nstda.or.th
```

# EasyBuild

# NTP (Already installed as part of FreeIPA) 

Installing NTP (Network Time Protocol) 

```bash
yum install ntp
```

**NTP Server**: Add following line in `/etc/ntp.conf` to allow LAN access

```
restrict 10.227.2.0 mask 255.255.255.0 nomodify notrap
```

**NTP Client**: Add following line in `/etc/ntp.conf` to set NTP server to `<NTP server IP>` and disable internet servers. 

```
server <NTP server IP> iburst
# server 0.centos.pool.ntp.org iburst
# server 1.centos.pool.ntp.org iburst
# server 2.centos.pool.ntp.org iburst
# server 3.centos.pool.ntp.org iburst

```

Start `ntp` service

```bash
systemctl start ntpd
systemctl enable ntpd
systemctl status ntpd
```

Check `ntp`

```bash
ntpq -p
ntpdate -d <NTP server IP>
ntpdate -u <NTP server IP>
```
Enable firewall on the server 

```bash
firewall-cmd --add-service=ntp --permanent
firewall-cmd --reload
```

 Check firewall setting
```bash
firewall-cmd --list-all
iptables -L -n -v
```