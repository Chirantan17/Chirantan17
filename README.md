# Hi, I'm Chirantan Ghosh

Computer Science graduate student at **BITS Pilani, Hyderabad**, focused on **systems programming, distributed systems, and database internals**. I build high-performance C++20 engines, fault-tolerant key-value stores, and PostgreSQL/PostGIS backends.

---

### 🛠️ Technical Toolkit

- **Languages:** C++ (C++17/20), C, Python, SQL
- **Systems & Distributed:** Linux / POSIX (TCP Sockets, Threads), AVX2/FMA SIMD, OpenMP, `perf`, CMake, Vector Clocks, Chandy-Lamport, 2PL, Docker, GitHub Actions
- **Databases & AI Infra:** PostgreSQL, PostGIS (GiST/BRIN, Range Partitioning, MVCC, `pgvector`), Vector Search (MP-LSH, HNSW/Vamana Graphs), FastAPI, Scikit-Learn
- **Core CS:** Data Structures & Algorithms, Operating Systems, Advanced Computer Architecture, Distributed Systems, Computer Networks, DBMS

---

### 🚀 Featured Projects

- **[Adaptive-LSH-Graph-ANN (v1.1.0)](https://github.com/Chirantan17/Adaptive-LSH-Graph-ANN)** · [Live Demo](https://chirantan17.github.io/Adaptive-LSH-Graph-ANN/)  
  *C++20, AVX2/FMA SIMD, OpenMP, CMake, Linux perf, Docker (GHCR), GitHub Actions*  
  Single-layer, cache-aligned (`alignas(64)`, 128-byte nodes) C++20 proximity graph with 64 global hubs, RNG diversity pruning, mean-centered MP-LSH entry routing, and AVX2/FMA L2 kernels (`l2_sq_avx2`). On **SIFT1M** (1M×128D, `ef_build=200`): **35.6% faster build** than `hnswlib` (`331.5 s` vs. `515.0 s`), **12.6% lower p99 latency** at `ef=256` (`1,376.6 µs` vs. `1,574.8 µs`), **27.1k QPS@16T**, and **0.886 R@10** (`ef=512`). Scaled to **GIST1M** (1M×960D, **0.663 R@10** at `ef=512`) with WSL2 `perf stat` profiling, 12/12 reproducibility suite, and CI/CD.

- **[CausalKV-Distributed-Store](https://github.com/Chirantan17/CausalKV-Distributed-Store)**  
  *C++20, POSIX TCP Sockets, Vector Clocks, Chandy-Lamport, 2PL, WAL*  
  Multi-node replicated transactional KV store implementing Vector Timestamps for causal ordering and conflict detection, Chandy-Lamport asynchronous checkpointing with WAL crash recovery, and multi-key 2PL with distributed Chandy-Misra-Haas deadlock detection.

- **[Spatio-Temporal Logistics Engine](https://github.com/Chirantan17/Spatio-Temporal-Logistics-Engine)**  
  *PostgreSQL, PostGIS, GiST/BRIN, Range Partitioning, Python*  
  Hot/cold tiered delivery backend with weekly range partitioning (`0.533 ms` pruning), BRIN (`96 kB`) vs. B-Tree (`4352 kB`) indexing, and 60-worker concurrency benchmarks where `FOR UPDATE SKIP LOCKED` hit **318.1 tx/sec** with zero double-dispatches or retries.

- **[Hybrid Vector Metadata Retrieval](https://github.com/Chirantan17/hybrid-vector-metadata-retrieval)**  
  *Python, PostgreSQL 16 (`pgvector`), FastAPI, all-MiniLM-L6-v2*  
  Hybrid semantic and metadata retrieval engine indexing 1M Wikipedia chunks with `halfvec(384)` HNSW indexing (`m=16, ef_construction=64`), benchmarked for latency and recall.

---

### 📊 GitHub Activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Chirantan17&theme=tokyonight&hide_border=true" alt="GitHub Streak" />/hot//
</p>

---

### 📬 Connect With Me

- **LinkedIn:** [chirantan-ghosh-01625a242](https://www.linkedin.com/in/chirantan-ghosh-01625a242/)
- **Email:** [chirantanghosh1745@gmail.com](mailto:chirantanghosh1745@gmail.com)
