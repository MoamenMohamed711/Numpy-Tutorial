# NumPy Quick Reference

A compact companion to the two notebooks in this repository.

```python
import numpy as np
```

## 1. Create arrays

```python
np.array([1, 2, 3])
np.array([[1, 2], [3, 4]])
np.zeros((2, 3))
np.ones((2, 3))
np.full((2, 2), 7)
np.arange(0, 10, 2)       # stop is exclusive
np.linspace(0, 1, 5)      # includes both endpoints by default
np.eye(3)                 # identity matrix
```

## 2. Inspect arrays

| Attribute | Meaning |
|---|---|
| `arr.ndim` | Number of dimensions |
| `arr.shape` | Length along each dimension |
| `arr.size` | Total number of elements |
| `arr.dtype` | Element data type |
| `arr.itemsize` | Bytes per element |
| `arr.nbytes` | Bytes in the element buffer |

## 3. Data types

```python
arr = np.array([1, 2, 3], dtype=np.int16)
as_float = arr.astype(np.float64)
```

Common types include `bool_`, `int8`, `int32`, `int64`, `float32`, `float64`, and `complex64`. NumPy arrays have a single element dtype; mixed input values may be upcast to a common type.

## 4. Indexing and slicing

```python
x = np.array([10, 20, 30, 40, 50])

x[0]       # first
x[-1]      # last
x[1:4]     # start included, stop excluded
x[:3]      # first three
x[::2]     # every second element
x[::-1]    # reversed

m = np.array([[1, 2, 3], [4, 5, 6]])
m[1, 2]    # row 1, column 2
m[0, :]    # first row
m[:, 1]    # second column
m[:2, 1:]  # submatrix
```

General slice syntax: `array[start:stop:step]`.

## 5. Arithmetic and comparisons

```python
a = np.array([1, 2, 3])
b = np.array([4, 5, 6])

a + 2
a - 2
a * 2
a / 2
a ** 2
a + b             # element-wise
a * b             # element-wise, not matrix multiplication
a @ b             # dot/matrix product for compatible dimensions
a >= 2            # Boolean array
```

Useful vectorized functions:

```python
np.sqrt(a)
np.round(a)
np.floor(a)
np.ceil(a)
np.pi
```

## 6. Aggregations

```python
arr.sum()
arr.mean()
np.median(arr)
arr.std()
arr.var()
arr.min()
arr.max()
arr.argmin()
arr.argmax()
```

For a 2D array, `axis=0` reduces rows (one result per column), while `axis=1` reduces columns (one result per row).

## 7. Shape and flattening

```python
arr.reshape(3, 2)
arr.reshape(3, -1)   # infer one dimension
arr.ravel()          # flatten to one dimension
arr.T                # transpose
```

The total number of elements must remain unchanged when reshaping.

## 8. Filtering

```python
ages[ages >= 18]
ages[(ages >= 18) & (ages < 60)]
ages[ages % 2 == 0]
np.where(ages >= 18, ages, 0)
```

Use `&` for element-wise AND and `|` for element-wise OR. Put each comparison in parentheses.

## 9. Random numbers

```python
rng = np.random.default_rng(42)
rng.integers(1, 10)
rng.uniform(-1, 1, size=(3, 2))
rng.choice(np.array(["apple", "orange", "banana"]))
```

For `integers(low, high)`, `high` is exclusive.

## 10. Broadcasting

NumPy compares dimensions from right to left. Two dimensions are compatible when they are equal or one of them is `1`; missing leading dimensions are treated as `1`.

```python
row = np.array([[1, 2, 3, 4]])       # (1, 4)
col = np.array([[1], [2], [3]])      # (3, 1)
row + col                            # (3, 4)
```

## 11. Views vs. copies

```python
original = np.arange(9).reshape(3, 3)
view = original[:2, :2]          # basic slicing: view
copy = original[:2, :2].copy()   # independent copy
```

Changing `view` can change `original`. Changing `copy` does not change `original`.

## 12. Common debugging checklist

- Check `shape` before combining arrays.
- Check `dtype` before casting or performing arithmetic.
- Check `ndim` when an operation expects a specific number of dimensions.
- Remember that slice stop indices are exclusive.
- Use `.copy()` when you need an independent subset.
- Distinguish element-wise `*` from matrix multiplication `@`.
