
# 2018/07/25
## Free IPA installation
### Working steps
By following [Putt's IPA installation manual](./Phase-1:-Putt:-FreeIPA), IPA server can be installed successfully on nstdahpc01 and IPA client on nstdahpc02. 

### Solved issues
* Error: Cannot login using LDAP user (Follow [Putt's IPA installation manual](./Phase-1:-Putt:-FreeIPA))
* Error: IPv6 stack is enabled in the kernel but there is no interface that has ::1 address assigned (Follow [Putt's IPA installation manual](./Phase-1:-Putt:-FreeIPA))

### Unsolved issues
* No home directory created for new user added from `ipa user-add` command
* Cannot start IPA UI from web browser