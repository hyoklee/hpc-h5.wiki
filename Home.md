Welcome to the hpc-h5 wiki!

# User Guide

## About

  This repository provides a quick overview of HDF5 test failures on HPC machines.

As of 2024-02-01, Sunspot & Polaris tests will not run due to account expiration.

## Cron Jobs
Sunspot & Polaris remove cron jobs after reboot.
Set up cron jobs on the following login nodes.

* Fr: login15.frontier
* Po: polaris-login-04 (doesn't allow cron jobs any more as of 2023-11-21)
* Su: uan-0001 

## Parallel Test Failures
Sunspot may fail parallel tests after maintenance.
* Reset modules. 
* Check mpiexec path. 
  * It must be `/opt/cray/pe/pals/1.2.12/bin/mpiexec` not `1.2.9`.

## Sub-filing Test Failures

* Sunspot fails with icc when 6 nodes are used.
* `h5fuse.sh` must exist in the current directory. Otherwise, `h5fuse` test function will not run. 

# FAQ

## What is this project for?

The goal of this project is to report HDF5 test failures daily in HPC systems 
when there is a new commit in the [HDF5 library](https://github.com/HDFGroup/hdf5).

## What does the number in the badge mean?
It means the number of CTest failures.

## Why doesn't any number shown in the badge?

There are 2 possibilities.

First, HPC cron job failed due to the allocated time limit.
Or, it finished later than the badge update cron job.
For example, HPC cron job started late due to HPC system issue.

Second, my.cdash.org has an entry that doesn't report test results.
If there are multiple entries but there's one that doesn't have results,
there will be no number when GitHub badge creation Action parsed that entry.

## Why do numbers in the badge stay same?

Try private browsing mode to see the latest numbers.

## Why does my.cdash.org shows `(empty)` site and `(empty)` build name?
Serial and parallel test jobs are submitted separately during test.
They seem to overwrite CDash submission data on a shared (e.g., Lustre) file system.

## Why does `testphdf5` fail on Perlmutter and Polaris with multiple nodes?

This is a bug in the collective read buffering
code in Cray MPICH's ROMIO that appears to exist in version cray-mpich/8.1.16
(Polaris) and cray-mpich/8.1.25 (Perlmutter), as well as likely the versions in between.

Please try
```export MPICH_MPIIO_HINTS='*:romio_cb_read=disable'```

## Why can't I use polaris-login-01?

It is no longer available for ssh as of 2023-11-21.

# GitHub Action Cron Schedule

*m* = minute of the hour (h) in UTC

| HPC    | m  | h  |
|--------|----|------|
| fr     | 25 | 6    |
| pe     | 25 | 3,15 |
| po     | 25 | 4    |
| po_nv  | 25 | 16   |
| su     | 25 | 5    |

# HPC Cron Schedule

*m* = minute of the hour (h) in UTC

| HPC   | m | h |
|-------|---|---|
| fr    | 25| 3 |
| pe    | 25| 1 |
| po    | 25| 2 |
| po_nv | 25| 14|   
| su    | 25| 3 |

# Limitation

* Sunspot and Polaris do not retain the hourly cron job after maintenance.
* If tests fail due to the timeout limit, the badge will show 0 error.
* If there is no change in HDF5 repository for more than 1 day, the badge will have no data.

# Glossary

* fr: Frontier
* nv: [NVHPC](https://developer.nvidia.com/hpc-sdk)
* pe: Perlmutter
* po: Polaris
* su: Sunspot