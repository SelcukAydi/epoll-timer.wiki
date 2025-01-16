The `ENABLE_BENCHMARK` option can enable the benchmarks. The Google benchmark and other dependencies will be fetched automatically and compiled properly. EpolTimer library is compared with the Folly timer which is based on Epoll as well. EpollTimer outperforms its counterpart Folly Timer based on epoll with a significant gap. For example, the following result demonstrates the big difference:


```txt
Running ./EpollTimerBenchmark
Run on (16 X 5000 MHz CPU s)
CPU Caches:
  L1 Data 48 KiB (x8)
  L1 Instruction 32 KiB (x8)
  L2 Unified 1280 KiB (x8)
  L3 Unified 18432 KiB (x1)
Load Average: 1.14, 1.74, 1.42
***WARNING*** CPU scaling is enabled, the benchmark real time measurements may be noisy and will incur extra overhead.
------------------------------------------------------------------------------------------------------------------------------
Benchmark                                                                                    Time             CPU   Iterations
------------------------------------------------------------------------------------------------------------------------------
***Folly Performance with 1000000/100000/10000 and 1000 timer tasks with each 10ms expiration.***
MultiTaskScheduleBenchmarkFollyEntry/1000000/10/iterations:5/process_time/real_time       4593 ms         4592 ms            5
MultiTaskScheduleBenchmarkFollyEntry/100000/10/iterations:5/process_time/real_time         520 ms          520 ms            5
MultiTaskScheduleBenchmarkFollyEntry/10000/10/iterations:5/process_time/real_time         65.1 ms         57.4 ms            5
MultiTaskScheduleBenchmarkFollyEntry/1000/10/iterations:5/process_time/real_time          20.9 ms         11.2 ms            5

**Folly Performance with 1000000/100000/10000 and 1000 timer tasks with each random expiration up to 500ms***
MultiTaskScheduleBenchmarkFollyEntry/1000000/0/iterations:5/process_time/real_time        4515 ms         4514 ms            5
MultiTaskScheduleBenchmarkFollyEntry/100000/0/iterations:5/process_time/real_time          526 ms          525 ms            5
MultiTaskScheduleBenchmarkFollyEntry/10000/0/iterations:5/process_time/real_time           500 ms          203 ms            5
MultiTaskScheduleBenchmarkFollyEntry/1000/0/iterations:5/process_time/real_time            500 ms         66.6 ms            5

***EpollTimer Performance with 1000000/100000/10000 and 1000 timer tasks with each 10ms expiration.***
MultiTaskScheduleBenchmarkEntry/1000000/10/iterations:5/process_time/real_time             316 ms          315 ms            5
MultiTaskScheduleBenchmarkEntry/100000/10/iterations:5/process_time/real_time             21.7 ms         20.6 ms            5
MultiTaskScheduleBenchmarkEntry/10000/10/iterations:5/process_time/real_time              10.7 ms         3.03 ms            5
MultiTaskScheduleBenchmarkEntry/1000/10/iterations:5/process_time/real_time               10.4 ms        0.457 ms            5

**EpollTimer Performance with 1000000/100000/10000 and 1000 timer tasks with each random expiration up to 500ms***
MultiTaskScheduleBenchmarkEntry/1000000/0/iterations:5/process_time/real_time              499 ms          332 ms            5
MultiTaskScheduleBenchmarkEntry/100000/0/iterations:5/process_time/real_time               498 ms         82.1 ms            5
MultiTaskScheduleBenchmarkEntry/10000/0/iterations:5/process_time/real_time                498 ms         33.4 ms            5
MultiTaskScheduleBenchmarkEntry/1000/0/iterations:5/process_time/real_time                 498 ms         14.8 ms            5
```