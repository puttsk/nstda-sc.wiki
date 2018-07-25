# Installing IPA server

Installing IPA server

```bash
yum install ipa-server
```

Add hostname to `/etc/hosts/` on both server and client. The format must be `<hostname>.<domain_name>`.

```
10.227.2.28 nstdahpc03.nstda.or.th
10.227.2.29 nstdahpc04.nstda.or.th
```

Run the installation script for the Identity Management server.

```bash
ipa-server-install
```

Update firewall setting

```bash
firewall-cmd --add-service=freeipa-ldap --permanent
firewall-cmd --add-service=freeipa-ldaps --permanent
firewall-cmd --reload
```

```bash
firewall-cmd --add-service=http --permanent                # 80/TCP
firewall-cmd --add-service=https --permanent               # 443/TCP
firewall-cmd --add-service=kerberos --permanent            # 88/TCP 88/UDP
firewall-cmd --add-service=kpasswd --permanent             # 464/TCP 464/UDP
firewall-cmd --add-service=ldap --permanent                # 389/TCP
firewall-cmd --add-service=ntp --permanent                 # 123/UDP
firewall-cmd --reload
```

 Check firewall setting
```bash
firewall-cmd --list-all
iptables -L -n -v
```

## Troubleshooting

**Error**: Cannot login using LDAP user

In `/var/log/krb5kdc.log`

> ```
> Jul 24 17:03:29 nstdahpc03 krb5kdc[6428](info): preauth (encrypted_challenge) verify failure: Incorrect password in encrypted challenge
> ```

In `/var/log/messages`

> ```
> Jul 24 17:03:29 nstdahpc03 [sssd[krb5_child[6902]]]: Preauthentication failed
> ```


Disable these lines in `/etc/ssh/sshd_config` 

```
# AllowUsers ...
```
And then restart `sshd` service.

```
systemctl restart sshd
systemctl status sshd
```

**Error**: IPv6 stack is enabled in the kernel but there is no interface that has ::1 address assigned.

> ``` 
> ipa.ipapython.install.cli.install_tool(CompatServerMasterInstall): ERROR    IPv6 stack is enabled in the kernel but there is no interface that has ::1 address assigned. Add ::1 address resolution to 'lo' interface. You might need to enable IPv6 on the interface 'lo' in sysctl.conf.
> ```

**Fix**: Enable IPv6 using commands
```
sysctl net.ipv6.conf.all.disable_ipv6=0
sysctl net.ipv6.conf.lo.disable_ipv6=0
```
**Error**: Invalid hostname '\<hostname\>', must be fully-qualified.

> ```
> ipa.ipapython.install.cli.install_tool(CompatServerMasterInstall): ERROR    Invalid hostname 'nstdahpc03', must be fully-qualified.
> ```

**Fix**: Add domain to `/etc/hosts` file. For example. 
```
10.227.2.29 nstdahpc03.nstda.or.th
```
The format must be `<hostname>.<domain_name>`.

# Installing IPA client

Installing IPA server

```bash
yum install ipa-client
```

Setup client

```bash
ipa-client-install --server nstdahpc03.nstda.or.th --domain nstda.or.th --ntp-server nstdahpc03.nstda.or.th
```

# Add sudoer

1. Add user using IPA UI (https://\<host\>/ipa/ui/)
2. Add sudo rules in IPA UI in policy > sudo > sudo rules
3. Enable in console using `ipa sudorule-enable <rule_name>` command

# Auto create home directory for new user

* The `--mkhomedir` option can be used with the `ipa-client-install` command. While this is possible for clients, this option is not available to servers when they are set up.

* The `pam_oddjob_mkhomedir` module can be enabled using the system's `authconfig` command. 

  ```
  authconfig --enablemkhomedir --update
  ``` 
  This option can be used for both server and client machines post-installation.
