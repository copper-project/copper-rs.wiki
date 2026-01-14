Those are the results from the Copper Caterpillar benchmark, stress testing the latency overhead of robotics middleware.

Conditions: if possible the framework needs to deterministically log every single task output.

## Copper [Full determinism]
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


## ROS2 Jazzy [Non-deterministic logging]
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


## dora-rs [No determinism]
```
Task            Min         Max        Mean     Stddev     Jitter  Max Jitter
src       12.473 us  138.856 us   27.583 us   7.937 us   7.367 us  113.012 us
ct-0      23.050 us  232.393 us   38.916 us   9.426 us   7.147 us  200.693 us
gpio-0    23.410 us  229.243 us   36.884 us   7.607 us   6.006 us  188.513 us
ct-1      24.230 us  230.773 us   38.940 us   7.827 us   5.925 us  198.453 us
gpio-1    22.691 us  221.653 us   37.871 us   7.613 us   6.271 us  188.073 us
ct-2      25.291 us  231.763 us   40.015 us   7.644 us   6.093 us  189.803 us
gpio-2    21.540 us  185.332 us   38.238 us   8.569 us   6.510 us  145.932 us
ct-3      25.751 us  186.022 us   40.595 us   8.568 us   6.522 us  140.741 us
gpio-3    22.191 us  192.583 us   38.282 us   9.192 us   6.693 us  158.373 us
ct-4      24.830 us  198.073 us   40.413 us   9.129 us   6.601 us  162.022 us
gpio-4    22.541 us  191.303 us   37.903 us   8.023 us   6.480 us  157.532 us
ct-5      24.730 us  194.512 us   40.259 us   8.250 us   6.428 us  153.441 us
gpio-5    21.250 us  182.382 us   37.718 us   8.061 us   6.490 us  152.132 us
ct-6      24.121 us  157.732 us   39.902 us   7.953 us   6.458 us  121.792 us
gpio-6    20.870 us  139.071 us   37.288 us   7.741 us   6.436 us  108.250 us
ct-7      23.641 us  142.061 us   39.581 us   8.026 us   6.685 us  112.720 us
gpio-7    22.860 us  395.534 us   38.793 us   9.949 us   6.704 us  352.914 us
End2End  262.093 us  737.848 us  357.926 us  43.518 us  30.188 us  377.285 us
```


## Horus [Deterministic]
```
Task            Min         Max        Mean     Stddev     Jitter  Max Jitter
src        1.220 us   27.061 us    8.272 us   4.609 us   4.063 us   24.080 us
ct-0       9.721 us  146.672 us   46.122 us  21.992 us  20.485 us  127.672 us
gpio-0     8.030 us   57.831 us   15.542 us   4.239 us   3.148 us   48.431 us
ct-1      15.890 us   88.622 us   29.116 us   6.739 us   5.514 us   71.131 us
gpio-1     7.650 us   29.750 us   13.091 us   3.017 us   2.645 us   18.889 us
ct-2      15.470 us   63.011 us   31.515 us   8.953 us   7.282 us   31.550 us
gpio-2     7.320 us   23.930 us   12.511 us   2.303 us   2.220 us   12.500 us
ct-3      14.650 us   39.570 us   25.065 us   4.301 us   4.245 us   16.880 us
gpio-3    15.110 us   49.191 us   26.559 us   5.274 us   4.954 us   25.340 us
ct-4       8.290 us   37.240 us   16.010 us   4.254 us   2.972 us   25.350 us
gpio-4    13.740 us   41.741 us   23.890 us   4.413 us   4.082 us   21.011 us
ct-5      21.210 us   59.641 us   36.434 us   6.586 us   6.296 us   27.211 us
gpio-5     7.570 us   19.650 us   12.732 us   2.223 us   2.207 us    7.891 us
ct-6      15.511 us   50.881 us   27.572 us   6.017 us   5.496 us   21.660 us
gpio-6    14.800 us   50.081 us   26.643 us   5.679 us   4.614 us   21.921 us
ct-7       7.930 us   16.660 us   13.347 us   2.195 us   2.164 us    7.150 us
gpio-7    14.060 us   48.521 us   25.491 us   5.824 us   4.777 us   22.411 us
End2End  130.702 us  429.196 us  252.409 us  55.615 us  54.088 us  289.394 us
```

