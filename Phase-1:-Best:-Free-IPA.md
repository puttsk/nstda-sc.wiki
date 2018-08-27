## **nstdahpc15 (IPA-Server)**

### **Set Hostname**
```
hostnamectl set-hostname nstdahpc15.nstda.or.th
```

### **Add host**
```
vi /etc/hosts
    10.227.2.40 nstdahpc15.nstda.or.th nstdahpc15
    10.227.2.41 nstdahpc16.nstda.or.th nstdahpc16
```

### **Disable ipv6 on lo interface**
```
sysctl net.ipv6.conf.lo.disable_ipv6=0
```

### **Installing IPA-Server**
```
yum install ipa-server
ipa-server-install
```

### **Add IPA Services Firewall**
```
for SERV in ntp http https ldap ldaps kerberos kpasswd; do firewall-cmd --permanent --add-service=$SERV; done
firewall-cmd --reload
```


## **nstdahpc16 (IPA-Client)**