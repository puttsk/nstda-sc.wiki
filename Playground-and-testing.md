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

