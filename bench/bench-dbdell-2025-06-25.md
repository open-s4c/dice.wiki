## Environment

- Host: dbdell
- Date: 2025-06-25
- Tag:  6cc7b5c (early-mempool-init)

```
Linux dbdell 6.11.0-26-generic #26-Ubuntu SMP PREEMPT_DYNAMIC Sat
Apr 12 11:25:41 UTC 2025 x86_64 x86_64 x86_64 GNU/Linux
```

## LevelDB
| variant |  time_s |  count |  count_1 |
| --- | --- | --- | --- |
| .baseline |  10.000 | 71356259 | 71356259 |
| .tsan |  10.000 | 3820001 | 3820001 |
| .tsano |  10.000 | 29400322 | 29400322 |
| .core |  10.000 | 29469185 | 29469185 |
| .intercept |  10.000 | 6742184 | 6742184 |
| .self |  10.000 | 4873979 | 4873979 |
