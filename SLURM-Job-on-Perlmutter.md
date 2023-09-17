Parallel CTest requires 6 nodes because CTest issues `srun -n 6` command.

```
#SBATCH -N 6
```

`scrontab` time is [in UTC](https://docs.nersc.gov/jobs/workflow/scrontab/), not PDT/PST.


