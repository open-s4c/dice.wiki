## Environment and Configuration

- Host:     ubuntu-24.04
- Arch:     x86_64
- OS:       Linux 6.11.0-1018-azure
- Git tag:  04e174a
- Branch:   main
- Date:     2025-09-22
- Compiler: Clang 18.1.3


## Benchmark leveldb

```
variant run real user sys
.baseline 1 0.71 0.68 0.02 
.baseline 2 0.69 0.69 0.00 
.baseline 3 0.77 0.77 0.00 
.baseline 4 0.69 0.69 0.00 
.baseline 5 0.69 0.68 0.00 
.tsan 1 13.19 13.18 0.01 
.tsan 2 13.09 13.07 0.01 
.tsan 3 13.15 13.13 0.01 
.tsan 4 13.19 13.17 0.01 
.tsan 5 13.12 13.10 0.01 
.tsano 1 2.40 2.39 0.01 
.tsano 2 2.45 2.44 0.01 
.tsano 3 2.34 2.32 0.01 
.tsano 4 2.37 2.36 0.01 
.tsano 5 2.40 2.39 0.01 
.core 1 2.37 2.34 0.03 
.core 2 2.42 2.38 0.03 
.core 3 2.52 2.48 0.03 
.core 4 2.48 2.44 0.03 
.core 5 2.43 2.39 0.03 
.intercept 1 7.61 7.57 0.03 
.intercept 2 7.49 7.45 0.03 
.intercept 3 7.41 7.38 0.03 
.intercept 4 7.61 7.57 0.03 
.intercept 5 7.56 7.51 0.03 
.self 1 19.39 19.36 0.02 
.self 2 19.81 19.78 0.03 
.self 3 19.31 19.28 0.02 
.self 4 19.70 19.66 0.03 
.self 5 19.49 19.46 0.02 
.bundle 1 18.39 18.35 0.03 
.bundle 2 18.53 18.49 0.03 
.bundle 3 18.70 18.67 0.03 
.bundle 4 18.72 18.68 0.03 
.bundle 5 18.87 18.83 0.03 
.box 1 4.87 4.83 0.03 
.box 2 4.79 4.76 0.02 
.box 3 4.92 4.89 0.03 
.box 4 4.86 4.83 0.02 
.box 5 4.76 4.73 0.03 
```

## Microbenchmarks

```
variant, nthreads, count, time_s
.micro,1,1000000000,7.51
.micro2,1,1000000000,7.79
.micro3,1,1000000000,5.44
```

## Benchmark raytracing

```
variant run real user sys
.baseline 1 6.22 6.21 0.01 
.baseline 2 6.22 6.21 0.01 
.baseline 3 6.26 6.25 0.00 
.baseline 4 6.22 6.22 0.00 
.baseline 5 6.22 6.21 0.00 
.tsan 1 48.68 48.65 0.03 
.tsan 2 49.01 48.97 0.03 
.tsan 3 48.48 48.44 0.02 
.tsan 4 50.45 50.40 0.04 
.tsan 5 48.68 48.63 0.03 
.tsano 1 33.21 33.19 0.01 
.tsano 2 33.09 33.07 0.02 
.tsano 3 33.08 33.05 0.02 
.tsano 4 33.27 33.24 0.02 
.tsano 5 33.40 33.38 0.01 
.core 1 33.16 33.11 0.04 
.core 2 33.28 33.23 0.04 
.core 3 33.19 33.14 0.04 
.core 4 34.61 34.57 0.04 
.core 5 33.19 33.16 0.03 
.intercept 1 104.84 104.78 0.04 
.intercept 2 105.12 105.06 0.04 
.intercept 3 105.98 105.93 0.04 
.intercept 4 104.96 104.91 0.05 
.intercept 5 104.91 104.85 0.04 
.self 1 265.93 265.85 0.05 
.self 2 268.22 268.14 0.06 
.self 3 267.83 267.75 0.06 
.self 4 267.76 267.68 0.05 
.self 5 267.15 267.06 0.06 
.bundle 1 262.77 262.70 0.05 
.bundle 2 261.54 261.45 0.06 
.bundle 3 261.48 261.40 0.05 
.bundle 4 262.45 262.37 0.06 
.bundle 5 265.41 265.32 0.06 
.box 1 66.50 66.45 0.04 
.box 2 66.74 66.69 0.04 
.box 3 66.92 66.88 0.04 
.box 4 66.81 66.77 0.04 
.box 5 66.73 66.68 0.04 
```

## Benchmark scratchapixel

```
variant run real user sys
```
