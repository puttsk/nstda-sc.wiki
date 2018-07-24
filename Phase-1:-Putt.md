# SLURM

## Synchronizing time across nodes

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

# LDAP

Installing FreeIPA.

```bash
yum install ipa-server
```

Run the installation script for the Identity Management server.

```bash
ipa-server-install
```

# EasyBuild