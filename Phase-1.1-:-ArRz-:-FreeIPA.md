# FreeIPA
## nstdahpc17 (ipa-server)

set hostname
```
hostnamectl set-hostname nstdahpc17.nstda.or.th
```

add hostname /etc/hosts
```
10.227.2.42 nstdahpc17.nstda.or.th nstdahpc17
10.227.2.43 nstdahpc18.nstda.or.th nstdahpc18
```

disable ipv6 on lo interface
```
sysctl net.ipv6.conf.lo.disable_ipv6=0

PS. edit in /etc/sysctl.conf for permanent
```

disable check users for sshd
```
edit /etc/ssh/sshd_config
Comment AllowUsers
systemctl restart sshd.service
```

install ipa-server
```
yum install ipa-server
ipa-server-install
```

add ipa services on firewall
```
for SERV in ntp http https ldap ldaps kerberos kpasswd; do firewall-cmd --permanent --add-service=$SERV; done
firewall-cmd --reload
```

## nstdahpc18 (ipa-client)

set hostname
```
hostnamectl set-hostname nstdahpc17.nstda.or.th
```

add hostname /etc/hosts
```
10.227.2.42 nstdahpc17.nstda.or.th nstdahpc17
10.227.2.43 nstdahpc18.nstda.or.th nstdahpc18
```

disable check users for sshd
```
edit /etc/ssh/sshd_config
Comment AllowUsers
systemctl restart sshd.service
```

install ipa-client
```
yum install ipa-client
ipa-client-install --server nstdahpc17.nstda.or.th --domain nstda.or.th --ntp-server nstdahpc17.nstda.or.th --mkhomedir
```
