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

### Troubleshooting
* RNG fail can't init entropy source modified `/usr/lib/systemd/system/rngd.service`
  to point to `/dev/urandom`. <br/> like this `ExecStart=/sbin/rngd -f -r /dev/urandom` then run `systemctl daemon-reload` and start service again.


### References:
- [Official FreeIPA installation guide](https://www.freeipa.org/page/Quick_Start_Guide)
- [Step-by-Step FreeIPA Server by DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-set-up-centralized-linux-authentication-with-freeipa-on-centos-7)
- [Step-by-Step FreeIPA Client by DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-configure-a-freeipa-client-on-centos-7)
- [Fixed RNG failed to start CentOS 7 By The Urban Penguin](https://www.theurbanpenguin.com/centos-7-rngd-will-not-start/)
***


