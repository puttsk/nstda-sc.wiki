Manually sets the mockup system.

# TEST Environment

* CPU 2 vCore
* Ram 2 GB
* HDD 20GB at /dev/sda1
* Authentication method: username/password (user: root)

| IP       | NAME          | USER  |
| ------------- |:-------------:| -----:|
| 10.227.2.26 (TEMP) | NSTDAHPC01 | matt |
| 10.227.2.27 (TEMP) | NSTDAHPC02 | matt |
| 10.227.2.28 (TEMP) | NSTDAHPC03 | putt |
| 10.227.2.29 (TEMP) | NSTDAHPC04 | putt |
| 10.227.2.30 (TEMP) | NSTDAHPC05 | ee |
| 10.227.2.31 (TEMP) | NSTDAHPC06 | ee |
| 10.227.2.32 (TEMP) | NSTDAHPC07 | Krittin |
| 10.227.2.33 (TEMP) | NSTDAHPC08 | Krittin |
| 10.227.2.34 (TEMP) | NSTDAHPC09 | Aun |
| 10.227.2.35 (TEMP) | NSTDAHPC10 | Aun |
| 10.227.2.40 (TEMP) | NSTDAHPC15 | Best |
| 10.227.2.41 (TEMP) | NSTDAHPC16 | Best |
| 10.227.2.42 (TEMP) | NSTDAHPC17 | Ar |
| 10.227.2.43 (TEMP) | NSTDAHPC18 | Ar |
| 10.227.2.44 (TEMP) | NSTDAHPC19 | Sea |
| 10.227.2.45 (TEMP) | NSTDAHPC20 | Sea |


# System setup

* 1 Master
* 1 Compute

# Objectives

* User management using LDAP and IPA
* Install SLURM [doc](https://slurm.schedmd.com/quickstart_admin.html)
* Install lmod and Easybuild
* Building modules using Easybuild 
* Documentation (this wiki)

# Components

* CentOS 7.5
* User management
  * LDAP
  * FreeIPA
* SLURM
  * MUNGE
  * nhc: node health check 
  * PAM: pluggable authentication module
  * cgroup: limit memory allocation. 
* Easybuild
* Modules 
  * gcc
  * pgi
  * OpenMPI
  * mpich2
  * python 2.7
  * python 3.6  
  * foss-openmpi
  * foss-mpich2
  * pgi-openmpi
  * pgi-mpich2


# Testing

> Having automatic script for testing might help in the future. 

## Modules

* Load python 2.7 using `module load`
* Load python 3.6 using `module load` - python 2.7 should be unloaded
* Load gcc using `module load`
* Load `intel-mpich2` - gcc should be unloaded. 
* Load `intel-openmpi` - only mpich2 should be unloaded. 
* Unload `openmpi` - only openmpi should be unloaded. 
* Load `icc`
* Unload `intel-openmpi` - only python 3.6 should be left

## HPL

* Load gcc/icc module using `module load`
* Compile HPL 
* Use SLURM to allocate `n` cores or nodes and run HPL

## Tensorflow

* Load python module using `module load`. Python module must come with `virtualenv`
* Activate virtual environment
* Install Tensorflow using `pip install tensorflow` 
* Run some Tensorflow example, e.g. MNIST.

## Spark

* Build Spark locally using Easybuild
* Load Spark using `module load`
* Use SLURM to allocate `n` cores or nodes and run Spark

## Applications
* LAMMPS (Molecular dynamics)
* GROMACS (Molecular dynamics)
* NAMD (Molecular dynamics)
* GATK (Bioinformatics)

# Notes