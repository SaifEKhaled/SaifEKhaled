# Saifeldeen Khaled

**Data Engineer · HPC & Scientific Computing**

MSc student in **High Performance Computing Engineering @ Politecnico di Milano**.

I build systems at the intersection of **data engineering and high-performance computing** — from distributed data pipelines and streaming systems to numerical and parallel scientific applications.

Currently interested in **distributed systems, scalable data processing, numerical computing, and performance optimization**.

Open to HPC and data engineering roles and internships (EU, UK, remote).

---

## `TECH STACK`

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square\&logo=python\&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square\&logo=cplusplus\&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square\&logo=c\&logoColor=black)
![CUDA](https://img.shields.io/badge/CUDA-76B900?style=flat-square\&logo=nvidia\&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square\&logo=postgresql\&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square\&logo=javascript\&logoColor=black)

**Data Engineering**

![Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat-square\&logo=apachespark\&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square\&logo=apachekafka\&logoColor=white)
![Airflow](https://img.shields.io/badge/Airflow-017CEE?style=flat-square\&logo=apacheairflow\&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square\&logo=dbt\&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square\&logo=postgresql\&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square\&logo=duckdb\&logoColor=black)

**HPC & Scientific Computing**

![MPI](https://img.shields.io/badge/MPI-555555?style=flat-square)
![OpenMP](https://img.shields.io/badge/OpenMP-555555?style=flat-square)
![SLURM](https://img.shields.io/badge/SLURM-555555?style=flat-square)
![deal.II](https://img.shields.io/badge/deal.II-555555?style=flat-square)
![Trilinos](https://img.shields.io/badge/Trilinos-555555?style=flat-square)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square\&logo=cmake\&logoColor=white)

**Infrastructure**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square\&logo=docker\&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square\&logo=githubactions\&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square\&logo=linux\&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square\&logo=git\&logoColor=white)

---

## `PROJECTS`

**[wavegpu](https://github.com/SaifEKhaled/wavegpu)**: GPU wave propagation and seismic imaging (C++17, CUDA, MPI).
Seven CUDA stencil kernels, the fastest at 98% of DRAM bandwidth; fp16 storage at 1.7x
that; MPI domain decomposition bit-identical to one process; CPML boundaries; reverse-time
migration of Marmousi with shots spread over ranks/GPUs; SLURM scripts.

**[hpc-energy](https://github.com/SaifEKhaled/hpc-energy)**: ELT pipeline and analytics on
real supercomputer power data (Python, DuckDB, dbt, Airflow, Postgres, LightGBM).
231k jobs and 65M power samples from Marconi100; models that predict a job's power and
runtime at submission; a power-capped scheduler replay where the predictions cut queue
waits 36x, and another 2.5x through backfill.

**[hpc-telemetry-streaming](https://github.com/SaifEKhaled/hpc-telemetry-streaming)**: exactly-once
streaming of cluster power telemetry (Kafka, Spark Structured Streaming, Postgres, Parquet).
A real week of Marconi100 data (3.7M samples) replayed with late, duplicate and malformed
messages; watermarking, dedupe, dead letters, power-cap alerts; a CI test kills the stream
mid-run and checks every number against a batch recompute after the restart.

**[pulse](https://github.com/SaifEKhaled/pulse)**: time-series storage engine for HPC
cluster telemetry, built from scratch in C++20, with jobs as first-class citizens.
WAL with crash recovery, Gorilla-compressed columnar segments (1.84 bytes/point on real
telemetry), compaction, retention; tested under ASan, UBSan and TSan. *(with a friend; I own the storage engine)*

**[energy-analytics-dbt](https://github.com/SaifEKhaled/energy-analytics-dbt)**: dbt +
PostgreSQL ELT on real Italian grid data (ENTSO-E): six bidding zones, 2015-2020, load,
forecasts, prices, solar and wind. Star schema, incremental model, contracts, 37 data tests
that caught real source errors, CI from the raw download, hosted docs.

---
## `PUBLICATION`

**Assessing the Impact of Extreme Weather on Infrastructure Resilience**

First-author peer-reviewed research investigating the relationship between extreme weather events and infrastructure resilience using data-driven analysis.

[ResearchGate](https://www.researchgate.net/publication/395813105_Assessing_the_Impact_of_Extreme_Weather_on_Infrastructure_Resilience)

---

## `EDUCATION`

**MSc High Performance Computing Engineering**
Politecnico di Milano · 2025–2027

**BSc Computer Science — Big Data**
Nile University · 2021–2025 · **3.82/4 · Highest Honors**

---

## `CONTACT`

📍 Milan, Italy
✉️ [saifekhaled15@gmail.com](mailto:saifekhaled15@gmail.com)
🔗 [LinkedIn - Saifeldeen Khaled](https://www.linkedin.com/in/saifeldenkhaled/)
