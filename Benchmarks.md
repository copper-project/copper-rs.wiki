Those are the results from the Copper Caterpillar benchmark, stress testing the latency overhead of robotics middleware.

Conditions: if possible the framework needs to deterministically log every single task output.


## Copper [Full determinism]
```
Task          Min           Max         Mean       Stddev     Jitter      Max Jitter
src           9 ns         23.041 µs    13 ns      19 ns      5 ns        23.031 µs
ct-0          0 ns         16.193 µs     6 ns      13 ns      4 ns        16.193 µs
gpio-0        0 ns         34.756 µs     6 ns      14 ns      4 ns        34.755 µs
ct-1          0 ns         35.496 µs     6 ns      16 ns      4 ns        35.496 µs
gpio-1        0 ns         15.233 µs     6 ns      11 ns      4 ns        15.233 µs
ct-2          0 ns         20.621 µs     6 ns      15 ns      4 ns        20.611 µs
gpio-2        0 ns         14.514 µs     6 ns      10 ns      4 ns        14.514 µs
ct-3          0 ns         26.080 µs     6 ns      15 ns      4 ns        26.071 µs
gpio-3        0 ns          7.008 µs     6 ns       9 ns      4 ns         6.998 µs
ct-4          0 ns         33.777 µs     6 ns      16 ns      4 ns        33.776 µs
gpio-4        0 ns         14.244 µs     6 ns      10 ns      4 ns        14.244 µs
ct-5          0 ns         18.352 µs     6 ns      15 ns      4 ns        18.342 µs
gpio-5        0 ns         17.163 µs     6 ns      12 ns      4 ns        17.153 µs
ct-6          0 ns         34.556 µs     6 ns      14 ns      4 ns        34.556 µs
gpio-6        0 ns         16.063 µs     6 ns      11 ns      4 ns        16.063 µs
ct-7          0 ns         38.995 µs     6 ns      17 ns      4 ns        38.986 µs
gpio-7        0 ns         28.249 µs     6 ns      14 ns      4 ns        28.240 µs
End2End     200 ns         39.215 µs   218 ns      73 ns      7 ns        38.995 µs
```
Ran with:
```bash
cd examples/cu_caterpillar
cargo build --profile screaming
sudo chrt -f 80 ../../target/screaming/cu-caterpillar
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

