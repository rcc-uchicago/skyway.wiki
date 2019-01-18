**Quick Links**: [Q&A](qa) [List of Modules](modules)



# User Guide for Skyway - RCC Cloud Solution

## What is Skyway?

**Skyway** refers the name of (1) a software package that supports dispatching computing tasks to cloud from the SLURM scheduler, (2) and a computer cluster with multiple partitions from cloud virtual machines managed by SLURM.

Skyway is an integrated solution for RCC users for bursting computing tasks from the on-premise cluster (i.e., Midway) into remote virtual computational resources from different vendors (i.e., Amazon AWS, Microsoft Azure, Google GCP, et al). The Skyway platform is aimed to assist migrating computing tasks onto cloud **seamlessly**, so that users need zero overhead to learn cloud techniques before using cloud.

Briefly, **Skyway** is a SLURM cluster that's almost the same as the RCC on-premise cluster, Midway, with very similar configurations on job schedulers, software modules and file storage systems.

## Requirements of using Skyway

* Have an active RCC user account
* Experiences using the Midway cluster
* Experiences using SLURM commands

## Login to Skyway

First, Login to the Midway cluster.
```
ssh [CNetID]@midway.rcc.uchicago.edu
```
or
```
ssh [CNetID]@midway2.rcc.uchicago.edu
```

Then, login to Skyway from Midway
```
ssh skyway.rcc.uchicago.edu
```

## File Systems

#### 1. /home/[CNetID]

This is the temporary **home** directory (no backup) for users on Skyway. Note, this is **NOT** the home file system on Midway, so you won't see any contents at the first time you login. Please do **NOT** store any large-size or important data here.

#### 2. /project and /project2

This is the RCC high-throughput capacity storage systems mounted on Skyway. They are the same file storages as on Midway with the same quotas and usages. This should be the only place for users to store important research data, and where users prepare the inputs for computing jobs and archive the results after the jobs are done.

#### 3. /cloud/rcc-aws/[CNetID]

This is the scratch folder (no backup) to users for runtime data. It is a cloud storage (from AWS) mounted on **Skyway**. Before submitting jobs, users need to copy all codes, libraries and input data into this place, and submit jobs from here. Users should copy results data from this folder back to the project spaces to keep data safe.

## Software Modules

**Skyway** use the same **module** toolset on the Midway cluster to manage software packages. Basic module user manual can be found at [here](https://rcc.uchicago.edu/docs/software/index.html). However, the software repo tree is not the same as Midway. You can use the command "**module avail**" to checkout the list. More software packages will be prepared on Skyway.

* Anaconda2 -- for Python2 programs
* Anaconda3 -- for Python3 programs
* Parallel Studio -- for IntelMPI/Intel compiled programs

#### How to prepare executable binaries?

It is not recommended to compile or install software packages directly on **Skyway**. Users should compile and install their own codes on the **Midway2** cluster. Midway2 and Skyway have the same system architect so any codes compiled on Midway2 can be run on Skyway.

Note, the /project and /project2 folders are mount exported to the cloud, which means the cloud compute nodes cannot see the /project or /project2. Users need to copy the executables into the scratch space (/cloud/rcc-aws) for jobs.

## Submit and Manage Jobs via SLURM

Skyway uses **SLURM** to submit jobs the same as on the Midway cluster. Some commonly used commands are:

* **sinfo** - Show compute nodes status
* **sbatch** - Submit computing jobs
* **scancel** - Cancel submitted jobs
* **sacct** - Check logs of recent jobs

When submitting jobs, include following two options in the job script:

* **--partition=rcc-aws**
* **--account=rcc-aws**

### Specify the types of virtual machine:

To submit jobs to cloud, you must specify a type of virtual machine (VM) by the option "--constraint=[VM Type]". You can use the command "**cluster**" to checkout the types of VM currently supported by Skyway.

* t2.micro - 1 core, 1G Mem (for testing only)
* c5.large - 1 core, 4G Mem (for serial jobs)
* c5.4xlarge - 8 cores, 32G Mem (for medium size parallel jobs)
* c5.18xlarge - 36 cores, 144G Mem (for large size parallel jobs)
* p3.2xlarge - 1x V100 GPU
* p3.8xlarge - 4x V100 GPUs

To know more information about these types, please visit [AWS EC2 Website](https://aws.amazon.com/ec2/instance-types/). Please note that we are using the C5 compute optimized for Skyway at this moment, and the cores for each type is half (physical cores) as the numbers listed as vCPU (with hyper-threaded cores) on the website.

### A sample job script: sample.pbs

```
#!/bin/sh

#SBATCH --job-name=TEST
#SBATCH --partition=rcc-aws
#SBATCH --account=rcc-aws
#SBATCH --exclusive
#SBATCH --ntasks=1
#SBATCH --constraint=t2.micro

cd $SLURM_SUBMIT_DIR

hostname
lscpu
lscpu --extended
free -h
```

### Interactive Jobs

Example of a testing node
```
sinteractive --partition=rcc-aws --constraint=t2.micro --ntasks=1
```

Example of GPU jobs:
```
sinteractive --partition=rcc-aws --constraint=p3.2xlarge --ntasks=1 --gres=gpu:1
```


## User Packages for R and Python

The popular scripting languages, Python and R, manage their own packages/modules library. As usually the system location for these software and library are read-only, regular users usually install local packages by their own in the home folders (i.e., /home/[username]) by default. However, this is not recommended on Skyway, as it is expected that all user contents are stored at the cloud scratch space at /cloud/rcc-aws/[username]. Therefore, there are some extra steps to modify the default packages path for using Python and R.

### Setting user local packages path for R

You can run following commands before running R or put them into ~/.bashrc

```
export R_LIBS_USER=/cloud/rcc-aws/${USER}/pkgs-R
if [ ! -d "${R_LIBS_USER}" ]; then mkdir ${R_LIBS_USER}; fi
```

After launching R, you can check if the default (first) path for packages is correct. Example

```
[yuxing@rcc-aws-t2-micro-001 ~]$ module load r
[yuxing@rcc-aws-t2-micro-001 ~]$ R
...
> .libPaths()
[1] "/cloud/rcc-aws/yuxing/pkgs-R"         "/software/r-3.5/lib64/R/library"

```

### Setting user local packages path for IPython

PIP tool is used to install/manage Python packages. To install packages in a different location, you need to specify the "prefix" option. Example:

```
pip install --install-option="--prefix=${PKGS_PYTHON}" package_name
``` 

${PKGS_PYTHON} should point to the path for the package installations, and you need to also add it into PYTHONPATH before running IPython in order to load modules successfully. Example:

The following commands can be added to ~/.bashrc

```
export PKG_PYTHON=/cloud/rcc-aws/${USER}/pkgs-python
if [ ! -d "${PKG_PYTHON}" ]; then mkdir ${PKG_PYTHON}; fi
export PYTHONPATN=${PKG_PYTHON}:${PYTHONPATH}
```

### Setting user local packages path for Conda

The best way to manage your local packages for Python within Conda software (Anaconda or Miniconda) is using the virtual environment. You can create your own virtual environment under the cloud scratch space. Example:

```
conda create --prefix=/cloud/rcc-aws/${USER}/conda
```

You should see the result like:

```
Solving environment: done

## Package Plan ##

  environment location: /cloud/rcc-aws/yuxing/conda

Proceed ([y]/n)? y

Preparing transaction: done
Verifying transaction: done
Executing transaction: done
#
# To activate this environment, use:
# > source activate /cloud/rcc-aws/yuxing/conda
#
# To deactivate an active environment, use:
# > source deactivate
#
```

