#FreeIPA
## nstdahpc17 (ipa-server)

```set hostname
hostnamectl set-hostname nstdahpc17.nstda.or.th
```
```add hostname /etc/hosts
10.227.2.42 nstdahpc17.nstda.or.th nstdahpc17
10.227.2.43 nstdahpc18.nstda.or.th nstdahpc18
```

``` install ipa-server
yum install ipa-server
ipa-server-install
```

``` add ipa services on firewall
for SERV in ntp http https ldap ldaps kerberos kpasswd; do firewall-cmd --permanent --add-service=$SERV; done
firewall-cmd --reload
```

``` disable check users for sshd
edit /etc/ssh/sshd_config
Comment AllowUsers
```