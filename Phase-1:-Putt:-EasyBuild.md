# Installing Lmod

Install Lua

```
yum install lua-posix lua lua-filesystem lua-devel tcl
```

Install Lmod

```bash
./configure --prefix=/opt/apps
make install

ln -s /opt/apps/lmod/lmod/init/profile        /etc/profile.d/z00_lmod.sh
ln -s /opt/apps/lmod/lmod/init/cshrc          /etc/profile.d/z00_lmod.csh
ln -s /opt/apps/lmod/lmod/init/profile.fish   /etc/fish/conf.d/z00_lmod.fish
```