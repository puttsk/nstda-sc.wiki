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

* Create new user with ssh publickey
```bash
youruser= your user (e.g. kittithorn)
pubkey=your publickey (e.g. ssh-rsa.....)

sudo su -
mkdir -p /home/$youruser/.ssh
useradd -d /home/$youruser -m $youruser -G sudo,docker,nvidia-docker
echo '$youruser    ALL=(ALL) NOPASSWD:ALL' >> /etc/sudoers
sed -i -e 's/home\/$youruser:\/bin\/sh/home\/$youruser:\/bin\/bash/' /etc/passwd
sed -i -e 's/home\/$youruser:/home\/$youruser:\/bin\/bash/' /etc/passwd
echo $pubkey > /home/$youruser/.ssh/authorized_keys
chown -R $youruser:$youruser /home/$youruser
sed -i -e '$s/$/ $youruser/' /etc/ssh/sshd_config

!!!check /etc/ssh/sshd_config AllowUsers must not have contain a newline before $youruser

/etc/init.d/ssh restart
```

# Authentication
## FreeIPA

### Authentication server 


https://www.digitalocean.com/community/tutorials/how-to-configure-a-freeipa-client-on-centos-7

```bash
docker stop freeipa-server-container
docker rm freeipa-server-container

docker run -d -it --name freeipa-server-container -ti \
-h nstdahpc10.hpc.nci.or.th \
--privileged \
--tmpfs /run --tmpfs /tmp \
-e PASSWORD=Secret123 \
-v $(pwd)/data:/data:Z \
-e IPA_SERVER_IP=10.227.2.36 -p 53:53/udp -p 53:53 \
-p 80:80 -p 443:443 -p 389:389 -p 636:636 -p 88:88 -p 464:464 \
-p 88:88/udp -p 464:464/udp -p 123:123/udp -p 7389:7389 \
-p 9443:9443 -p 9444:9444 -p 9445:9445 \
freeipa/freeipa-server

```

* Config DNS

1. 10.227.2.36  A nstdahpc10.hpc.nci.or.th
2. 10.227.2.37  A nstdahpc11.hpc.nci.or.th

### Client
```bash
echo "nameserver 10.227.2.36" > /etc/resolv.conf 
ipa-client-install --mkhomedir

```


## Ldap

### Authentication server 

```bash
#!/bin/bash -e

docker stop ldap-service phpldapadmin-service
docker rm ldap-service phpldapadmin-service

docker run --name ldap-service --hostname ldap-service -p 389:389 -p 636:636 --detach osixia/openldap:latest
docker run --name phpldapadmin-service --hostname phpldapadmin-service --link ldap-service:ldap-host --env PHPLDAPADMIN_LDAP_HOSTS=ldap-host -p 80:80 -p 443:443 --detach osixia/phpldapadmin:latest

PHPLDAP_IP=$(docker inspect -f "{{ .NetworkSettings.IPAddress }}" phpldapadmin-service)

echo "Go to: https://$PHPLDAP_IP"
echo "Login DN: cn=admin,dc=example,dc=org"
echo "Password: admin"

```

### Client

```bash
yum install -y nss-pam-ldapd nscd
authconfig-tui
```

## Google Authenticator

### Client

```bash
yum install google-authenticator
google-authenticator
echo "auth required pam_google_authenticator.so nullok" >> /etc/pam.d/sshd
sed -i -e 's/ChallengeResponseAuthentication no/ChallengeResponseAuthentication yes/g' /etc/ssh/sshd_config
systemctl restart sshd.service
```

# Comparison Chart

| Issue | Local | ldap  | FreeIPA  | TACACS+  | Active Directory |
| --------- |:-------------:| -----:|:-------------:| :-------------:| :-------------:| 
| Web interface| None | Openldapadmin | Bundle | N/A| Bundle |
| Complexity | OpenSSH server, PAM | N/A | N/A| N/A| N/A |
| Account management | Single server | N/A | N/A| N/A| N/A |
| Admin skill stack | Linux | Linux | Linux | Network, Linux | Windows |
| Authentication method | sshd | sshd+pam | sshd+pam | sshd+pam | sshd+pam |
| PKI | yes | N/A | yes | N/A| N/A |
| OTP | Google Authenticator with password | N/A | N/A| N/A| N/A |
| Client configuration | no client | libpam ldap | freeIPA Agent | N/A| N/A |
| Server Requirement | no server | openldap  | 389 Directory Server, MIT Kerberos, NTP, DNS, Dogtag certificate system, SSSD | TaCACS+ Server license | Windows AD DS service|

# Job scheduler

## Munged

yum install readline-devel perl-ExtUtils-MakeMaker pam-devel hwloc hwloc-devel mysql++-devel lua-devel man2html rpmbuild gcc munge

mv /root/munge.key /etc/munge/

chown -R munge:munge /etc/munge/
systemctl enable munge.service
systemctl start munge.service



## Slurm

```bash
groupadd slurm
useradd slurm -g slurm

#yum install readline-devel perl-ExtUtils-MakeMaker pam-devel hwloc hwloc-devel mysql++-devel lua-devel man2html gcc rpm-build
wget https://download.schedmd.com/slurm/slurm-17.11.8.tar.bz2
rpmbuild -ta slurm-17.11.8.tar.bz2

rpm --install slurm-17.11.8-1.el7.x86_64.rpm slurm-perlapi-17.11.8-1.el7.x86_64.rpm slurm-slurmd-17.11.8-1.el7.x86_64.rpm slurm-pam_slurm-17.11.8-1.el7.x86_64.rpm slurm-example-configs-17.11.8-1.el7.x86_64.rpm slurm-slurmctld-17.11.8-1.el7.x86_64.rpm


mkdir -p /var/lib/slurm
mkdir -p /var/spool/slurm/ctld
mkdir -p /var/run/slurm/
mkdir -p /var/spool/slurm/slurmd
mkdir -p /var/log/slurm/
mkdir -p /etc/slurm/
chown -R slurm:slurm /var/lib/slurm 
chown -R slurm:slurm /var/spool/slurm
chown -R slurm:slurm /etc/slurm/
chown -R slurm:slurm /var/run/slurm/
chown -R slurm:slurm /var/spool/slurm/slurmd
chown -R slurm:slurm /var/log/slurm/

echo "ControlMachine=nstdahpc10" >> /etc/slurm/slurm.conf
echo "AuthType=auth/munge" >> /etc/slurm/slurm.conf
echo "CryptoType=crypto/munge" >> /etc/slurm/slurm.conf
echo "MpiDefault=none" >> /etc/slurm/slurm.conf
echo "ProctrackType=proctrack/cgroup" >> /etc/slurm/slurm.conf
echo "ReturnToService=1" >> /etc/slurm/slurm.conf
echo "SlurmctldPidFile=/var/run/slurm/slurmctld.pid" >> /etc/slurm/slurm.conf
echo "SlurmctldPort=6817" >> /etc/slurm/slurm.conf
echo "SlurmdPidFile=/var/run/slurm/slurmd.pid" >> /etc/slurm/slurm.conf
echo "SlurmdPort=6818" >> /etc/slurm/slurm.conf
echo "SlurmdSpoolDir=/var/spool/slurm/slurmd" >> /etc/slurm/slurm.conf
echo "SlurmUser=slurm" >> /etc/slurm/slurm.conf
echo "StateSaveLocation=/var/spool/slurm
echo "SwitchType=switch/none" >> /etc/slurm/slurm.conf
echo "TaskPlugin=task/affinity" >> /etc/slurm/slurm.conf
echo "TaskPluginParam=Sched" >> /etc/slurm/slurm.conf
echo "InactiveLimit=0" >> /etc/slurm/slurm.conf
echo "KillWait=30" >> /etc/slurm/slurm.conf
echo "MinJobAge=300" >> /etc/slurm/slurm.conf
echo "SlurmctldTimeout=120" >> /etc/slurm/slurm.conf
echo "SlurmdTimeout=300" >> /etc/slurm/slurm.conf
echo "Waittime=0" >> /etc/slurm/slurm.conf
echo "FastSchedule=1" >> /etc/slurm/slurm.conf
echo "SchedulerType=sched/backfill" >> /etc/slurm/slurm.conf
echo "SelectType=select/cons_res" >> /etc/slurm/slurm.conf
echo "SelectTypeParameters=CR_Core" >> /etc/slurm/slurm.conf
echo "AccountingStorageType=accounting_storage/none" >> /etc/slurm/slurm.conf
echo "AccountingStoreJobComment=YES" >> /etc/slurm/slurm.conf
echo "ClusterName=cluster" >> /etc/slurm/slurm.conf
echo "JobCompType=jobcomp/filetxt" >> /etc/slurm/slurm.conf
echo "JobAcctGatherFrequency=30" >> /etc/slurm/slurm.conf
echo "JobAcctGatherType=jobacct_gather/none" >> /etc/slurm/slurm.conf
echo "SlurmctldDebug=3" >> /etc/slurm/slurm.conf
echo "SlurmctldLogFile=/var/log/slurm/slurmctld.log" >> /etc/slurm/slurm.conf
echo "SlurmdDebug=3" >> /etc/slurm/slurm.conf
echo "SlurmdLogFile=/var/log/slurm/slurmd.log" >> /etc/slurm/slurm.conf
echo "JobCompLoc=/var/log/slurm/slurm.job.log" >> /etc/slurm/slurm.conf
echo "NodeName=nstdahpc[10-12] CPUs=1 RealMemory=512 Sockets=1 CoresPerSocket=2 ThreadsPerCore=1 State=UNKNOWN" >> /etc/slurm/slurm.conf
echo "PartitionName=debug Nodes=nstdahpc[10-12] Default=YES MaxTime=INFINITE State=UP" >> /etc/slurm/slurm.conf

sed -i -e s@PIDFile=/var/run/slurmctld.pid@PIDFile=/var/run/slurm/slurmctld.pid@g /etc/systemd/system/multi-user.target.wants/slurmctld.service
sed -i -e s@PIDFile=/var/run/slurmd.pid@PIDFile=/var/run/slurm/slurmd.pid@g /etc/systemd/system/multi-user.target.wants/slurmd.service
sed -i -e s@PIDFile=/var/run/slurmdbd.pid@PIDFile=/var/run/slurm/slurmdbd.pid@g /etc/systemd/system/multi-user.target.wants/slurmdbd.service


firewall-cmd --add-port 6817/tcp --permanent
firewall-cmd --add-port 6818/tcp --permanent
firewall-cmd --add-port 6819/tcp --permanent
firewall-cmd --add-port 60001-63000/tcp --permanent

systemctl enable munge.service
systemctl start munge.service

systemctl enable slurmctld
systemctl start slurmctld

cd /etc/slurm/
mv cgroup.conf.example cgroup.conf
mv cgroup_allowed_devices_file.conf.example cgroup_allowed_devices_file.conf

echo "CgroupMountpoint="/sys/fs/cgroup"" > cgroup.conf
echo "CgroupAutomount=yes" > cgroup.conf
echo "CgroupReleaseAgentDir="/etc/slurm/cgroup"" > cgroup.conf
echo "AllowedDevicesFile="/etc/slurm/cgroup_allowed_devices_file.conf"" > cgroup.conf
echo "ConstrainCores=no" > cgroup.conf
echo "TaskAffinity=no" > cgroup.conf
echo "ConstrainRAMSpace=yes" > cgroup.conf
echo "ConstrainSwapSpace=no" > cgroup.conf
echo "ConstrainDevices=no" > cgroup.conf
echo "AllowedRamSpace=100" > cgroup.conf
echo "AllowedSwapSpace=0" > cgroup.conf
echo "MaxRAMPercent=100" > cgroup.conf
echo "MaxSwapPercent=100" > cgroup.conf
echo "MinRAMSpace=30" > cgroup.conf



```




