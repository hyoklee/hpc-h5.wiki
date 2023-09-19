Parallel CTest requires 6 nodes because CTest issues `srun -n 6` command.

```
#SBATCH -N 6
```

`scrontab` time is [in UTC](https://docs.nersc.gov/jobs/workflow/scrontab/), not PDT/PST.


Running multiple `cmake --build` on the same directory causes compilation error. (E.g., srun -N1 -n6 `cmake --build`.)

Building and testing examples can take more than 30 minutes. Debug queue's time limit is 30.

Cron job queue has 24 hour limit. If job time is set to 30 minute, you will get an error message:

```
slurmstepd: error: *** JOB 15850386 ON login38 CANCELLED AT 2023-09-19T12:40:57\
 DUE TO TIME LIMIT ***
```

Test will fail with `ctest -j 6`:
```
2476/2479 Test #2385: MPI_TEST_EXAMPLES-ph5_subfiling .........................\
...................***Failed    1.24 sec
2477/2479 Test #2469: MPI_TEST_FORT_subfiling_test ............................\
...................***Failed    3.48 sec
slurmstepd: error: *** STEP 15851819.0 ON nid004213 CANCELLED AT 2023-09-19T14:\
58:25 DUE TO TIME LIMIT ***
```

# Reference
1. https://docs.nersc.gov/jobs/policy/