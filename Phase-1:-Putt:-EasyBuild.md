# Installing Lmod

Install Lua

```bash
$> yum install lua-posix lua lua-filesystem lua-devel tcl
```

Install Lmod

```bash
$> ./configure --prefix=/opt/apps
$> make install

$> ln -s /opt/apps/lmod/lmod/init/profile        /etc/profile.d/z00_lmod.sh
$> ln -s /opt/apps/lmod/lmod/init/cshrc          /etc/profile.d/z00_lmod.csh
$> ln -s /opt/apps/lmod/lmod/init/profile.fish   /etc/fish/conf.d/z00_lmod.fish
```

Testing

```bash
$> type module
module ()
{
  eval $($LMOD_CMD bash $*)
}

$> echo $LMOD_CMD
/opt/apps/lmod/lmod/libexec/lmod

$> echo $MODULEPATH
/opt/apps/modulefiles/Linux:/opt/apps/modulefiles/Core
```

# Installing EasyBuild 

Based on dtu.dk [instructions](https://wiki.fysik.dtu.dk/niflheim/EasyBuild_modules#installing-easybuild)

Create `modules` group and add `modules` user. In this example, `/home/opt/modules` are used for storing modules. 

```bash
$> groupadd -g 983 modules
$> useradd -m -c "Modules user" -d /home/opt/modules -u 983 -g modules -s /bin/bash modules
```

Configures environment variables for bootstrapping EasyBuild

```bash
$> export EASYBUILD_PREFIX=/home/opt/modules
```

Download EasyBuild bootstrap script

```bash
$> wget https://raw.githubusercontent.com/easybuilders/easybuild-framework/develop/easybuild/scripts/bootstrap_eb.py
```

Execute `boostrap_eb.py`

```bash
$> python bootstrap_eb.py $EASYBUILD_PREFIX
```

Update `$MODULEPATH`

```bash
$> export MODULEPATH="/home/opt/modules/modules/all:$MODULEPATH"
```

Load EasyBuild and run functionality tests

```bash
$> module load EasyBuild
$> eb --version

# OPTIONAL Unittest
$> export TEST_EASYBUILD_MODULES_TOOL=Lmod
$> python -m test.framework.suite
```

## Enable access to modules for all users

Update permissions for modules directory. (In this example `/home/opt/modules/`)

```bash
$> chmod a+rx /home/opt/modules
```

Add `z01_EasyBuild.sh` to `/etc/profile.d/`. The content of the file is as follows

```bash
if [ -z "$__Init_Default_Modules" ]; then
  export __Init_Default_Modules=1
  export EASYBUILD_MODULES_TOOL=Lmod 
  export EASYBUILD_PREFIX=/home/modules
  module use $EASYBUILD_PREFIX/modules/all
else
  module refresh
fi
```

## Adding Modules

Building foss toolchain. 

```bash
$> eb foss-2018b.eb --robot
```

The default search path for `--robot` is 

```
/home/opt/modules/software/EasyBuild/3.6.2/lib/python2.7/site-packages/easybuild_easyconfigs-3.6.2-py2.7.egg/easybuild/easyconfigs
```

