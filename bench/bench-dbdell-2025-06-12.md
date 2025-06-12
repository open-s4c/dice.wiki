# Dice Benchmarks

- Host: dbdell
- Date: 2025-06-12
- Tag:  0b97d20
> Linux dbdell 6.11.0-26-generic #26-Ubuntu SMP PREEMPT_DYNAMIC Sat Apr 12 11:25:41 UTC 2025 x86_64 x86_64 x86_64 GNU/Linux


## Microbenchmarks
| variant |  nthreads |  count |  time_s |
| --- | --- | --- | --- |
| .micro | 1 | 1000000000 | 9.59 |
| .micro2 | 1 | 1000000000 | 8.59 |
| .micro3 | 1 | 1000000000 | 13.76 |

## LevelDB
| variant |  time_s |  count |  count_1 |
| --- | --- | --- | --- |
| .baseline |  10.000 | 71384876 | 71384876 |
| .tsan |  10.000 | 3718679 | 3718679 |
| .tsano |  10.000 | 28982209 | 28982209 |
| .core |  10.000 | 28214336 | 28214336 |
| .intercept |  10.000 | 10785081 | 10785081 |
| .self |  10.000 | 5880476 | 5880476 |
| .bundle |  10.000 | 27652334 | 27652334 |
| .fastch |  10.000 | 5938133 | 5938133 |
