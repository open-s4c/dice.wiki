## Environment

- Host: dbdell
- Date: 2025-07-28
- Tag:  105b6d1 (simplify-dispatch-enable)

```
Linux dbdell 6.11.0-29-generic #29-Ubuntu SMP PREEMPT_DYNAMIC Fri
Jun 13 20:29:41 UTC 2025 x86_64 x86_64 x86_64 GNU/Linux
```

## Microbenchmarks
| variant |  nthreads |  count |  time_s |
| --- | --- | --- | --- |
| .micro | 1 | 1000000000 | 8.52 |
| .micro2 | 1 | 1000000000 | 8.78 |
| .micro3 | 1 | 1000000000 | 16.33 |

## LevelDB
| variant |  time_s |  count |  count_1 |
| --- | --- | --- | --- |
| .baseline |  10.000 | 70404355 | 70404355 |
| .tsan |  10.000 | 3836112 | 3836112 |
| .tsano |  10.000 | 29483117 | 29483117 |
| .core |  10.000 | 29505319 | 29505319 |
| .intercept |  10.000 | 9597343 | 9597343 |
| .self |  10.000 | 5707938 | 5707938 |
| .bundle |  10.000 | 3366510 | 3366510 |
| .box |  10.000 | 4564800 | 4564800 |
