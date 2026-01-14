Those are the results from the Copper Caterpillar benchmark, stress testing the latency overhead of robotics middleware.

Conditions: if possible the framework needs to deterministically log every single task output.

## Copper
```
Task     Min        Max         Mean   Stddev  Ø Jitter  Max Jitter
src      9 ns       16.250 µs   15 ns  17 ns   6 ns      16.240 µs
ct-0     0 ns       165.630 µs  7 ns   48 ns   5 ns      165.630 µs
gpio-0   0 ns       7.245 µs    6 ns   10 ns   4 ns      7.235 µs
ct-1     0 ns       20.766 µs   7 ns   16 ns   6 ns      20.766 µs
gpio-1   0 ns       11.942 µs   6 ns   10 ns   4 ns      11.932 µs
ct-2     0 ns       19.377 µs   7 ns   15 ns   6 ns      19.367 µs
gpio-2   0 ns       5.706 µs    6 ns   10 ns   4 ns      5.696 µs
ct-3     0 ns       15.909 µs   17 ns  18 ns   7 ns      15.889 µs
gpio-3   0 ns       8.764 µs    6 ns   9 ns    4 ns      8.754 µs
ct-4     0 ns       29.120 µs   17 ns  21 ns   7 ns      29.100 µs
gpio-4   0 ns       6.335 µs    6 ns   9 ns    4 ns      6.326 µs
ct-5     0 ns       15.930 µs   6 ns   13 ns   4 ns      15.930 µs
gpio-5   0 ns       10.043 µs   6 ns   10 ns   4 ns      10.043 µs
ct-6     0 ns       12.841 µs   17 ns  16 ns   7 ns      12.821 µs
gpio-6   0 ns       33.927 µs   16 ns  20 ns   5 ns      33.907 µs
ct-7     0 ns       55.633 µs   6 ns   22 ns   4 ns      55.623 µs
gpio-7   0 ns       29.910 µs   6 ns   13 ns   4 ns      29.901 µs

End2End  200 ns     165.930 µs  269 ns 111 ns  29 ns     165.651 µs
```


## ROS2 Jazzy.
``` 
Task            Min         Max       Mean      Stddev     Jitter  Max Jitter
  src        5.460 us   21.790 us  14.099 us    4.173 us   4.198 us   13.190 us
  ct-0       7.520 us   49.600 us  29.072 us   12.604 us   7.505 us   24.061 us
  gpio-0        10 ns       50 ns      31 ns       11 ns      11 ns       20 ns
  ct-1      11.710 us   34.420 us  20.132 us    7.503 us   6.819 us   21.090 us
  gpio-1        30 ns       50 ns      39 ns        8 ns       8 ns       20 ns
  ct-2       9.350 us   37.721 us  25.131 us    9.852 us   6.979 us   23.881 us
  gpio-2        20 ns       90 ns      41 ns       21 ns      25 ns       60 ns
  ct-3       5.981 us   37.481 us  21.899 us    8.878 us   6.963 us   26.421 us
  gpio-3        10 ns       80 ns      42 ns       23 ns      23 ns       50 ns
  ct-4       6.440 us   38.940 us  27.459 us    9.692 us   6.069 us   27.270 us
  gpio-4        20 ns       50 ns      31 ns        7 ns       8 ns       30 ns
  ct-5      10.680 us   53.521 us  24.401 us   11.248 us   7.042 us   40.491 us
  gpio-5        10 ns       50 ns      28 ns       10 ns       8 ns       20 ns
  ct-6       6.990 us   37.771 us  23.076 us    8.659 us   5.643 us   19.719 us
  gpio-6        20 ns       50 ns      33 ns        8 ns       6 ns       20 ns
  ct-7       8.200 us   34.681 us  17.586 us    8.328 us   6.202 us   25.721 us
  gpio-7        20 ns       90 ns      43 ns       21 ns      17 ns       60 ns
  End2End  531.307 us  372.774 ms  64.145 ms  116.788 ms  28.675 ms   99.990 ms
```

## Horus 
```
Task            Min         Max        Mean     Stddev     Jitter  Max Jitter
src        4.110 us   70.151 us   36.467 us  15.213 us   9.616 us   48.771 us
ct-0       2.160 us   15.030 us    6.103 us   1.648 us   1.262 us   10.690 us
gpio-0       690 ns    8.330 us    1.717 us     654 ns     439 ns    7.290 us
ct-1       1.820 us    5.470 us    3.907 us     893 ns     777 ns    2.490 us
gpio-1       650 ns   13.011 us    1.515 us   1.014 us     506 ns   12.071 us
ct-2       2.240 us   29.201 us   12.765 us   3.607 us   2.143 us   14.941 us
gpio-2       670 ns    2.450 us    1.324 us     314 ns     285 ns    1.230 us
ct-3       1.730 us   11.970 us    3.703 us   1.193 us     876 ns    9.360 us
gpio-3       760 ns   21.980 us    8.476 us   2.863 us   1.783 us   12.760 us
ct-4       1.730 us   16.931 us    3.718 us   1.371 us     870 ns   14.581 us
gpio-4       650 ns   14.131 us    1.650 us   1.098 us     547 ns   13.091 us
ct-5       1.690 us    5.260 us    3.163 us     598 ns     530 ns    2.680 us
gpio-5       831 ns   20.720 us    8.472 us   2.759 us   1.464 us   11.700 us
ct-6       1.790 us   31.681 us    3.584 us   2.280 us     929 ns   28.401 us
gpio-6       640 ns    4.360 us    1.342 us     388 ns     303 ns    2.920 us
ct-7       1.210 us   12.200 us    2.543 us     964 ns     625 ns    9.560 us
gpio-7       660 ns   27.001 us    1.405 us   2.001 us     575 ns   25.881 us
End2End  170.973 us  422.748 us  306.218 us  52.525 us  42.404 us  166.743 us
```