## NumPy – Arrays, Vectorisation, Shape, Axis and Masks

1. AI uses arrays to store and process large amounts of numerical data efficiently.
2. NumPy arrays are faster and more convenient for mathematical operations than regular Python lists.
3. Vectorisation means performing operations on entire arrays without writing explicit loops.
4. Shape tells us the number of rows and columns in an array, accessed using `.shape`.
5. Axis tells NumPy the direction of an operation: `axis=0` works down the rows (column-wise), while `axis=1` works across columns (row-wise).
6. A mask is a Boolean condition used to filter array elements, for example `a[a > 2]`.

### Sketch – 3 × 3 Matrix

```text
       Column 0   Column 1   Column 2
          ↓          ↓          ↓
       ┌──────────┬──────────┬──────────┐
Row 0  │    1     │    2     │    3     │
       ├──────────┼──────────┼──────────┤
Row 1  │    4     │   [5]    │    6     │  ← Selected row
       ├──────────┼──────────┼──────────┤
Row 2  │    7     │    8     │    9     │
       └──────────┴──────────┴──────────┘
                             ↑
                       Selected column
```

- `A[1, :]` → Selects the second row.
- `A[:, 1]` → Selects the second column.
- `A[1, 1]` → Selects the element at row 1, column 1.
- `A.shape` → Returns `(3, 3)`.

### For pyhton practise of numPy, pandas

refer to python-practice repository
