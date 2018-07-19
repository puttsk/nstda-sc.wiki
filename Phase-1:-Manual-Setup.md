Manually sets the mockup system.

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
* User management
  * LDAP
  * FreeIPA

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
* LAMMPS
* GROMACS
* NAMD

# Notes