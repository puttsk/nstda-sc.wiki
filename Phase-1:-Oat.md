# Notes
DNS server seems to play a big role here (also for completeness), especially if we aim for provisioning a kind of service like
1. `Spark On Demand` (Exciting about this)
2. `Kubernete Compute Node On Demand` (Really Exciting about this) - salloc some computing power from `HPC` to join Ordinary `K8s` cluster just for a period of time. K8s Node-level scaling, called `Autoscaler`, Like this has been done by many big cloud providers. 
   and `Pachyderm` or many applications try to utilizes computing power via `k8s` as a single unit of resource.
### Benefits (K8s Compute Node On Demand) --need-poc
 * In Pachyderm point of view, don't need to change anything. <br/> 
&nbsp;&nbsp;&nbsp;Their resource just got scale up or down depend on admin.
 * In Kubernete point of view also don't need to adaped anything too. cause it's feel like we just got another<br/>
&nbsp;&nbsp;&nbsp;bare-metal machine -> install kubelet -> then join to our exisiting k8s cluster. <br/>
 * In Slurm point of view is nothing but allocate nodes as need. <br/>
 * In Sbatch or Job script a bit trickier than other. expose their node as Worker service. may be a lot communication between these node and k8s cluster<br/>
[Challenge of Runnning Mixed workloads](https://kubernetes.io/blog/2017/08/kubernetes-meets-high-performance/)


## FreeIPA

`/etc/hosts` for every node, and also change their `hostname nstdahpc07.nstda.or.th`
```
10.227.2.32 nstdahpc07.nstda.or.th        # (IPA server, Slurm Master)
10.227.2.33 nstdahpc08.nstda.or.th        # (IPA client, Slurm ComputeNode)
```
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


### References:
- [Official FreeIPA installation guide](https://www.freeipa.org/page/Quick_Start_Guide)
- [Step-by-Step FreeIPA Server by DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-set-up-centralized-linux-authentication-with-freeipa-on-centos-7)
- [Step-by-Step FreeIPA Client by DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-configure-a-freeipa-client-on-centos-7)
- [Fixed RNG failed to start CentOS 7 By The Urban Penguin](https://www.theurbanpenguin.com/centos-7-rngd-will-not-start/)
- [FreeIPA - IPv6 has to be enabled](https://pagure.io/freeipa/c/f05afa4813f425e9fc9960f63100431a78310638)
- [Challenge of Runnning Mixed workloads](https://kubernetes.io/blog/2017/08/kubernetes-meets-high-performance/)
***


