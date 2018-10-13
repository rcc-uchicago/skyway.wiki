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

