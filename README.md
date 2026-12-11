# Virtual Memory Page Replacement Simulator

An interactive, single-file simulator for the classic page replacement policies: **FIFO, LRU, OPT and Clock (Second Chance)**. It tracks **dirty bits** and charges a cost for every miss and write-back. With it you can see *how many* faults a policy causes and also *how much time* those faults cost.

No installation, build step or internet connection is needed. Open `index.html` in any modern browser.

## Features

- **Four policies:**
  - FIFO
  - LRU
  - OPT (Bélády's optimal, which looks ahead in the reference string)
  - Clock / Second Chance (with reference bits and a moving hand)
- **Read / write references.** Each reference is `page:op`, for example `7:R 0:W`. A write marks the page dirty, and evicting a dirty page costs an extra write-back.
- **Step-by-step trace table.** For every reference it shows hit or fault, the victim page, whether a write-back happened, and the frame contents with each page's clean/dirty state. For Clock it also shows the reference bits and the hand position.
- **Cost accounting:**
  - Hits, faults, evictions, dirty write-backs and dirty pages still resident at the end.
  - Total modeled time and average time per reference.
- **Preset workloads,** including a classic demonstration of Bélády's anomaly.

## Cost model

```
Total time = N · m  +  F · T_in  +  D · T_out
```

| Symbol | Meaning | Value |
|---|---|---|
| N | number of references | from input |
| F | page faults (each one reads a page in) | simulated |
| D | dirty pages written back on eviction | simulated |
| m | memory access time | 1 µs |
| T_in | page-in time | 10,000 µs |
| T_out | page-out (write-back) time | 10,000 µs |

Example for Workload A under FIFO with 3 frames: 20 · 1 + 15 · 10,000 + 6 · 10,000 = **210,020 µs**.

## Sample results

**Workload A, 3 frames.** Mixed reads and writes over 20 references:

```
7:R 0:W 1:R 2:W 0:R 3:R 0:W 4:R 2:R 3:W 0:R 3:R 2:W 1:R 2:R 0:R 1:W 7:R 0:R 1:R
```

| Policy | Hits | Faults | Dirty write-backs |
|---|---:|---:|---:|
| FIFO | 5 | 15 | 6 |
| LRU | 8 | 12 | 4 |
| Clock | 6 | 14 | 5 |
| OPT | 11 | 9 | 3 |

OPT is the lower bound, LRU comes closest to it, and Clock sits between FIFO and LRU.

**Workload B: Bélády's anomaly.**

```
1 2 3 4 1 2 5 1 2 3 4 5   (all reads)
```

| Policy | Frames | Faults |
|---|---:|---:|
| FIFO | 3 | 9 |
| FIFO | 4 | **10** |

Adding a frame makes FIFO *worse*. This can never happen with stack algorithms like LRU and OPT.

The full step-by-step traces for all six runs are in [`examples/sample-traces.txt`](examples/sample-traces.txt).

## Input format and limits

- **Frames:** 1–64.
- **Reference string:** space-separated `page:op` tokens. Pages are 0–999, `op` is `R` or `W`, and the string can hold up to 256 references.
- **Scope:** a single process with fixed transfer costs. Dirty pages still resident at the end are reported but not flushed.

## Tech

Plain HTML, CSS and JavaScript in a single file, with no dependencies.
