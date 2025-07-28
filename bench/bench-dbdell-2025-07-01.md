## Environment

- Host: dbdell
- Date: 2025-07-01
- Tag:  c51e566 (early-mempool-init)

```
Linux dbdell 6.11.0-26-generic #26-Ubuntu SMP PREEMPT_DYNAMIC Sat
Apr 12 11:25:41 UTC 2025 x86_64 x86_64 x86_64 GNU/Linux
```

## Microbenchmarks
| variant |  nthreads |  count |  time_s |
| --- | --- | --- | --- |
| .micro | 1 | 1000000000 | 9.07 |
| .micro2 | 1 | 1000000000 | 9.31 |
| .micro3 | 1 | 1000000000 | 24.46 |

## LevelDB
| variant |  time_s |  count |  count_1 |
| --- | --- | --- | --- |
| .baseline |  10.000 | 71420834 | 71420834 |
| .tsan |  10.000 | 3827764 | 3827764 |
| .tsano |  10.000 | 29481604 | 29481604 |
| .core |  10.000 | 29521663 | 29521663 |
| .intercept |  10.000 | 7817923 | 7817923 |
| .self |  10.000 | 4971401 | 4971401 |
