# Dice Benchmarks

- Host: mini
- Date: 2025-06-13
- Tag:  7df617f
> Darwin mini 24.3.0 Darwin Kernel Version 24.3.0: Thu Jan  2 20:24:06 PST 2025; root:xnu-11215.81.4~3/RELEASE_ARM64_T8103 arm64

## Microbenchmarks
| variant |  nthreads |  count |  time_s |
| --- | --- | --- | --- |
| .micro | 1 | 1000000000 | 2.31 |
| .micro2 | 1 | 1000000000 | 3.00 |

## LevelDB
| variant |  time_s |  count |  count_1 |
| --- | --- | --- | --- |
| .baseline |  10.010 | 99786246 | 99786246 |
| .tsan |  10.010 | 7495858 | 7495858 |
| .tsano |  10.004 | 50937419 | 50937419 |
| .core |  10.010 | 7479272 | 7479272 |
| .intercept |  10.010 | 7374948 | 7374948 |
| .self |  10.010 | 7037626 | 7037626 |
| .bundle |  10.010 | 7377283 | 7377283 |
