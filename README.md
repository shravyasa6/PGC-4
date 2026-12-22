# Experiment 4: Cache Coherence Protocols and NUMA Memory Performance

## 1. Introduction

This experiment explores the impact of cache coherence protocols, cache-line organization, false sharing, and NUMA memory placement on multi-core system performance.

The experiment combines a two-core cache coherence simulator implementing MSI, MESI, and MOESI protocols with practical OpenMP benchmarks on Ubuntu Linux. It evaluates cache traffic, memory writebacks, counter alignment, and memory bandwidth under different execution configurations.

## 2. Objectives

- Study and compare MSI, MESI, and MOESI cache coherence protocols.
- Understand cache states, invalidations, bus transactions, and cache-to-cache transfers.
- Measure the performance impact of false sharing between multiple threads.
- Compare adjacent and cache-line-padded counter layouts.
- Analyze NUMA memory placement and local memory access performance.
- Evaluate the effect of CPU and memory binding using `numactl`.

## 3. Concepts Studied

### 3.1 Cache Coherence Protocols

Cache coherence ensures that multiple processor cores maintain a consistent view of shared memory.

The experiment implements three protocols:

- **MSI:** Uses Modified, Shared, and Invalid states.
- **MESI:** Adds the Exclusive state to reduce unnecessary bus traffic.
- **MOESI:** Introduces the Owned state, allowing dirty cache data to be shared between cores without an immediate DRAM writeback.

### 3.2 False Sharing

False sharing occurs when different threads modify separate variables that happen to occupy the same cache line.

Since coherence operates at the cache-line level, updates by one thread can invalidate the cache line held by another thread.

Two memory layouts were compared:

- **Adjacent layout:** Thread counters are stored next to each other.
- **Padded layout:** Each counter is separated by 64 bytes, reducing cache-line contention.

### 3.3 NUMA Memory Placement

Non-Uniform Memory Access (NUMA) means that memory access time can vary depending on the location of memory relative to the processor.

Linux uses a first-touch policy to determine memory placement. The `numactl` utility was used to bind CPU execution and memory allocation to NUMA node 0.

## 4. Implementation Details

The experiment contains a cache coherence simulator and three C benchmark programs.

| Component | Source file | Description |
|---|---|---|
| Coherence Simulator | `src/coherence_sim.py` | Simulates MSI, MESI, and MOESI protocols |
| False Sharing Benchmark | `src/false_sharing.c` | Compares adjacent and padded counters |
| NUMA Memory Benchmark | `src/numa_sweep.c` | Performs a 512 MB memory sweep |
| Combined Benchmark | `src/compare_numa.c` | Runs false-sharing and NUMA tests |
| Build Configuration | `src/Makefile` | Compiles C programs using GCC and OpenMP |

## 5. Experimental Results

### 5.1 Cache Coherence Simulation

The simulator was executed for 1,000 iterations, representing 4,000 memory operations.

| Layout | Protocol | Bus Transactions | Invalidations | DRAM Writebacks | C2C Transfers |
|---|---|---:|---:|---:|---:|
| Adjacent | MSI | 4000 | 1999 | 1999 | 0 |
| Adjacent | MESI | 3999 | 1999 | 1999 | 0 |
| Adjacent | MOESI | 3999 | 1999 | 0 | 1999 |
| Padded | MSI | 4 | 0 | 0 | 0 |
| Padded | MESI | 2 | 0 | 0 | 0 |
| Padded | MOESI | 2 | 0 | 0 | 0 |

**Observation:** MOESI eliminates DRAM writebacks in the adjacent-layout simulation by using the Owned state and cache-to-cache transfers. Padding significantly reduces bus traffic.

### 5.2 False Sharing Benchmark

The benchmark performed 100,000,000 counter increments using different thread counts.

| Layout | Threads | Run 1 Time | Run 2 Time |
|---|---:|---:|---:|
| Adjacent | 1 | 0.0262 s | 0.0256 s |
| Padded | 1 | 0.0235 s | 0.0217 s |
| Adjacent | 2 | 0.0222 s | 0.0154 s |
| Padded | 2 | 0.0178 s | 0.0149 s |
| Adjacent | 4 | 0.0179 s | 0.0191 s |
| Padded | 4 | 0.0129 s | 0.0103 s |

**Observation:** In Run 2, the adjacent layout became slower when increasing from 2 to 4 threads. The padded layout achieved a 1.85× speedup over the adjacent layout at 4 threads.

### 5.3 NUMA Memory Sweep

The benchmark processed 512 MB of memory over four passes, resulting in 2.0 GB of total reads.

| Configuration | Threads | Execution Time | Bandwidth |
|---|---:|---:|---:|
| Default placement | 1 | 0.1134 s | 17.64 GB/s |
| Default placement | 2 | 0.1080 s | 18.52 GB/s |
| Default placement | 1 | 0.1154 s | 17.33 GB/s |
| Default placement | 2 | 0.1097 s | 18.23 GB/s |
| Node 0 bound | 1 | 0.1027 s | 19.47 GB/s |
| Node 0 bound | 2 | 0.0526 s | 38.02 GB/s |

**Observation:** Binding CPU execution and memory allocation to NUMA node 0 improved the measured memory bandwidth, reaching 38.02 GB/s with two threads.

## 6. Performance Analysis

The experimental results highlight three important findings:

1. **MOESI reduces memory writebacks:** The Owned state allows a core to provide modified data directly to another core through cache-to-cache transfers.
2. **Padding reduces false sharing:** Separating counters onto different cache lines reduces invalidation traffic and improves multi-thread performance.
3. **NUMA affinity improves memory access:** Local CPU and memory placement can improve memory bandwidth by reducing remote memory access overhead.

## 7. Performance Visualizations

The generated charts and screenshots are stored in the repository.

- Cache coherence bus transactions and memory traffic.
- False-sharing execution time and padded speedup.
- NUMA memory bandwidth comparison.
- Consolidated four-panel performance dashboard.

## 8. Repository Structure

```text
Experiment_4/
│
├── docs/
│   └── Exp_4_Cache_Coherence_NUMA.pdf
│
├── images/
│   └── Terminal screenshots
│
├── graphs/
│   └── Performance charts and dashboard
│
├── scripts/
│   └── generate_charts.py
│
├── src/
│   ├── coherence_sim.py
│   ├── false_sharing.c
│   ├── numa_sweep.c
│   ├── compare_numa.c
│   └── Makefile
│
├── README.md
└── .gitignore
```

## 9. Build and Execution

Compile the C benchmark programs:

```bash
cd Experiment_4/src
make all
```

Run the coherence simulator:

```bash
python3 coherence_sim.py 1000
```

Run the false-sharing tests:

```bash
OMP_NUM_THREADS=2 ./false_sharing adjacent
OMP_NUM_THREADS=2 ./false_sharing padded
```

Run the NUMA memory benchmark:

```bash
OMP_NUM_THREADS=2 numactl --cpunodebind=0 --membind=0 ./numa_sweep
```

Execute the combined benchmark:

```bash
./compare_numa
```

Generate the performance charts:

```bash
cd ..
python3 scripts/generate_charts.py
```

## 10. Conclusion

This experiment demonstrates how cache coherence protocols and memory organization influence parallel program performance.

The simulation showed that MOESI can avoid unnecessary DRAM writebacks through cache-to-cache transfers. The false-sharing benchmark demonstrated that 64-byte padding helps reduce cache-line contention and improves scalability. The NUMA benchmark showed that binding CPU execution and memory allocation to a local node can increase memory bandwidth.

Overall, the experiment provides practical insight into cache coherence, memory contention, and NUMA-aware optimization in multi-core systems.
