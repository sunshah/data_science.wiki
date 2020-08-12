These are the common packages we will be using:

# pandas
- What is it?
- What is a DataFrame?
- How do you create one?

# NumPy: Numeric Computing Library
NumPy (Numerical Python) is one of the core packages for numerical computing in Python. It provides a high-performance multidimensional array object, and tools for working with these arrays. NumPy offers a great alternative to Python lists, as NumPy arrays are more compact, allow faster access in reading and writing items, and are more convenient and more efficient overall. 

NumPy major contributions are:
- Multi-dimensional array and matrix data structures
- Large number of mathematical, algebraic, and transformation functions
- Efficient collections with vectorized operations

### Installation
    import numpy as np

### Creating arrays
    a = np.array([1, 2, 3])         # 1D
    b = np.array([1.5, 2.0, 3.2],   # 2D
                 [4.0, 5.1, 6.0])
**Note:** NumPy arrays can contain only one type!

### Inspecting arrays
- `a.shape` - Array dimensions
- `len(a)` - Length of array 
- `a.ndim` - Number of array dimensions
- `a.size` - Number of array elements
- `b.dtype` - Data type of array elements
- `b.dtype.name` - Name of data type
- `b.astype(int)` - Convert an array to a different type

### Subsetting, Slicing, and Indexing
**Subsetting**
 
    a[2]      # Select the element at the 2nd index 
    > 3
    b[1,2]    # Select the element at row 1, column 2 (equivalent to b[1][2])
    > 6.0

**Slicing**

We use the notation **[start:end]** to slice arrays, where start is *inclusive* and end is *exclusive*.

    a[0:2]                # Select elements at index 0 and 1
    > array([1, 2])
    
    b[0:2,1]              # Select elements at rows 0 and 1 in column 1
    > array([2.0, 5.1])

    a[:2]                 # Select elements from beginning to index 1
    > array([1, 2])

    a[1:]                 # Select elements from index 1 to end
    > array([2, 3])

**Boolean Indexing**

    a[a < 2]         # Select elements from a less than 2
    > array([1])

### Array Mathematics
**Arithmetic Operations**    

    a - b                          # Subtraction
    > array([-0.5, 0., -0.2],
            [-3., -3.1, -3.])
    np.subtract(a,b)               # Subtraction

    b + a
    > array([2.5, 4., 6.2],        # Addition
            [5., 7.1, 9.])
    np.add(b,a)                    # Addition
    
    a / b                          # Division
    np.divide(a,b)

    a * b                          # Multiply
    np.multiply(a,b)

    np.exp(b)       # Exponentiation
    np.sqrt(b)      # Square Root
    np.sin(a)       # Print sines of an array
    np.cos(b)       # Element-wise cosine 
    np.log(a)       # Element-wise natural logarithm

**Comparison**

**Aggregate Functions**

### Array Manipulation
**Transposing Array**

**Changing Array Shape**

**Adding/Removing Elements**

**Combining Arrays**

# seaborn

# matplotlib
