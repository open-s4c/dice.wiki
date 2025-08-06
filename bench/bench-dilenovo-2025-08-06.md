## Environment

- Host: dilenovo
- Date: 2025-08-06
- Tag:  2233c81 ()

```
Linux dilenovo 6.6.87.2-microsoft-standard-WSL2 #1 SMP
PREEMPT_DYNAMIC Thu Jun  5 18:30:46 UTC 2025 x86_64 x86_64 x86_64
GNU/Linux
```

## Microbenchmarks
| variant |  nthreads |  count |  time_s |
| --- | --- | --- | --- |
| .micro | 1 | 1000000000 | 7.86 |
| .micro2 | 1 | 1000000000 | 8.09 |
| .micro3 | 1 | 1000000000 | 15.46 |

## LevelDB
| variant |  time_s |  count |  count_1 |
| --- | --- | --- | --- |
| .baseline |  10.000 | 70654988 | 70654988 |
| .tsano |  10.000 | 28759773 | 28759773 |
| .core |  10.000 | 29761667 | 29761667 |
| .intercept |  10.000 | 8826274 | 8826274 |
| .self |  10.000 | 3613651 | 3613651 |
| .bundle |  10.000 | 3513271 | 3513271 |
| .box |  10.000 | 4429710 | 4429710 |
