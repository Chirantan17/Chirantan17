# Hi, I'm Chirantan Ghosh

Computer Science graduate student at **BITS Pilani, Hyderabad**, focused on **systems programming, distributed systems, and database internals**. I build high-performance C++20 engines, fault-tolerant key-value stores, and PostgreSQL/PostGIS backends.

---

### 🛠️ Technical Toolkit

- **Languages:** C++ (C++17/20), C, Python, SQL
- **Systems & Distributed:** Linux / POSIX (TCP Sockets, Threads), AVX2/FMA SIMD, OpenMP, CMake, Vector Clocks, Chandy-Lamport, 2PL, Docker, GitHub Actions
- **Databases & AI Infra:** PostgreSQL, PostGIS (GiST/BRIN, Range Partitioning, MVCC, `pgvector`), Vector Search (MP-LSH, HNSW), FastAPI, Scikit-Learn
- **Core CS:** Data Structures & Algorithms, Operating Systems, Advanced Computer Architecture, Distributed Systems, Computer Networks, DBMS

---

### 🚀 Featured Projects

- **[Multi-Probe Locality-Sensitive Hashing](https://github.com/Chirantan17/Multi-Probe-Locality-Sensitive-Hashing)**  
  *C++20, AVX2 SIMD, OpenMP, CMake, SimHash*  
  High-performance approximate nearest neighbor (ANN) vector search engine using cost-ranked perturbation routing, 32-byte aligned memory, and AVX2 intrinsics (`_mm256_fmadd_ps`)—achieving up to **4.3x speedup** over brute force while cutting index memory by **80%**.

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
  <img src="https://streak-stats.demolab.com?user=Chirantan17&theme=tokyonight&hide_border=true" alt="GitHub Streak" />
</p>

---

### 📬 Connect With Me

- **LinkedIn:** [chirantan-ghosh-01625a242](https://www.linkedin.com/in/chirantan-ghosh-01625a242/)
- **Email:** [chirantanghosh1745@gmail.com](mailto:chirantanghosh1745@gmail.com)
