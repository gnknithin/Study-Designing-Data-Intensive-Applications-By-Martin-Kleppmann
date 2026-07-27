# Study Guide: Designing Data-Intensive Applications
> **Author:** Martin Kleppmann  
> **Facilitator Notes, Architectural Diagrams & Concept Deconstructions**

Welcome to the study repository for *Designing Data-Intensive Applications* (DDIA). This repository houses incremental, transparent deconstructions of core data systems principles, Mermaid.js diagrams, and deep dives into high-availability architectures.

---

## 🗺️ High-Level Roadmap & Navigation

Work in this repository is delivered incrementally through feature branches and Pull Requests.

### 🏛️ Part I: Foundations of Data Systems
Fundamental building blocks behind all data storage and processing systems.

* 📖 **[Chapter 1: Reliable, Scalable, and Maintainable Applications](./ch01-foundations/README.md)** *(In Progress)*
* 📖 **Chapter 2: Data Models and Query Languages** *(Upcoming)*
* 📖 **Chapter 3: Storage and Retrieval** *(Upcoming)*
* 📖 **Chapter 4: Encoding and Evolution** *(Upcoming)*

---

### 🌐 Part II: Distributed Data
The trade-offs and mechanics of data spread across multiple machines.

* 📖 **Chapter 5: Replication** *(Upcoming)*
* 📖 **Chapter 6: Partitioning** *(Upcoming)*
* 📖 **Chapter 7: Transactions** *(Upcoming)*
* 📖 **Chapter 8: The Trouble with Distributed Systems** *(Upcoming)*
* 📖 **Chapter 9: Consistency and Consensus** *(Upcoming)*

---

### 🔄 Part III: Derived Data
Systems constructed from multiple heterogeneous data stores and processing pipelines.

* 📖 **Chapter 10: Batch Processing** *(Upcoming)*
* 📖 **Chapter 11: Stream Processing** *(Upcoming)*
* 📖 **Chapter 12: The Future of Data Systems** *(Upcoming)*

---

## ⚙️ How We Work (Git Workflow)

1. **`main`** is our published, stable baseline.
2. Active work takes place on the **`dev`** branch.
3. Every chapter deconstruction or issue fix is built on its own branch (e.g., `ch01-foundations` or `issue-01-tail-latency`) and merged into `dev` via Pull Request before reaching `main`.

---

## 💬 Discussions & Community Issues

Have a question, feedback, or want to challenge a design choice? Feel free to open an **Issue** to kick off a discussion!