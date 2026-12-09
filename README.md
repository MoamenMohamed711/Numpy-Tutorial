<div align="center">

<!-- Animated Banner using Capsule Render -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:013243,50:4dabcf,100:013243&height=200&section=header&text=NumPy%20Mastery%20Guide&fontSize=55&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=From%20Core%20Fundamentals%20to%20Advanced%20Vectorization&descAlignY=62&descSize=20" width="100%" />

<!-- Animated Typing SVG -->
<a href="https://numpy.org/">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=4DABCF&center=true&vCenter=true&width=750&lines=Numerical+Computing+in+Python;High-Performance+N-Dimensional+Arrays;Broadcasting%2C+Vectorization+%26+Linear+Algebra;Complete+Tutorial+%2B+Advanced+Session+Notes" alt="Typing SVG" />
</a>

<br/>

<!-- Badges -->
![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-2EA44F?style=for-the-badge)

</div>

---

## 📌 Overview

Welcome to the **NumPy Mastery Repository**! This repository is a complete, structured reference covering everything from the official **NumPy Tutorial** fundamentals to advanced practical concepts, memory optimization tricks, and real-world data manipulation techniques covered in intensive **NumPy Sessions**.

Whether you are starting your journey in **Data Science**, **Machine Learning**, or **Scientific Computing**, this guide is designed to be clean, readable, and easy to navigate.

---

## 🗂️ Repository Structure

```text
📦 NumPy-Mastery
 ┣ 📂 01_Core_Tutorial/
 ┃ ┣ 📜 01_arrays_and_creation.ipynb
 ┃ ┣ 📜 02_indexing_and_slicing.ipynb
 ┃ ┣ 📜 03_shape_manipulation.ipynb
 ┃ ┗ 📜 04_ufuncs_and_math.ipynb
 ┣ 📂 02_Session_Extras_and_Deep_Dive/
 ┃ ┣ 📜 05_memory_layout_views_vs_copies.ipynb
 ┃ ┣ 📜 06_advanced_broadcasting_tricks.ipynb
 ┃ ┣ 📜 07_boolean_masking_and_fancy_indexing.ipynb
 ┃ ┣ 📜 08_linear_algebra_and_statistics.ipynb
 ┃ ┗ 📜 09_vectorization_vs_loops_benchmark.ipynb
 ┣ 📂 datasets/
 ┃ ┗ 📜 sample_data.csv
 ┣ 📜 requirements.txt
 ┗ 📜 README.md
```

---

## 📚 Table of Contents

1. [Installation & Setup](#-installation--setup)
2. [Part I: NumPy Core Tutorial](#-part-i-numpy-core-tutorial)
   - [1. Array Creation & Attributes](#1-array-creation--attributes)
   - [2. Data Types (`dtype`)](#2-data-types-dtype)
   - [3. Indexing, Slicing & Iterating](#3-indexing-slicing--iterating)
   - [4. Shape Manipulation & Stacking](#4-shape-manipulation--stacking)
   - [5. Universal Functions (`ufuncs`) & Aggregations](#5-universal-functions-ufuncs--aggregations)
3. [Part II: Session Extras & Advanced Concepts](#-part-ii-session-extras--advanced-concepts)
   - [6. Memory Management: Views vs. Copies](#6-memory-management-views-vs-copies)
   - [7. Broadcasting Rules & Dimensional Expansion](#7-broadcasting-rules--dimensional-expansion)
   - [8. Fancy Indexing & Boolean Masking](#8-fancy-indexing--boolean-masking)
   - [9. Linear Algebra (`np.linalg`) & Random Module (`np.random.Generator`)](#9-linear-algebra-nplinalg--random-module-nprandomgenerator)
   - [10. Performance Optimization: Vectorization & `np.einsum`](#10-performance-optimization-vectorization--npeinsum)
   - [11. Handling Missing Data (`np.nan`) & File I/O](#11-handling-missing-data-npnan--file-io)
4. [Quick Cheat Sheet](#-quick-cheat-sheet)

---

## ⚙️ Installation & Setup

Clone the repository and install the required dependencies:

```bash
git clone https://github.com/YOUR_USERNAME/NumPy-Mastery.git
cd NumPy-Mastery
pip install numpy jupyter
```

Import convention used throughout all notebooks:
```python
import numpy as np
```

---

## 📘 Part I: NumPy Core Tutorial

### 1. Array Creation & Attributes
The core of NumPy is the homogeneous multidimensional array (`ndarray`).

```python
# From Python lists
arr_1d = np.array([1, 2, 3, 4])
arr_2d = np.array([[1, 2, 3], [4, 5, 6]])

# Built-in generators
zeros = np.zeros((3, 4))               # 3x4 array of 0.0
ones = np.ones((2, 3), dtype=np.int16) # 2x3 array of integer 1s
empty = np.empty((2, 2))               # Uninitialized memory values
full = np.full((2, 2), 7)              # Filled with 7
identity = np.eye(3)                   # 3x3 Identity matrix

# Sequences
seq_range = np.arange(0, 20, 2)        # [0, 2, 4, ..., 18]
seq_lin = np.linspace(0, 1, 5)         # 5 evenly spaced points between 0 and 1
```

**Essential Array Attributes:**
| Attribute | Description | Example Output (for `arr_2d`) |
| :--- | :--- | :--- |
| `arr.ndim` | Number of axes (dimensions) | `2` |
| `arr.shape` | Tuple of array dimensions | `(2, 3)` |
| `arr.size` | Total number of elements | `6` |
| `arr.dtype` | Data type of the elements | `dtype('int64')` |
| `arr.itemsize` | Size in bytes of each element | `8` |
| `arr.nbytes` | Total bytes consumed (`size * itemsize`) | `48` |

---

### 2. Data Types (`dtype`)
Controlling memory footprint by choosing appropriate data types:
```python
x = np.array([1, 2, 3], dtype=np.float32)
y = x.astype(np.int8)  # Explicit type casting
```
*Common types:* `int8`, `int16`, `int32`, `int64`, `uint8`, `float16`, `float32`, `float64`, `bool_`, `complex128`.

---

### 3. Indexing, Slicing & Iterating
```python
a = np.array([[10, 20, 30, 40],
              [50, 60, 70, 80],
              [90, 100, 110, 120]])

a[1, 2]        # Element at row 1, col 2 -> 70
a[:2, 1:3]     # First 2 rows, columns 1 and 2
a[:, -1]       # Last column -> [40, 80, 120]
a[::-1, ::-1]  # Reverse both rows and columns
```

---

### 4. Shape Manipulation & Stacking
```python
a = np.arange(12)

# Reshaping
b = a.reshape(3, 4)      # Returns a new view with shape (3, 4)
c = a.reshape(3, -1)     # Automatically infers column count (4)
flat = b.ravel()         # Flattens to 1D (returns view when possible)
flat_copy = b.flatten()  # Always returns a 1D copy

# Transpose
b_T = b.T                # Swaps axes

# Stacking & Splitting
v_stack = np.vstack((b, b))          # Stack vertically (row-wise)
h_stack = np.hstack((b, b))          # Stack horizontally (column-wise)
concat = np.concatenate((b, b), axis=0)
splits = np.hsplit(b, 2)             # Split into 2 equal horizontal parts
```

---

### 5. Universal Functions (`ufuncs`) & Aggregations
Element-wise operations and axis-based reductions:
```python
data = np.array([[1, 2, 3],
                 [4, 5, 6]])

# Element-wise ufuncs
np.sqrt(data)
np.exp(data)
np.sin(data)
np.log1p(data)

# Aggregations along axes (axis=0 -> down columns, axis=1 -> across rows)
data.sum()               # 21 (Total sum)
data.sum(axis=0)         # array([5, 7, 9])
data.mean(axis=1)        # array([2., 5.])
data.std()               # Standard deviation
data.min(), data.max()   # Minimum and Maximum
np.argmin(data)          # Index of minimum element
np.argmax(data, axis=0)  # Indices of max elements per column
np.cumsum(data, axis=1)  # Cumulative sum across rows
```

---

## 🚀 Part II: Session Extras & Advanced Concepts

### 6. Memory Management: Views vs. Copies
Understanding how NumPy shares memory avoids subtle bugs in data pipelines:
* **No Copy (Assignment):** `b = a` references the exact same object.
* **View (Shallow Copy):** `c = a.view()` or basic slicing (`a[1:3]`) shares the underlying data buffer. Modifying `c` modifies `a`!
* **Deep Copy:** `d = a.copy()` allocates completely independent memory.

```python
a = np.array([1, 2, 3, 4])
s = a[1:3]
s[0] = 999
print(a)  # Output: [1, 999, 3, 4] -> Original array changed!

# Check if an array owns its memory:
print(s.base is a)  # True (s is a view of a)
```

---

### 7. Broadcasting Rules & Dimensional Expansion
Broadcasting allows arithmetic operations on arrays of different shapes without making unnecessary copies.

**The 3 Golden Rules of Broadcasting:**
1. If arrays differ in `ndim`, pad the shape of the smaller-dimensional array with `1`s on its **left** side.
2. If shapes do not match in any dimension, the array with shape equal to `1` in that dimension is stretched to match the other.
3. If in any dimension the sizes disagree and neither is `1`, a `ValueError` is raised.

```python
matrix = np.ones((3, 4))       # Shape: (3, 4)
row_vec = np.array([1, 2, 3, 4]) # Shape: (4,) -> padded to (1, 4) -> stretched to (3, 4)
result = matrix + row_vec

# Adding new axes explicitly using np.newaxis (or None)
col_vec = np.array([10, 20, 30])[:, np.newaxis] # Shape: (3, 1)
outer_sum = col_vec + row_vec                   # Shape: (3, 4)

# Also useful: np.expand_dims(arr, axis=0) and np.squeeze(arr)
```

---

### 8. Fancy Indexing & Boolean Masking
Unlike slicing, **fancy indexing** and **boolean masking** always return a **copy** of the data.

```python
arr = np.array([10, 25, 30, 45, 50, 65])

# Boolean Masking
mask = (arr > 20) & (arr < 60)
filtered = arr[mask]  # array([25, 30, 45, 50])

# Conditional Replacement with np.where
categorized = np.where(arr >= 40, "High", "Low")

# Multiple Conditions with np.select
conditions = [arr < 20, (arr >= 20) & (arr < 50), arr >= 50]
choices = ["Small", "Medium", "Large"]
labels = np.select(conditions, choices, default="Unknown")

# Fancy Indexing (Passing lists/arrays of indices)
indices = [0, 2, -1]
selected = arr[indices]  # array([10, 30, 65])
```

---

### 9. Linear Algebra (`np.linalg`) & Random Module (`np.random.Generator`)

#### Modern Random Number Generation
```python
# Recommended modern API (reproducible & thread-safe)
rng = np.random.default_rng(seed=42)

uniform_rand = rng.random((2, 3))              # Uniform [0.0, 1.0)
normal_dist  = rng.normal(loc=0, scale=1, size=(100,)) # Gaussian distribution
rand_ints    = rng.integers(1, 100, size=10)   # Random integers
sample       = rng.choice([10, 20, 30, 40], size=2, replace=False)
```

#### Linear Algebra Operations
```python
A = np.array([[3, 1], [1, 2]])
B = np.array([[9], [8]])

# Matrix Multiplication
C = A @ B                  # Preferred operator (same as np.matmul(A, B))
dot_prod = np.dot(A, B)

# Core linalg functions
det = np.linalg.det(A)           # Determinant
inv = np.linalg.inv(A)           # Matrix inverse
x = np.linalg.solve(A, B)        # Solve linear system Ax = B (faster & more accurate than inv)
eigvals, eigvecs = np.linalg.eig(A) # Eigenvalues & Eigenvectors
norm = np.linalg.norm(A)         # Frobenius / L2 norm
```

---

### 10. Performance Optimization: Vectorization & `np.einsum`
Replacing explicit Python `for` loops with vectorized C-level operations yields **10x to 100x speedups**.

```python
# ❌ Slow Python Loop
# total = sum([x * y for x, y in zip(a, b)])

# ✅ Fast Vectorized Operation
total = np.sum(a * b)

# 🔥 Advanced: Einstein Summation (np.einsum)
# Expresses complex multi-dimensional tensor operations concisely
M1 = np.random.rand(3, 4)
M2 = np.random.rand(4, 5)

mat_mul = np.einsum('ij,jk->ik', M1, M2)  # Matrix multiplication
trace   = np.einsum('ii->', np.eye(4))    # Matrix trace
diag    = np.einsum('ii->i', np.eye(4))   # Extract diagonal
```

---

### 11. Handling Missing Data (`np.nan`) & File I/O
```python
arr_nan = np.array([1.0, 2.0, np.nan, 4.0, np.inf])

# Checking & Cleaning
np.isnan(arr_nan)                  # array([False, False, True, False, False])
clean = np.nan_to_num(arr_nan, nan=0.0, posinf=999.0)

# NaN-safe Aggregations
np.nanmean(arr_nan)                # Ignores NaN values
np.nansum(arr_nan)

# Saving & Loading Binary Files (Fastest)
np.save('array_data.npy', arr_nan)
loaded = np.load('array_data.npy')

# Saving multiple arrays compressed
np.savez_compressed('bundle.npz', first=A, second=B)

# Reading/Writing CSV
np.savetxt('output.csv', A, delimiter=',', fmt='%.2f')
data_csv = np.genfromtxt('output.csv', delimiter=',')
```

---

## ⚡ Quick Cheat Sheet

| Task | Function / Syntax |
| :--- | :--- |
| **Find unique values & counts** | `np.unique(arr, return_counts=True)` |
| **Sort array / get sorted indices** | `np.sort(arr)` / `np.argsort(arr)` |
| **Clip values within a range** | `np.clip(arr, min_val, max_val)` |
| **Find indices where condition holds** | `np.argwhere(arr > 5)` or `np.nonzero(arr)` |
| **Check element-wise closeness (floats)** | `np.allclose(a, b, rtol=1e-5)` |
| **Tile / Repeat elements** | `np.tile(arr, 3)` / `np.repeat(arr, 3)` |

---

<div align="center">

### 🤝 Contributing & License
Feel free to fork this repository, open issues, or submit pull requests to add more examples!  
Distributed under the **MIT License**.

**Made with ❤️ for Python & Data Science Enthusiasts**

</div>