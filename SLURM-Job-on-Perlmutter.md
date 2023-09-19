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

# Reference
1. https://docs.nersc.gov/jobs/policy/