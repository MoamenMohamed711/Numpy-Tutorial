<div align="center">

<img src="assets/numpy-banner.gif" alt="Animated NumPy banner" width="100%">

# NumPy Learning Hub

**The complete learning guide: fundamentals, array operations, memory, shapes, filtering, statistics, broadcasting, and practice.**

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Python-013243?logo=numpy&logoColor=white)](https://numpy.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)

</div>

---

## Table of contents

1. [About this repository](#about-this-repository)
2. [Learning path](#learning-path)
3. [Repository structure](#repository-structure)
4. [Installation and setup](#installation-and-setup)
5. [NumPy at a glance](#numpy-at-a-glance)
6. [Creating arrays](#1-creating-arrays)
7. [Array dimensions and attributes](#2-array-dimensions-and-attributes)
8. [Indexing and slicing](#3-indexing-and-slicing)
9. [Data types and conversion](#4-data-types-and-conversion)
10. [Array arithmetic and mathematical functions](#5-array-arithmetic-and-mathematical-functions)
11. [Aggregation and statistics](#6-aggregation-and-statistics)
12. [Shape manipulation](#7-shape-manipulation)
13. [Filtering and Boolean indexing](#8-filtering-and-boolean-indexing)
14. [Random number generation](#9-random-number-generation)
15. [Broadcasting](#10-broadcasting)
16. [Views, copies, and memory](#11-views-copies-and-memory)
17. [Important concepts and common mistakes](#important-concepts-and-common-mistakes)
18. [Practice exercises](#practice-exercises)
19. [Learning resources](#learning-resources)
20. [Quick reference](#quick-reference)

---

## About this repository

This repository combines the material in the two supplied learning notebooks:

- **NumPy Foundations — Session 1**: why NumPy is useful, memory layout, array creation, dimensions, attributes, indexing, slicing, and views versus copies. It also introduces the next topics in the learning path, including reshaping and stacking.
- **NumPy Tutorial**: an extended, hands-on walkthrough covering array creation, data location and types, performance and memory comparisons, indexing, slicing, data types, arithmetic, mathematical and aggregate functions, reshaping, filtering, random numbers, broadcasting, views/copies, and six practice problems.

The original notebooks are kept in `notebooks/`. This README is the single, ordered guide to the repository; the notebooks remain the detailed, executable source material, including their examples and exercises.

## Learning path

Follow this order to build your understanding step by step:

| Step | Topic | What you should understand | Main notebook |
|---:|---|---|---|
| 1 | Why NumPy? | Numerical Python, arrays, contiguous memory, vectorization, performance and memory | Both |
| 2 | Array creation | Build arrays from lists and create initialized or sequential arrays | Both |
| 3 | Array structure | Dimensions, shape, size, dtype, itemsize and memory used by elements | Both |
| 4 | Indexing | Select individual values in 1D, 2D and 3D arrays | Both |
| 5 | Slicing | Select ranges, rows, columns, submatrices, steps and reversed data | Both |
| 6 | Data types | Homogeneous arrays, type inference/upcasting, dtype and astype | Tutorial + Session 1 |
| 7 | Calculations | Scalar arithmetic, element-wise operations, comparisons and vectorized math | Tutorial |
| 8 | Statistics | Sum, mean, median, standard deviation, variance, min/max and positions | Tutorial |
| 9 | Shape manipulation | Inspect and reshape arrays, flatten/ravel, and understand stacking concepts | Both |
| 10 | Filtering | Boolean masks and `np.where()` | Tutorial |
| 11 | Random values | Generate integers, uniform values and random selections | Tutorial |
| 12 | Broadcasting | Operate on arrays with compatible but different shapes | Tutorial |
| 13 | Views and copies | Understand shared memory and prevent accidental modification | Both |
| 14 | Practice | Solve the included creation, slicing, dtype, arithmetic and reshape tasks | Both |

## Repository structure

```text
numpy-learning-hub/
│
├── README.md                         # Complete guide (this file)
├── README_AR.md                      # Short Arabic getting-started guide
├── requirements.txt                  # Python dependencies
├── .gitignore
│
├── assets/
│   └── numpy-banner.gif              # Animated GitHub banner
│
├── notebooks/
│   ├── 01_numpy_foundations_session_1.ipynb
│   └── 02_numpy_tutorial_and_practice.ipynb
│
└── docs/
    └── quick-reference.md            # Compact syntax reference
```

## Installation and setup

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/numpy-learning-hub.git
cd numpy-learning-hub
```

Replace `<your-username>` with your GitHub username.

### 2. Create a virtual environment (recommended)

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1

# Windows Command Prompt
.venv\Scripts\activate.bat

# macOS / Linux
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

If you prefer to install the core packages manually:

```bash
pip install numpy jupyterlab
```

### 4. Run the notebooks

```bash
jupyter lab
```

Open the `notebooks/` directory in JupyterLab and follow this sequence:

1. `01_numpy_foundations_session_1.ipynb`
2. `02_numpy_tutorial_and_practice.ipynb`

You can also open and run the notebooks in VS Code with its Jupyter extension, or upload them to Google Colab.

---

## NumPy at a glance

**NumPy** means **Numerical Python**. It is an open-source Python library for working efficiently with arrays, matrices, and numerical data. It provides multidimensional arrays and mathematical functions for operating on them.

### Why use NumPy?

- **Efficient memory use:** NumPy arrays store values in a typed data buffer rather than storing a collection of references to separate Python objects.
- **Fast numerical operations:** vectorized operations run over whole arrays without writing Python loops for each element.
- **Element-wise operations:** arithmetic and comparisons can be applied directly to corresponding elements.
- **Multidimensional data:** arrays can represent vectors, matrices, image data and higher-dimensional datasets.
- **Useful numerical tools:** mathematical, statistical, random and linear-algebra functionality.
- **Data-science ecosystem:** NumPy is an important foundation for tools such as Pandas and is used throughout scientific Python.

### Python lists versus NumPy arrays

| Feature | Python list | NumPy array |
|---|---|---|
| Element types | Can contain mixed Python objects | Normally one common dtype per array |
| Storage | References to Python objects | Typed, generally contiguous element buffer |
| Arithmetic | Often requires loops/comprehensions | Vectorized element-wise operations |
| Numerical workloads | Flexible general-purpose container | Designed for efficient numerical computation |
| Memory accounting | Object and reference overhead matters | `nbytes` reports element-buffer bytes |

A Python list is still useful for general-purpose collections. NumPy is especially useful when working with numerical data at scale. Actual speed and memory differences depend on data types, operations, hardware and workload; benchmark your own use case.

### Import convention

```python
import numpy as np
```

---

## 1. Creating arrays

### From Python sequences

```python
import numpy as np

values = [1, 2, 3, 4, 5]
arr = np.array(values)

matrix = np.array([[1, 2, 3], [4, 5, 6]])
print(arr)
print(matrix)
```

`np.array()` converts a sequence into a NumPy array. Nested sequences create multidimensional arrays when their nested shapes are consistent.

### Common creation functions

| Function | Purpose | Example |
|---|---|---|
| `np.array(data)` | Convert data into an array | `np.array([1, 2, 3])` |
| `np.zeros(shape)` | Fill an array with zeros | `np.zeros((2, 3))` |
| `np.ones(shape)` | Fill an array with ones | `np.ones((2, 3))` |
| `np.full(shape, value)` | Fill with a chosen value | `np.full((2, 2), 7)` |
| `np.arange(start, stop, step)` | Create a regularly stepped sequence | `np.arange(10, 51, 5)` |
| `np.linspace(start, stop, num)` | Create a fixed number of evenly spaced values | `np.linspace(0, 100, 10)` |
| `np.eye(n)` | Create an identity matrix | `np.eye(3)` |

```python
zeros = np.zeros(5)
ones = np.ones(6)
sevens = np.full(5, 7)
stepped = np.arange(10, 51, 5)
evenly_spaced = np.linspace(0, 100, 10)
identity = np.eye(3)
```

**Important:** `arange` uses a step size and excludes the stop value. `linspace` uses a requested number of points and includes the endpoint by default.

### Specify the data type during creation

```python
integers = np.array([1, 2, 3], dtype=np.int16)
decimals = np.zeros(4, dtype=np.float32)
```

---

## 2. Array dimensions and attributes

An array's number of dimensions is its `ndim`. Its `shape` describes the length along each dimension.

| Kind | Example | `ndim` | `shape` |
|---|---|---:|---|
| 0D scalar | `np.array(10)` | 0 | `()` |
| 1D vector | `np.array([10, 20])` | 1 | `(2,)` |
| 2D matrix | `np.array([[1, 2], [3, 4]])` | 2 | `(2, 2)` |
| 3D array | two 2D matrices stacked | 3 | e.g. `(2, 2, 2)` |

### Four essential attributes (and memory details)

```python
arr = np.array([[1, 2, 3], [4, 5, 6]])

arr.ndim       # number of dimensions: 2
arr.shape      # dimensions: (2, 3)
arr.size       # total number of elements: 6
arr.dtype      # data type of elements
arr.itemsize   # bytes per element
arr.nbytes     # bytes used by the element buffer
```

For a regular NumPy array, `nbytes` is `size * itemsize`. It does **not** include the complete Python object overhead or every other allocation associated with the array.

### Request a minimum number of dimensions

```python
one_d = np.array([1, 2, 3])
three_d = np.array([1, 2, 3], ndmin=3)
print(three_d.ndim)
```

---

## 3. Indexing and slicing

NumPy indices start at zero. Negative indices count from the end.

### One-dimensional indexing

```python
arr = np.array([0, 7, 6, 4, 4, 8])

arr[0]    # first element
arr[-1]   # last element
arr[-2]   # second-to-last element
```

### Multidimensional indexing

Use comma-separated indices:

- 2D: `array[row, column]`
- 3D: `array[layer, row, column]`

```python
matrix = np.array([
    [10, 20, 30, 40],
    [50, 60, 70, 80],
    [90, 100, 110, 120]
])

matrix[0, 0]    # top-left element: 10
matrix[1, 0]    # row 1, column 0: 50
matrix[2, -1]   # last element of last row: 120
matrix[1, :]    # complete second row
matrix[:, 2]    # complete third column
```

### Slice syntax: `start:stop:step`

```python
arr[start:stop:step]
```

- `start` is included.
- `stop` is excluded.
- `step` is the interval between selected elements.
- Leaving a field empty uses the corresponding default.

```python
arr = np.array([10, 20, 30, 40, 50, 60])

arr[1:4]       # [20, 30, 40]
arr[:3]        # first three elements
arr[::2]       # every second element
arr[::-1]      # reversed array
```

### 2D slicing: rows, columns and submatrices

```python
matrix = np.array([
    [10, 20, 30, 40],
    [50, 60, 70, 80],
    [90, 100, 110, 120]
])

matrix[0:2, 1:3]   # first two rows, columns 1 and 2
matrix[::2, ::2]   # every second row and column
matrix[:, 1]       # one column from all rows
matrix[1, :]       # one complete row
```

### Modify selected values

```python
matrix[0, 0] = 999
matrix[0:2, 0:2] = 0
```

Practical slicing patterns from the notebooks:

| Task | Example |
|---|---|
| First 100 samples | `data[:100]` |
| Train/test split | `train = data[:800]`, `test = data[800:]` |
| Every fifth frame | `video[::5]` |
| Reverse a time series | `prices[::-1]` |
| All rows, selected columns | `data[:, [0, 2, 5]]` |

---

## 4. Data types and conversion

NumPy arrays are designed to hold elements with a common data type. When values of different types are combined, NumPy may **upcast** them to a common type capable of representing the values.

```python
mixed = np.array([1, 2, 3.5])
print(mixed.dtype)

numbers = np.array([1, 2, 3], dtype=np.int16)
converted = numbers.astype(np.float64)
```

### Common NumPy data types

| Type | Meaning / typical use |
|---|---|
| `bool_` | Boolean values and masks |
| `int8`, `int16`, `int32`, `int64` | Signed integers of different widths |
| `uint8`, `uint16`, etc. | Unsigned integers |
| `float32`, `float64` | Floating-point values |
| `complex64`, `complex128` | Complex numbers |
| `str_` / Unicode string | Text values |
| `object_` | Python objects |
| `datetime64` | Date/time values |
| `timedelta64` | Time intervals |

The tutorial also introduces dtype kind codes such as `?` (boolean), `i` (signed integer), `u` (unsigned integer), `f` (floating point), `c` (complex), `m` (timedelta), `M` (datetime), `O` (object), `S` (bytes), `U` (Unicode) and `V` (void/raw data).

### Why dtype matters

- A smaller dtype can reduce element-buffer memory usage.
- The chosen type affects the representable range and precision.
- Integer types can overflow when values exceed their range.
- Converting a value to a narrower type can lose information.

```python
arr = np.array([10, 20, 30, 40], dtype=np.int16)
print(arr.dtype)
print(arr.itemsize)
print(arr.nbytes)

as_float = arr.astype(np.float64)
print(as_float.dtype)
```

---

## 5. Array arithmetic and mathematical functions

NumPy supports vectorized operations, which apply operations across array elements without explicit Python loops.

### Scalar arithmetic

```python
arr = np.array([1, 2, 3, 4])

arr + 2
arr - 2
arr * 2
arr / 2
arr ** 2
```

### Element-wise arithmetic between arrays

```python
a = np.array([2, 4, 6])
b = np.array([1, 2, 3])

a_plus_b = a + b
a_times_b = a * b
```

`a * b` is element-wise multiplication, **not** matrix multiplication. For matrix multiplication use `a @ b` or `np.matmul(a, b)` when the dimensions are compatible.

### Vectorized mathematical functions

The tutorial demonstrates vectorized mathematical functions and includes an area-of-a-circle exercise. Common examples include:

```python
values = np.array([1, 4, 9, 16])
np.sqrt(values)
np.round([1.234, 5.678], 2)
np.floor([1.8, 2.2])
np.ceil([1.2, 2.1])
```

### Comparison operators

Comparisons return Boolean arrays:

```python
arr = np.array([1, 2, 3, 4, 5])
arr > 3
arr == 2
arr != 4
```

---

## 6. Aggregation and statistics

Aggregate functions summarize array values, often returning a scalar. The tutorial covers:

| Function | Meaning |
|---|---|
| `np.sum(arr)` / `arr.sum()` | Sum of values |
| `np.mean(arr)` | Arithmetic mean |
| `np.median(arr)` | Median |
| `np.std(arr)` | Standard deviation |
| `np.var(arr)` | Variance |
| `np.min(arr)` | Minimum value |
| `np.max(arr)` | Maximum value |
| `np.argmin(arr)` | Index of minimum value |
| `np.argmax(arr)` | Index of maximum value |

### Aggregation with `axis`

For a 2D array, `axis` determines which dimension is reduced:

```python
matrix = np.array([[1, 2, 3], [4, 5, 6]])

np.sum(matrix)          # one sum across all elements
np.sum(matrix, axis=0)  # sum down rows: one result per column
np.sum(matrix, axis=1)  # sum across columns: one result per row
```

The tutorial specifically demonstrates summing columns and summing rows. The same axis idea applies to other aggregate functions.

---

## 7. Shape manipulation

The `shape` attribute returns a tuple describing the size of each dimension. `reshape()` changes the shape while preserving the number of elements.

```python
arr = np.arange(6)
reshaped = arr.reshape(3, 2)

inferred = arr.reshape(3, -1)  # NumPy infers the remaining dimension
flat = reshaped.ravel()        # flattened one-dimensional array
```

The total element count must remain the same. For example, an array containing 6 elements can be reshaped to `(3, 2)` or `(2, 3)`, but not `(4, 2)`.

The learning material also refers to **stacking** as a shape-preparation topic in the Session 1 summary. The detailed worked material in the supplied notebooks focuses primarily on `reshape()` and `ravel()`.

---

## 8. Filtering and Boolean indexing

Filtering selects values that satisfy a condition.

### Boolean indexing

```python
arr = np.array([10, 15, 20, 25, 30])
mask = arr > 20
selected = arr[mask]
# [25 30]
```

You can combine conditions with element-wise logical operators:

```python
arr[(arr >= 15) & (arr <= 25)]
```

Use parentheses around each comparison when combining conditions.

### `np.where()`

```python
arr = np.array([10, 15, 20, 25, 30])
indices = np.where(arr > 20)
```

The tutorial presents Boolean indexing and `np.where()` as two filtering approaches. Boolean indexing selects matching values; `np.where(condition)` returns the indices where the condition is true. With additional `x` and `y` arguments, `np.where(condition, x, y)` selects values from either input.

---

## 9. Random number generation

The tutorial introduces NumPy random-number generation and random selection. Prefer the modern generator interface for new code:

```python
rng = np.random.default_rng(seed=42)

random_integers = rng.integers(0, 10, size=5)
random_floats = rng.uniform(0.0, 1.0, size=5)
random_choices = rng.choice([10, 20, 30], size=4)
```

A seed makes a generated sequence reproducible. The exact values depend on the generator and its state.

---

## 10. Broadcasting

Broadcasting allows NumPy to perform operations on arrays with different but compatible shapes. NumPy conceptually expands dimensions of size 1; it does not need to physically copy the smaller array just to perform the operation.

Two dimensions are compatible when they are equal or one of them is `1`. Compare shapes from the trailing (rightmost) dimensions. If every aligned pair is compatible, the operation can broadcast.

```python
matrix = np.array([[1, 2, 3], [4, 5, 6]])  # shape (2, 3)
row = np.array([10, 20, 30])               # shape (3,)

result = matrix + row
```

Always inspect `.shape` when a broadcasting operation fails or produces an unexpected result.

---

## 11. Views, copies, and memory

This is one of the most important topics in the Session 1 notebook because it prevents accidental changes to original data.

### View

A **view** is a different array object that shares its underlying data with the original array. Basic slicing commonly returns a view, so modifying the selected values may also modify the original.

```python
original = np.array([10, 20, 30, 40, 50])
view = original[1:4]
view[0] = 999

print(original)  # original data has changed
```

### Copy

A **copy** owns independent data. Changes to it do not change the original array.

```python
original = np.array([10, 20, 30, 40, 50])
safe_subset = original[1:4].copy()
safe_subset[0] = 999

print(original)     # unchanged
print(safe_subset)  # modified copy
```

### View/copy cheat sheet from the learning material

| Operation | Typical result in the covered cases |
|---|---|
| Basic slicing, e.g. `arr[0:5]` | View |
| `reshape()` when it can reuse the same data layout | View |
| Transpose, e.g. `arr.T` | View |
| `.copy()` | Copy |
| Fancy indexing, e.g. `arr[[0, 2, 4]]` | Copy |

**Rule of thumb:** if you plan to modify a selected subset and must preserve the original, explicitly call `.copy()`.

---

## Important concepts and common mistakes

1. **Check shape before combining arrays.** Use `array.shape` and `array.ndim` to understand dimensional compatibility.
2. **Do not confuse element-wise multiplication with matrix multiplication.** `*` is element-wise; `@` performs matrix multiplication.
3. **Remember that slice stop is exclusive.** `arr[1:4]` includes indices 1, 2 and 3, not 4.
4. **Remember negative indexing.** `arr[-1]` selects the final element.
5. **Understand `axis`.** For a 2D array, `axis=0` reduces down rows and `axis=1` reduces across columns.
6. **Use `.copy()` when independent data is required.** A view can share memory with the original.
7. **Do not interpret `nbytes` as total process memory.** It measures the array's element buffer.
8. **Choose dtypes deliberately.** Consider precision, range and memory; avoid narrowing conversions without checking the values.
9. **Use `default_rng()` for new random code.** Set a seed when reproducibility is important.
10. **Use parentheses with combined Boolean conditions.** Combine array comparisons with `&` and `|`, not Python's scalar `and` and `or`.

---

## Practice exercises

Try each task yourself before checking or running the notebook's solution cells.

### Session 1 — Array creation practice

Create separate arrays using NumPy functions:

1. Five zeros with `np.zeros()`.
2. Six ones with `np.ones()`.
3. Five values equal to 7 with `np.full()`.
4. Values from 10 to 50 in steps of 5 with `np.arange()`.
5. Ten equally spaced values between 0 and 100 with `np.linspace()`.

Use NumPy functions, store each result in a separate variable, and print the arrays.

### Tutorial — Six problems

**Problem 1: Inspect an array**

Convert `[[10, 20, 30], [40, 50, 60]]` into a NumPy array. Print its number of dimensions, shape and number of elements without manually typing the results.

**Problem 2: Slicing**

Given `arr = np.array([10, 20, 30, 40, 50, 60])`, use slicing (no loops and no separately constructed result arrays) to print:

- Elements from 20 through 50.
- Every second element.
- The array in reverse order.

**Problem 3: 2D indexing and slicing**

Given `arr = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])`:

- Print the last element of the second row.
- Extract the first two rows and last two columns using slicing.
- Work directly with `arr`.

**Problem 4: Data types and memory**

Create an `int16` array from `[10, 20, 30, 40]`. Print its dtype, itemsize and nbytes. Convert a copy to `float64` and print its dtype. Explain whether `nbytes` includes the full memory cost of a Python object.

**Problem 5: Arithmetic and aggregation**

Given `a = np.array([2, 4, 6])` and `b = np.array([1, 2, 3])`:

- Print their sum and element-wise product.
- Print the sum and maximum value of `a`.
- Do not use loops.
- Explain why `*` is not matrix multiplication here.

**Problem 6: Reshape and flatten**

Given `arr = np.array([1, 2, 3, 4, 5, 6])`:

- Reshape it into 3 rows using `-1` to infer the number of columns.
- Flatten the result back into one dimension.
- Explain why `reshape(4, 2)` is invalid without running the line that raises the error.

### More practice in the notebooks

The notebooks contain additional practice cells, examples and prompts. Work through them in their original order; some cells are exercises to complete rather than finished examples.

---

## Learning resources

Resources listed in the original NumPy Tutorial notebook:

- [Learn NumPy in 1 hour](https://youtu.be/VXU4LSAQDSc?si=YF5ZtAio8rz5c6xf)
- [Learn NumPy — Osama Elzero](https://www.youtube.com/watch?v=AFIaWjcUgW8&list=PLUgz8T_NoatsJCH-DmieQhqhSL2WBvlm-)
- [Python for Data Analytics — Full Course for Beginners](https://www.youtube.com/watch?v=wUSDVGivd-8&t=159s)
- [Python Data Analytics — NumPy notebook on Google Colab](https://colab.research.google.com/github/lukebarousse/Python_Data_Analytics_Course/blob/main/1_Basics/22_NumPy.ipynb#scrollTo=aO6ZwGhRUPOt)

Additional official references:

- [NumPy official documentation](https://numpy.org/doc/stable/)
- [NumPy quickstart tutorial](https://numpy.org/doc/stable/user/quickstart.html)
- [NumPy absolute basics for beginners](https://numpy.org/doc/stable/user/absolute_beginners.html)
- [NumPy on GitHub](https://github.com/numpy/numpy)

## Quick reference

| Goal | NumPy syntax |
|---|---|
| Create an array | `np.array(data)` |
| Zeros / ones / constant | `np.zeros(shape)`, `np.ones(shape)`, `np.full(shape, value)` |
| Sequence / evenly spaced | `np.arange(start, stop, step)`, `np.linspace(start, stop, num)` |
| Dimensions / shape / count | `arr.ndim`, `arr.shape`, `arr.size` |
| Type / element bytes / buffer bytes | `arr.dtype`, `arr.itemsize`, `arr.nbytes` |
| Convert dtype | `arr.astype(np.float64)` |
| Index / slice | `arr[index]`, `arr[start:stop:step]` |
| 2D row / column | `arr[row, :]`, `arr[:, column]` |
| Reshape / flatten | `arr.reshape(rows, cols)`, `arr.ravel()` |
| Copy | `arr.copy()` |
| Element-wise arithmetic | `a + b`, `a - b`, `a * b`, `a / b` |
| Matrix multiplication | `a @ b` or `np.matmul(a, b)` |
| Aggregate | `np.sum(arr)`, `np.mean(arr)`, `np.min(arr)`, `np.max(arr)` |
| Boolean filter | `arr[arr > value]` |
| Condition indices | `np.where(condition)` |
| Random generator | `rng = np.random.default_rng(seed=42)` |
| Random integers | `rng.integers(low, high, size=n)` |
| Random floats | `rng.uniform(low, high, size=n)` |
| Random selection | `rng.choice(values, size=n)` |

For a more compact command-by-command guide, see [`docs/quick-reference.md`](docs/quick-reference.md).

---

## Requirements

- Python 3.9 or newer (the notebooks may also work with other compatible versions).
- NumPy.
- JupyterLab or Jupyter Notebook.

Install the packages listed in [`requirements.txt`](requirements.txt).

## Notes about the notebooks

- The two supplied notebooks are retained as the detailed, executable learning material.
- The Session 1 notebook explicitly marks a point where the session stopped and lists aggregation, broadcasting and Boolean masking as upcoming Session 2 subjects. Those topics are covered in the separate NumPy Tutorial notebook in this repository.
- Some cells are prompts, incomplete exercises, or demonstrations intended to illustrate behavior and errors. Read the cell text and comments before running them.
- Small timing and memory comparisons are demonstrations, not universal performance guarantees; results depend on environment and workload.
- This README organizes and explains the topics. It does not replace the examples and cell-by-cell content in the notebooks.

## Contributing

Found a typo, unclear explanation or useful exercise? Open an issue or submit a pull request with a concise description of the change.

---

<div align="center">

**Learn the concepts. Run the code. Practice with arrays.**

</div>
