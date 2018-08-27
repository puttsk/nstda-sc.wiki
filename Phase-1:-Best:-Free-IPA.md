## **nstdahpc15 (IPA-Server)**

### **Set IPA-Server Hostname**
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

### **Disable check users on sshd**
```
vi /etc/ssh/sshd_config
   Comment(#) AllowUsers
systemctl restart sshd.service
```

## **nstdahpc16 (IPA-Client)**

### **Set IPA-Client Hostname**
```
hostnamectl set-hostname nstdahpc16.nstda.or.th
```

### **Add host**
```
vi /etc/hosts
    10.227.2.40 nstdahpc15.nstda.or.th nstdahpc15
    10.227.2.41 nstdahpc16.nstda.or.th nstdahpc16
```

### **Installing IPA-Client**
```
yum install ipa-client
ipa-client-install --server nstdahpc15.nstda.or.th --domain nstda.or.th --ntp-server nstdahpc15.nstda.or.th
    Dns Discovery = yes
    Continue to configure the system with these values = yes
    User authorized to enroll computers = (User login on nstdahpc15)
    Password for ...@nstda.or.th = (Password login on nstdahpc15)
```