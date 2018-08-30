#EasyBuild

##install Lmod
```
yum install Lmod
```

##EasyBuild

add user && group modules
```
groupadd -g 983 modules
useradd -m -c "Modules user" -d /home/modules -u 983 -g modules -s /bin/bash modules
```

install easybuild
```
su - modules
export EASYBUILD_MODULES_TOOL=Lmod
export EASYBUILD_PREFIX=/home/modules
easy_install setuptools vsc-install vsc-base
curl -O https://raw.githubusercontent.com/easybuilders/easybuild-framework/develop/easybuild/scripts/bootstrap_eb.py
python bootstrap_eb.py $EASYBUILD_PREFIX
```

load easybuild
```
module use $EASYBUILD_PREFIX/modules/all
module load EasyBuild
module list
eb --version
```
global setup environment (create file /etc/profile.d/z01_EasyBuild.sh)
```
if [ -z "$__Init_Default_Modules" ]; then
 export __Init_Default_Modules=1
 export EASYBUILD_MODULES_TOOL=Lmod
 export EASYBUILD_PREFIX=/home/modules
 module use $EASYBUILD_PREFIX/modules/all
else
 module refresh
fi
```

update easybuild
```
eb --install-latest-eb-release
```

build && install environment
```
eb GCC-4.7.2.eb
module load GCC/4.7.2
gcc --version | grep ^gcc
```

eb example command
```
eb --list-toolchains
eb -S ^GCC-4.6
eb foss-2018b.eb -r
eb foss-2018b.eb --robot
```

<!-- https://wiki.fysik.dtu.dk/niflheim/EasyBuild_modules#toolchain-step-by-step-guide -->
