Welcome to the hpc-h5 wiki!

# FAQ

## What is this project for?

The goal of this project is to report HDF5 test failures in HPC systems 
within 2 hours when there is a new commit in HDF5 library.

## What does number mean in the badge?
It means the number of CTest failures.

# GitHub Action Cron Schedule

*m* = minute of the hour

|     HPC    | m  |
|------------|----|
| Frontier   | 15 |
| Perlmutter | 20 |
| Polaris    | 25 |
| Sunspot    | 35 |

# Limitation

* Sunspot and Polaris do not run parallel tests because they will always fail.
* Sunspot and Polaris do not retain the hourly cron job after maintenance.
* If tests fail due to the timeout limit, the badge will show 0 error.
* If there is no change in HDF5 repository for more than 1 day, the badge will have no data.

# Glossary

* fr: Frontier
* pe: Perlmutter
* po: Polaris
* su: Sunspot