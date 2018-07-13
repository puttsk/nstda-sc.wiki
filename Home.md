# Phase 1: Manual Setup

Manually sets the mockup system.

## Expected Components

* CentOS 7.5
* SLURM
  * nhc: node health check 
  * PAM: pluggable authentication module
* Easybuild
* User management
  * LDAP
  * Free IPA
* Documentation (this wiki)

## TODO

Expected: `n` machines with `m` cores each.

* Install SLURM (doc)[https://slurm.schedmd.com/quickstart_admin.html]
* Install lmod and Easybuild
* 

## Testing

### HPL

* Load gcc/icc module using `module load`
* Compile HPL 
* Use SLURM to allocate `n` cores or nodes and run HPL

### Tensorflow

* Load python module using `module load`. Python module must come with `virtualenv`
* Activate virtual environment
* Install Tensorflow using `pip install tensorflow` 
* Run some Tensorflow example, e.g. MNIST.

### Spark

* Build Spark locally using Easybuild
* Load Spark using `module load`
* Use SLURM to allocate `n` cores or nodes and run Spark
