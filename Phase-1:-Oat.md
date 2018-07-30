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

### References:
- [Official FreeIPA installation guide](https://www.freeipa.org/page/Quick_Start_Guide)
- [Step-by-Step FreeIPA Server by DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-set-up-centralized-linux-authentication-with-freeipa-on-centos-7)
- [Step-by-Step FreeIPA Client by DigitalOcean](https://www.digitalocean.com/community/tutorials/how-to-configure-a-freeipa-client-on-centos-7)

***


