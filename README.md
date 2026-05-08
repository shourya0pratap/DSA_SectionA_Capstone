# ETCCDS202: Data Structures Lab

**Student Name:** Shourya Pratap Singh  
**Program:** B.Tech CSE  
**Section:** A  
**Course Code:** ETCCDS202

# 📌 Overview

This repository contains the comprehensive implementation of the Data Structures lab curriculum, culminating in the **Social Network Explorer (SNE)** Capstone Project. This work demonstrates the practical application of linear and non-linear structures to solve real-world connectivity and data retrieval problems.

# 🎓 Capstone Project: Social Network Explorer (SNE)

The final unit integrates multiple advanced data structures into a unified social media simulation.

## 👤 Profile Management (Hashing)

- **Implementation:** Custom hash-map logic using Python dictionaries for $O(1)$ profile retrieval.
- **Features:** Supports adding users, dynamic profile updates, and secure data mapping.

## 🕸️ Network Topology (Graphs)

- **Representation:** Adjacency List utilizing `collections.defaultdict` for space-efficient storage of directed and weighted friendships.
- **Discovery (BFS):** Implements a shortest-path algorithm to calculate the exact "degrees of separation" between any two users.
- **Exploration (DFS):** A depth-limited search to explore "Friends-of-Friends" within a specific radius.

## 💡 Recommendation Engine (Sorting)

- **Logic:** Rank-based recommendation system that calculates the intersection of user interests.
- **Complexity:** Utilizes Python's Timsort on interest-overlap counts to suggest the most relevant connections first.

# 📂 Previous Units Summary

### Unit 4: Non-Linear Structures

- **BST:** Recursive insertion and search with Inorder traversal.
- **Hashing:** Separate chaining implementation to handle key collisions.

### Unit 3: Sorting & Analysis

- **Algorithms:** Implementation of Insertion, Merge, and Quick Sort.
- **Empirical Study:** Comparative analysis of $O(n^2)$ vs $O(n \log n)$ performance across random and sorted datasets.

# 🛠️ Requirements

- **Language:** Python 3.10+
- **Modules:** `collections`, `sys`, `time` (Standard Library)
- **Environment:** CLI / Terminal

# 🚀 Execution

To run the capstone demo and verify all faculty checklist requirements:

```bash
python main.py
```
