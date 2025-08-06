## Environment

- Host: dbdell
- Date: 2025-08-06
- Tag:  2233c81 (main)

```
Linux dbdell 6.11.0-29-generic #29-Ubuntu SMP PREEMPT_DYNAMIC Fri
Jun 13 20:29:41 UTC 2025 x86_64 x86_64 x86_64 GNU/Linux
```

## Microbenchmarks
| variant |  nthreads |  count |  time_s |
| --- | --- | --- | --- |
| .micro | 1 | 1000000000 | 9.32 |
| .micro2 | 1 | 1000000000 | 9.61 |
| .micro3 | 1 | 1000000000 | 18.48 |

## LevelDB
| variant |  time_s |  count |  count_1 |
| --- | --- | --- | --- |
| .baseline |  10.000 | 71449220 | 71449220 |
| .tsan |  10.000 | 3795277 | 3795277 |
| .tsano |  10.000 | 28448237 | 28448237 |
| .core |  10.000 | 29364772 | 29364772 |
| .intercept |  10.000 | 8079394 | 8079394 |
| .self |  10.000 | 3181422 | 3181422 |
| .bundle |  10.000 | 2792029 | 2792029 |
| .box |  10.000 | 4677804 | 4677804 |
