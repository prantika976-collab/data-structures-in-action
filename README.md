# ⚡ Data Structures in Action

### An Algorithmic Toolkit for Efficient Data Processing

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Focus](https://img.shields.io/badge/Focus-Data%20Structures%20%26%20Algorithms-6C63FF?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge)

**Understanding algorithms by putting data structures into action.**

---

## 🚀 Overview

Data structures are the foundation of efficient computing. From managing incoming requests to validating expressions and optimising data lookup, the right data structure can make a significant difference in how a problem is solved.

**Data Structures in Action** is a collection of four independent Python implementations that explore fundamental data structures and algorithmic techniques through practical examples.

Rather than simply presenting theoretical concepts, this project demonstrates how these structures work, how their operations are implemented, and how their performance can be analysed.

### 🔍 What's inside?

- 📚 Stack-based expression validation
- 🔄 Queue-based service simulation
- 🗂️ Hash table collision resolution
- 🧪 Probabilistic membership testing using Bloom Filters

Each module includes implementation, examples, validation and explanations of its underlying algorithm.

---

## 🧩 The Four Modules

### 01 | 📚 Stack — Balanced Brackets Validator

![Stack](https://img.shields.io/badge/DATA_STRUCTURE-STACK-2563EB?style=flat-square)

A stack-based approach to checking whether brackets in an expression are correctly balanced and properly nested.

**Key concepts:**
- LIFO (Last In, First Out)
- Push and pop operations
- Matching bracket pairs
- Expression validation

📓 **Notebook:** [`expression_validation.ipynb`](expression_validation.ipynb)

---

### 02 | 🔄 Queue — Service Counter Simulation

![Queue](https://img.shields.io/badge/DATA_STRUCTURE-QUEUE-0891B2?style=flat-square)

A simulation of customers being served at a single counter, following the First In, First Out principle.

**Key concepts:**
- FIFO (First In, First Out)
- Queue operations
- Arrival and service times
- Waiting-time analysis

📓 **Notebook:** [`service_counter_simulation.ipynb`](service_counter_simulation.ipynb)

---

### 03 | 🗂️ Hash Table — Collision Resolution

![Hash Table](https://img.shields.io/badge/DATA_STRUCTURE-HASH_TABLE-7C3AED?style=flat-square)

An exploration of two collision-resolution techniques used when multiple keys map to the same hash-table position.

**Key concepts:**
- Hash functions
- Linear probing
- Double hashing
- Collision and probe analysis
- Load factor

📓 **Notebook:** [`hash_table_collision_resolution.ipynb`](hash_table_collision_resolution.ipynb)

---

### 04 | 🧪 Bloom Filter — Probabilistic Membership Testing

![Bloom Filter](https://img.shields.io/badge/DATA_STRUCTURE-BLOOM_FILTER-DB2777?style=flat-square)

A space-efficient probabilistic data structure that determines whether an element may belong to a set.

**Key concepts:**
- Bit arrays
- Multiple hash functions
- Membership queries
- False positives
- Space-efficiency trade-offs

📓 **Notebook:** [`probabilistic_membership_testing.ipynb`](probabilistic_membership_testing.ipynb)

---

## 🏗️ Project Architecture

The project is organised into four independent modules, each demonstrating a different approach to organising, processing or checking data.

```mermaid
flowchart TD
    A["⚡ Data Structures in Action"]

    A --> B["📚 Stack"]
    A --> C["🔄 Queue"]
    A --> D["🗂️ Hash Table"]
    A --> E["🧪 Bloom Filter"]

    B --> F["Balanced Brackets Validator"]
    C --> G["Service Counter Simulation"]
    D --> H["Linear Probing & Double Hashing"]
    E --> I["Probabilistic Membership Testing"]

    F --> J["Expression Validation"]
    G --> K["Waiting-Time Analysis"]
    H --> L["Collision & Probe Analysis"]
    I --> M["Efficient Membership Queries"]
```

Each module can be explored and executed independently.

---

## ⚙️ Technical Highlights

| Area | Implementation |
|:---|:---|
| Programming Language | Python |
| Development Environment | Jupyter Notebook |
| Stack | List-based stack operations |
| Queue | `collections.deque` |
| Hash Table | Linear probing and double hashing |
| Bloom Filter | Bit array and multiple hash calculations |
| Validation | Assertions and edge-case testing |
| Analysis | Time and space complexity |

### ✨ Implementation Highlights

- **Modular design:** Each implementation is organised around a clearly defined problem.
- **Input validation:** Handles invalid inputs and relevant boundary conditions.
- **Practical testing:** Includes test cases for normal operation, repeated inputs and edge cases.
- **Performance awareness:** Explores algorithmic efficiency using time and space complexity.
- **Readable documentation:** Explains the underlying concepts alongside the implementations.

---

## 📊 Algorithmic Complexity

A quick overview of the expected performance characteristics of the implemented structures:

| Module | Operation | Time Complexity |
|:---|:---|:---|
| Stack | Bracket validation | O(n) |
| Queue | Complete simulation, including arrival-time sorting | O(n log n) |
| Hash Table | Insertion | Average O(1), worst O(m) |
| Bloom Filter | Insertion / membership check | O(k) hash calculations |

**Notation:**

- `n` = input size or number of customers/elements.
- `m` = hash-table capacity.
- `k` = number of hash calculations in the Bloom Filter.

Actual performance depends on input characteristics and implementation parameters.

---

## 🛠️ Getting Started

Want to explore the implementations yourself? Follow these steps.

### 1. Clone the repository

```bash
git clone https://github.com/prantika976-collab/data-structures-in-action.git
```

### 2. Navigate to the project directory

```bash
cd data-structures-in-action
```

### 3. Install Jupyter Notebook

```bash
pip install notebook
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open any of the four notebooks and execute the cells to explore the implementation.

---

## 📁 Repository Structure

```text
data-structures-in-action/
│
├── 📓 expression_validation.ipynb
│
├── 📓 service_counter_simulation.ipynb
│
├── 📓 hash_table_collision_resolution.ipynb
│
├── 📓 probabilistic_membership_testing.ipynb
│
└── 📄 README.md
```

---

## 🎯 Project Goals

Through these implementations, this project aims to demonstrate:

- A clear understanding of core data structures.
- The ability to translate computational problems into working algorithms.
- Practical implementation and testing skills using Python.
- An understanding of algorithmic efficiency and trade-offs.
- The importance of writing structured, reusable and well-documented code.

---

## 👩‍💻 Author

**Prantika Biswas**

---

### ⭐ Four structures. Four approaches. One goal: efficient problem solving.

If you find this project useful, consider giving it a star!
