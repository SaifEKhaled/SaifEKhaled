# Saifeldeen Khaled

**Data Engineer | HPC & Scientific Computing**

MSc student in **High Performance Computing Engineering at Politecnico di Milano**, with a background in Computer Science and Big Data.

I build **data pipelines, distributed systems, and high-performance scientific applications**, with a particular interest in scalable data processing, parallel computing, and reproducible computational workflows.

My work spans **data engineering, analytics engineering, distributed systems, numerical computing, and machine learning**, combining software engineering practices with scientific and data-driven applications.

---

## Technical Stack

### Programming Languages

`Python` · `C++` · `C` · `SQL` · `JavaScript`

### Data Engineering & Analytics

`Apache Spark` · `PySpark` · `Apache Kafka` · `Apache Airflow` · `dbt` · `PostgreSQL` · `BigQuery` · `ETL/ELT` · `Data Modeling`

### High Performance & Scientific Computing

`MPI` · `OpenMP` · `SLURM` · `Singularity/Apptainer` · `deal.II` · `Trilinos` · `CMake` · `Numerical Methods` · `Parallel Algorithms`

### Machine Learning & Data Science

`TensorFlow` · `Keras` · `Scikit-learn` · `Pandas` · `NumPy` · `Geospatial Analysis` · `Time-Series Forecasting`

### Infrastructure & DevOps

`Docker` · `GitHub Actions` · `CI/CD` · `Git` · `Linux`

---

## Selected Projects

### Energy Analytics with dbt

**PostgreSQL · dbt · Python · Docker · GitHub Actions · Metabase**

End-to-end analytics engineering pipeline simulating electricity-demand data for ten Italian regions.

* Designed a layered `raw → staging → intermediate → marts` architecture.
* Implemented a dimensional star-schema data model.
* Built **19 automated data-quality tests**, including a custom business-rule test.
* Implemented CI pipelines that rebuild and validate the warehouse on every push.
* Generated and deployed interactive dbt documentation with model lineage.
* Built a Metabase dashboard directly on top of the analytics mart.

[Repository](https://github.com/SaifEKhaled/energy-analytics-dbt) · [Live Documentation](https://saifekhaled.github.io/energy-analytics-dbt/)

---

### AstraLog-HPC — Satellite Telemetry Pipeline

**Python · Apache Kafka · SLURM · Singularity/Apptainer · Docker · CI/CD**

Distributed telemetry ingestion and processing system designed for HPC environments.

* Built a streaming telemetry pipeline using Kafka.
* Developed parallel analyzer workers with shared-state management.
* Implemented priority-based alarm processing for asynchronous workers.
* Containerized the system for reproducible HPC deployment.
* Deployed workloads on the CINECA Galileo100 supercomputer using SLURM.
* Integrated automated testing and deployment through GitHub Actions.

[Repository](https://github.com/SaifEKhaled/AstraLog-HPC)

---

### Parallel FEM Solver — 2D Acoustic Wave Equation

**C++ · MPI · OpenMP · deal.II · Trilinos · CMake · Python**

Parallel finite-element solver for the two-dimensional acoustic wave equation.

* Implemented multiple time-integration schemes including Crank–Nicolson, RK4, and Leapfrog.
* Used MPI-parallel sparse linear algebra through Trilinos.
* Implemented parallel computation with MPI and OpenMP.
* Verified second-order spatial convergence and discrete energy conservation.
* Automated convergence and CFL stability analysis with Python.
* Achieved **89.7% parallel efficiency at 2 MPI ranks** and **2.71× speedup at 4 ranks**.

[Repository](https://github.com/SaifEKhaled/ParallelProgrammingChallenge2HPC)

---

### Infrastructure Resilience & Weather Impact Analysis

**Python · SQL · Machine Learning · Geospatial Analysis**

Multi-source data analysis combining weather, internet connectivity, and satellite nightlight data to investigate regional infrastructure resilience.

* Built ETL pipelines integrating three heterogeneous datasets.
* Processed and analyzed weather, connectivity, and satellite data.
* Applied machine-learning and statistical analysis to investigate resilience patterns.
* Produced geospatial visualizations across regions and time periods.
* Co-authored a peer-reviewed publication based on the research.

[Repository](YOUR_REPOSITORY_LINK) · [Publication](YOUR_PUBLICATION_LINK)

---

## Education

**MSc — High Performance Computing Engineering**
Politecnico di Milano · Milan, Italy
Expected 2027

**BSc — Computer Science, Big Data**
Nile University · Giza, Egypt
2021–2025 · CGPA: 3.82/4 · Highest Honors

---

## Research Interests

* High Performance Computing
* Distributed Systems
* Data Engineering
* Parallel Algorithms
* Scientific Computing
* Numerical Methods
* Machine Learning for Scientific Applications
* Large-Scale Data Processing

---

## Contact

**Email:** [saifabdelmohsen@outlook.com](mailto:saifabdelmohsen@outlook.com)

**LinkedIn:** [Saifeldeen Khaled](https://www.linkedin.com/in/saifeldenkhaled/)

**Location:** Milan, Italy
