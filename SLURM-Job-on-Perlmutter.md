Parallel CTest requires 6 nodes because CTest issues `srun -n 6` command.

```
#SBATCH -N 6
```

`scrontab` time is [in UTC](https://docs.nersc.gov/jobs/workflow/scrontab/), not PDT/PST.


Running multiple `cmake --build` on the same directory causes compilation error. (E.g., srun -N1 -n6 `cmake --build`.)

Building and testing examples can take more than 30 minutes. Debug queue's time limit is 30.
