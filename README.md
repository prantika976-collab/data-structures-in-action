# ⚡ Data Structures in Action

### An Algorithmic Toolkit for Efficient Data Processing

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge\&logo=python\&logoColor=white)" alt="Python"/>
&#x20; \<img src="[https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge\&logo=jupyter\&logoColor=white)" alt="Jupyter Notebook"/>
&#x20; \<img src="[https://img.shields.io/badge/Focus-Data%20Structures%20%26%20Algorithms-6C63FF?style=for-the-badge](https://img.shields.io/badge/Focus-Data%20Structures%20%26%20Algorithms-6C63FF?style=for-the-badge)" alt="Data Structures and Algorithms"/>
&#x20; \<img src="[https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge](https://img.shields.io/badge/Status-Completed-2EA44F?style=for-the-badge)" alt="Completed"/>
\</p>

\<p align="center">
&#x20; \<b>Understanding algorithms by putting data structures into action.\</b>
\</p>

---

## 🚀 Overview

Data structures are the foundation of efficient computing. From managing incoming requests to validating expressions and optimising data lookup, the right data structure can make a significant difference in how a problem is solved.

**Data Structures in Action** is a collection of four independent Python implementations that explore fundamental data structures and algorithmic techniques through practical examples.

Rather than simply presenting theoretical concepts, this project demonstrates how these structures work, how their operations are implemented, and how their performance can be analysed.

The toolkit covers:

- Stack-based expression validation
- Queue-based service simulation
- Hash table collision resolution
- Probabilistic membership testing using Bloom Filters

Each module includes implementation, examples, validation and explanations of its underlying algorithm.

---

## 🧩 The Four Modules

\<table>
\<tr>
\<td width="50%" valign="top">

### 01. Stack

\<img src="[https://img.shields.io/badge/DATA_STRUCTURE-STACK-2563EB?style=flat-square](https://img.shields.io/badge/DATA_STRUCTURE-STACK-2563EB?style=flat-square)"/>

**Balanced Brackets Validator**

A stack-based approach to checking whether brackets in an expression are correctly balanced and properly nested.

**Key concepts**

- LIFO (Last In, First Out)
- Push and pop operations
- Matching bracket pairs
- Expression validation

📓 `expression_validation.ipynb`

\</td>
\<td width="50%" valign="top">

### 02. Queue

\<img src="[https://img.shields.io/badge/DATA_STRUCTURE-QUEUE-0891B2?style=flat-square](https://img.shields.io/badge/DATA_STRUCTURE-QUEUE-0891B2?style=flat-square)"/>

**Service Counter Simulation**

A simulation of customers being served at a single counter, following the First In, First Out principle.

**Key concepts**

- FIFO (First In, First Out)
- Queue operations
- Arrival and service times
- Waiting-time analysis

📓 `service_counter_simulation.ipynb`

\</td>
\</tr>
\<tr>
\<td width="50%" valign="top">

### 03. Hash Table

\<img src="[https://img.shields.io/badge/DATA_STRUCTURE-HASH_TABLE-7C3AED?style=flat-square](https://img.shields.io/badge/DATA_STRUCTURE-HASH_TABLE-7C3AED?style=flat-square)"/>

**Hash Table Collision Resolution**

An exploration of two collision-resolution techniques used when multiple keys map to the same hash-table position.

**Key concepts**

- Hash functions
- Linear probing
- Double hashing
- Collision and probe analysis
- Load factor

📓 `hash_table_collision_resolution.ipynb`

\</td>
\<td width="50%" valign="top">

### 04. Bloom Filter

\<img src="[https://img.shields.io/badge/DATA_STRUCTURE-BLOOM_FILTER-DB2777?style=flat-square](https://img.shields.io/badge/DATA_STRUCTURE-BLOOM_FILTER-DB2777?style=flat-square)"/>

**Probabilistic Membership Testing**

A space-efficient probabilistic data structure that determines whether an element may belong to a set.

**Key concepts**

- Bit arrays
- Multiple hash functions
- Membership queries
- False positives
- Space-efficiency trade-offs

📓 `probabilistic_membership_testing.ipynb`

\</td>
\</tr>
\</table>

---

## 🏗️ Project Architecture

The project is organised into four independent modules, each demonstrating a different approach to organising, processing or checking data.

```mermaid
flowchart TD
    A["Data Structures in Action"] --> B["Stack"]
    A --> C["Queue"]
    A --> D["Hash Table"]
    A --> E["Bloom Filter"]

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

| Area                    | Implementation                           |
| ----------------------- | ---------------------------------------- |
| Programming language    | Python                                   |
| Development environment | Jupyter Notebook                         |
| Stack                   | List-based stack operations              |
| Queue                   | `collections.deque`                      |
| Hash table              | Linear probing and double hashing        |
| Bloom Filter            | Bit array and multiple hash calculations |
| Validation              | Assertions and edge-case testing         |
| Analysis                | Time and space complexity                |

### What makes the implementations useful?

- **Modular design:** Each implementation is organised around a clearly defined problem.
- **Input validation:** Handles invalid inputs and relevant boundary conditions.
- **Practical testing:** Includes test cases for normal operation, repeated inputs and edge cases.
- **Performance awareness:** Explores algorithmic efficiency using time and space complexity.
- **Readable documentation:** Explains the underlying concepts alongside the implementations.

---

## 📊 Algorithmic Complexity

A quick overview of the expected performance characteristics of the implemented structures:

| Module       | Operation                                           | Time Complexity          |
| ------------ | --------------------------------------------------- | ------------------------ |
| Stack        | Bracket validation                                  | O(n)                     |
| Queue        | Complete simulation, including arrival-time sorting | O(n log n)               |
| Hash Table   | Insertion                                           | Average O(1), worst O(m) |
| Bloom Filter | Insert / membership check                           | O(k)                     |

**Notation**

- `n` = input size or number of customers/elements.
- `m` = hash-table capacity.
- `k` = number of hash calculations in the Bloom Filter.

Actual performance depends on input characteristics and implementation parameters.

---

## 🛠️ Getting Started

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

### 4. Launch Jupyter

```bash
jupyter notebook
```

Open any of the four notebooks and execute the cells to explore the implementation.

---

## 📁 Repository Structure

```text
data-structures-in-action/
│
├── expression_validation.ipynb
│
├── service_counter_simulation.ipynb
│
├── hash_table_collision_resolution.ipynb
│
├── probabilistic_membership_testing.ipynb
│
└── README.md
```

---

## 🎯 Project Goals

This project explores how fundamental data structures can be translated into practical algorithmic solutions.

Through these implementations, the project aims to demonstrate:

- A clear understanding of core data structures.
- The ability to translate computational problems into working algorithms.
- Practical implementation and testing skills using Python.
- An understanding of algorithmic efficiency and trade-offs.
- The importance of writing structured, reusable and well-documented code.

---

## 👩‍💻 Author

**Prantika Biswas**

---

\<p align="center">   \<b>Four structures. Four approaches. One goal: efficient problem solving.\</b> \</p>

\<p align="center">   ⭐ If you find this project useful, consider giving it a star! \</p>
