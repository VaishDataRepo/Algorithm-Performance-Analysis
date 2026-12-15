# Comparative Analysis of Sorting and Searching Algorithms in Java

![Language](https://img.shields.io/badge/Language-Java-orange?style=for-the-badge)
![Sorting Algorithms](https://img.shields.io/badge/Sorting_Algorithms-6-blue?style=for-the-badge)
![Searching Techniques](https://img.shields.io/badge/Searching_Techniques-3-blue?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

## Overview

An academic project investigating sorting and searching
algorithms through Java implementation, computational
complexity analysis, and comparison-based evaluation.

The project implements six sorting algorithms and three
searching techniques to examine different approaches
to data organization and retrieval.

The application provides an interactive console-based
interface for loading datasets, selecting algorithms,
displaying sorted results, and searching for values.

## Project Highlights

| Component | Details |
|---|---|
| Programming Language | Java |
| Sorting Algorithms | 6 |
| Searching Techniques | 3 |
| Sample Dataset | 124 integer values |
| Performance Indicator | Algorithm Comparison Counters |
| Interface | Interactive Console |
| Documentation | Project Report and Operational Guide |

## Project Objectives

- Implement fundamental sorting and searching algorithms.
- Examine computational complexity.
- Understand iterative and recursive algorithm design.
- Evaluate algorithm behavior using comparison counters.
- Explore different data structures for data retrieval.
- Understand the relationship between algorithm selection
  and computational efficiency.

## Sorting Algorithms

### Elementary Sorting Algorithms

| Algorithm | Approach |
|---|---|
| Selection Sort | Repeated selection and element placement |
| Insertion Sort | Incremental insertion into a sorted portion |
| Bubble Sort | Repeated comparison of adjacent elements |

### Advanced Sorting Algorithms

| Algorithm | Approach |
|---|---|
| Merge Sort | Divide-and-conquer with merging |
| Quick Sort | Recursive partitioning |
| Heap Sort | Heap construction and element extraction |

## Theoretical Complexity Comparison

The following table summarizes the standard theoretical
time complexity of the sorting algorithms.

| Algorithm | Best Case | Average Case | Worst Case |
|---|---|---|---|
| Selection Sort | O(n²) | O(n²) | O(n²) |
| Insertion Sort | O(n) | O(n²) | O(n²) |
| Bubble Sort | O(n²) | O(n²) | O(n²) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) |
| Heap Sort | O(n log n) | O(n log n) | O(n log n) |

The Bubble Sort implementation does not use an
early-termination optimization.

These values describe theoretical complexity rather
than measured execution times from the project.

## Searching Techniques

### Linear Search

Sequentially examines elements in the original array
until the target value is located.

### Binary Search Tree

Constructs a binary search tree and retrieves target
values by navigating its nodes.

### Hash-Based Search

Uses Java's LinkedHashMap to associate integer values
with their array positions and perform key-based lookup.

## Searching Complexity

| Technique | Average Lookup | Worst-Case Lookup |
|---|---|---|
| Linear Search | O(n) | O(n) |
| Binary Search Tree | O(log n), if balanced | O(n) |
| Hash-Based Search | O(1), expected | Implementation-dependent |

Tree construction and hash map initialization introduce
additional preprocessing costs.

The binary search tree implementation does not include
automatic tree balancing.

## Application Workflow

```mermaid
flowchart TD
    A[Integer Dataset] --> B[Java File Processing]
    B --> C[Array Initialization]
    C --> D[Preserve Original Array]
    C --> E[Select Elementary Sorting Algorithm]
    E --> F[Sort Data and Display Counter]
    F --> G[Select Advanced Sorting Algorithm]
    G --> H[Display Sorted Results and Counter]
    H --> I[Enter Search Target]
    D --> J[Linear Search]
    I --> J
    I --> K[Binary Search Tree]
    I --> L[Hash-Based Search]
    H --> K
    H --> L
    J --> M[Search Results]
    K --> M
    L --> M
```

## Performance Evaluation Approach

The application includes comparison counters within
the sorting algorithm implementations to explore
computational behavior.

The evaluation considers:

- Input dataset characteristics
- Number of algorithm operations
- Iterative and recursive processing
- Element comparisons
- Data structure selection
- Search and retrieval behavior

## Implementation Features

- File-based integer data ingestion
- Interactive algorithm selection
- Array initialization and manipulation
- Preservation of the original input array
- Iterative sorting algorithms
- Recursive sorting algorithms
- Heap construction
- Binary search tree construction
- Hash-based data retrieval
- Algorithm comparison counters
- Console-based result presentation

## Dataset

The original project includes a sample text file
containing 124 integer values in a non-sorted order.

The application reads integer values from a
user-specified file and processes them through
the selected algorithms.

## Evaluation Limitations

The application was developed as an academic
demonstration of algorithms and computational complexity.

The current implementation applies the advanced
sorting algorithm after the elementary sorting algorithm.

Additionally, comparison counters are implemented
differently across algorithms.

Consequently, the reported counts should not be
interpreted as standardized performance benchmarks.

Theoretical complexity and implementation-specific
observations are considered separately.

## Technologies and Concepts

| Category | Technologies and Concepts |
|---|---|
| Programming | Java |
| Data Structures | Arrays, Binary Search Trees, Hash Maps, Heaps |
| Algorithm Design | Iteration, Recursion, Divide and Conquer |
| Computational Analysis | Big O Notation, Time Complexity |
| Performance Evaluation | Comparison Counters |
| Data Processing | File Handling, Input Processing |
| Software Development | Object-Oriented Programming |

## Original Project Files

The original implementation and supporting documents
are available in the
[Comparative Algorithm Analysis Project](https://github.com/VaishDataRepo/Projects/tree/main/5.%20Comparative%20Analysis%20of%20Sorting%20and%20Searching%20Algorithms%20in%20Java).

| File | Description |
|---|---|
| ProjectMain.java | Java algorithm implementations |
| data.txt | Sample integer dataset |
| 1. Project Description.pdf | Project requirements |
| 2. Project Report.pdf | Academic project report |
| 3. Operational Document.pdf | Application operational guide |

## Key Learnings

- Understanding algorithmic time complexity.
- Implementing iterative and recursive algorithms.
- Evaluating different approaches to data organization.
- Understanding the role of data structures in retrieval.
- Recognizing the influence of input characteristics
  on algorithm performance.
- Distinguishing theoretical complexity from
  implementation-specific performance observations.

## Project Status

Completed academic project.

This repository documents the original work.
The source code, sample dataset, and project reports
remain available in the existing Projects repository.

## Author

**Vaishnavi Prasanna Shetty**

MS in Computer Science
Illinois Institute of Technology, Chicago

Data Engineer | Analytics & Applied AI | Information Systems

[LinkedIn](https://www.linkedin.com/in/vaishnavi-shetty-csgrad/) |
[GitHub](https://github.com/VaishDataRepo)
