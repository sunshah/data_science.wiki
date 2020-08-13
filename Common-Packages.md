These are the common packages we will be using:
- [Pandas](#pandas)
- [NumPy](#numpy-numeric-computing-library)
- [Matplotlib](#matplotlib-plotting-in-python)
- [Seaborn](#seaborn-statistical-data-visualization)

# Pandas
The Pandas library is one of the most preferred tools for data scientists to do data manipulation and analysis. The fast, flexible, and expressive Pandas data structures are designed to make real-world data analysis significantly easier.

### Installation
    import pandas as pd

### Pandas Data Structures
**Series**  
A one-dimensional labeled array capable of holding any data type:
    
    s = pd.Series([3, -5, 7, 4],  index=['a',  'b',  'c',  'd'])

**DataFrame**  
A two-dimensional labeled data structure with columns of potentially different types:

    data = {'Country': ['Belgium',  'India',  'Brazil'],                        # Working dictionary
            'Capital': ['Brussels',  'New Delhi',  'Brasilia'],
            'Population': [11190846, 1303171035, 207847528]}
    df = pd.DataFrame(data, columns=['Country',  'Capital',  'Population'])
Note that the first column **1,2,3** is the index and **Country,Capital,Population** are the columns.  
You can specify the row and column labels within the DataFrame parameters:  
`pd.DataFrame(data=None, index=None, columns=None, dtype=None, copy=False)`

### I/O
**Read and Write to CSV**

    pd.read_csv('file.csv', index_col=0)
    df.to_csv('myDataFrame.csv')

**Read multiple sheets from the same file**

    xlsx = pd.ExcelFile('file.xls')
    df = pd.read_excel(xlsx,  'Sheet1')

**Read and Write to Excel**

    pd.read_excel('file.xlsx')
    df.to_excel('dir/myDataFrame.xlsx',  sheet_name='Sheet1')

### Components of a DataFrame
- `df.columns` - Returns the column labels.
- `df.index` - Returns the index (row labels) of DataFrame.
- `df.values()` - Returns values of DataFrame as a list.

### Exploring a DataFrame
- `df.head()` - Returns first n rows. Default value = 5.
- `df.tail()` - Return the last n rows. Default value = 5.
- `df.info()` - Prints information about DataFrame including index and column dytpe and non-null values.
- `df.shape` - Returns shape of DataFrame in terms of *(rows, columns)*.
- `df.size` - Returns the number of elements in the DataFrame.
- `df.dtypes` - Return the dtypes in the DataFrame.

### Reshaping, sorting, transposing
- `df.sort_values(by, axis, ascending, …)` - Sorts by the values along either axis.
- `df.sort_index(axis, level, …)` - Sorts object by labels (along an axis).
- `df.pivot(index, columns, values)` -  Returns reshaped DataFrame organized by given index / column values.
- `df.pivot_table(values, index, columns, …)` - Creates a spreadsheet-style pivot table as a DataFrame.
- `df.transpose(*args, copy)` - Transposes index and columns.


### Indexing, iteration
- `df.at` - Access a single value for a row/column label pair.
- `df.loc` - Access a group of rows and columns by label(s) or a boolean array.
- `df.iloc` - Purely integer-location based indexing for selection by position.
- `df.items()` - Iterate over (column name, Series) pairs.
- `df.iterrows()` - Iterate over DataFrame rows as (index, Series) pairs.

### Group Data
- `df.groupby(by, axis, level, …)` - Groups DataFrame using a mapper or by a Series of columns.

### Combining / comparing / joining / merging
- `df.append(other, ignore_index, …)` - Appends rows of other to the end of caller, returning a new object. Columns in other that are not in the caller are added as new columns.
- `df.compare(other, align_axis, …)` - Compares to another DataFrame and show the differences.
- `df.join(other, on, …)` - Joins columns of another DataFrame.
- `df.merge(right, how, …)` - Merges DataFrame or named Series objects with a database-style join.

### Summarize Data
- `df.describe()` - Computes a summary of statistics pertaining to DataFrame columns.
- `df.value_counts()` - Returns a Series containing counts of unique rows in the DataFrame.
- `df.value_counts(normalize=True)` - Returns proportions rather than frequencies.
- `df.sum()` -  Returns the sum of the values for the requested axis.
- `df.min()` -  Returns the minimum of the values for the requested axis.
- `df.max()` - Return the maximum of the values for the requested axis.
- `df.count` - Counts non-NA cells for each column or row.
- `df.mean()` - Returns the mean of the values for the requested axis.
- `df.median()` - Returns the median of the values for the requested axis.
- `df.var()` - Returns unbiased variance over requested axis.
- `df.std()` - Returns sample standard deviation over requested axis.

### Handling missing data
- `df.isna()` - Detects missing values.
- `df.notna()` - Detects existing (non-missing) values.
- `df.dropna()` - Drops rows with any column having NA/null data.
- `df.fillna(value)` - Replaces all NA/null data with *value*.

# NumPy Numeric Computing Library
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

    a == b                               # Element-wise comparison
    > array([False, True, False],
            [False, False, False])
    a < 2                                # Element-wise comparison
    > array([True, False, False])      
    
    np.array_equal(a,b)                  # Array-wise comparison
     

**Aggregate Functions**

    a.sum()               # Array-wise sum
    a.min()               # Array-wise minimum value
    b.max(axis=0)         # Maximum value of an array row
    b.cumsum(axis=1)      # Cumulative sum of the elements
    a.mean()              # Mean
    b.median()            # Median
    a.corrcoef()          # Correlation Coefficient
    np.std(b)             # Standard deviation

### Array Manipulation
**Transposing Array**

    i = np.transpose(b)      # Permute array dimensions
    i.T                      # Permute array dimensions

**Changing Array Shape**

    b.ravel()                # Flatten the array
    b.reshape(3,2)           # Reshape, but don't change the data

**Adding/Removing Elements**

    b.resize((3,2))          # Return a new array with size (3,2)
    np.append(a,b)           # Append items to new array
    np.insert(a, 1, 5)       # Insert 5 in array a at index 1
    np.delete(a, [1])        # Delete element in a at index 1

**Combining Arrays**

    np.concatenate(a, b, axis=0)                                 # Concatenate arrays
    > array([[1, 2, 3], [1.5, 2.0, 3.2], [4.0, 5.1, 6.0]])
    np.vstack((a,b))                                             # Stack arrays vertically (row-wise)
    > array([[1., 2., 3.,],
             [1.5, 2., 3.2],
             [4., 5.1, 6.]])
    np.hstack((a,b))                                             # Stack arrays horizontally (column-wise)
    > array([[1., 1.5, 4.],
            [2., 2., 5.1],
            [3., 3.2, 6.]])

# Matplotlib Plotting in Python
Data visualization and storytelling with your data are essential skills that every data scientist needs to communicate their findings. Matplotlib is a Python 2D plotting library which produces quality figures in a variety of hardcopy formats and interactive environments across platforms.

### Installation
    import matplotlib.pyplot as plt

### Choose
Matplotlib offers several kinds of plots to work with.

**Basic Line Plot**

    days = [0, 1, 2, 3, 4, 5]
    money_spent = [10, 12, 12, 10, 14, 22]
    plt.plot(days, money_spent)                  # Plot days on x-axis and money_spent on y-axis
    plt.show()

    # Assigned to one plot
    money_spent_2 = [11, 14, 15, 15, 22, 21]     # Second set of y-values
    plt.plot(days, money_spent)
    plt.plot(days, money_spent_2)
    plt.show()

**Scatter Plot**

    plt.scatter(days, money_spent)
    plt.show()

**Histogram**
 
Histograms allow you to explore the dataset and get an idea about the distribution.

    # Create one Histogram
    plt.hist(dataset, range=(0,100), bins=20)
    # Specifiy number of bins (default = 10)
    plt.show()

    # Create multiple Histograms
    plt.hist(values1, alpha=0.5, normed=True)
    plt.hist(values2, histtype='step', linewidth=2 normed=True)
    plt.show()

*Specify **alpha** for opacity or use **hist­type** to draw just the outline.*  
*Use **line­width** to specifiy the linewidth of the outline.*  
*Use the keyword **normed** to normalize the histog­rams*

**Pie Chart**

    payment_names = ["Card Swipe", "Cash", "Apple Pay", "Other"]
    payment_freqs = [270, 77, 32, 11]

    # Creating Pie Chart
    plt.pie(payment_freqs)
    plt.show()

    # Two Methods for Labeling
    # First Method
    plt.legend(payment_names)
    # Second Method (directly when creating)
    plt.pie(payment_freqs, labels=payment_names)
    plt.show()

**Box Plot**

    Z = np.random.normal(0,1,(100,3))
    plt.boxplot(Z)
    plt.show()

### Tweak
You can modify pretty much anything in a plot, including limits, colors, markers, line width and styles, ticks and tick labels, titles, etc.

    plt.plot(days, money_spent, color="black")       # Colors line black

    plt.plot(days, money_spent, linestlye="--")      # Transforms linestyle

    plt.plot(days, money_spent, linewidth=5)         # Specifies line width

    plt.plot(days, money_spent, marker="o")          # Creates markers

### Labeling the Axes

    plt.xlabel("str")
    plt.ylabel("str")
    plt.title("str")  

# Seaborn Statistical Data Visualization
The Python visualization library Seaborn is based on matplotlib and provides a high-level interface for drawing attractive statistical graphics. After you have turned the raw data into understanding, insights and knowledge, Seaborn can help you communicate these findings effectively to your audience.

### Installation

    import seaborn as sns
    import matplotlib.pyplot as plt

### Figure Aesthetics
**Seaborn styles**  

    sns.set()                                      # (Re)set the seaborn default

    sns.set_style(" ")                             # Themes: (called prior to plot)
    -> darkgrid, whitegrid, dark, white, ticks

**Context functions**

    sns.set_context(context="paper", font_scale=1.4, rc={"grid.linewidth": 0.6} )    # Adjust font- and label size  
    -> paper, notebook (default), talk, poster
    -> Arguments for rc parameter:
    {
     'axes.labelsize': 17.6,
     'axes.titlesize': 19.0,
     …
    }  

**Color Palette**

    sns.set_palette("bright")                            # Set the matplotlib color cycle using a seaborn palette
    # Default palettes:
    -> deep, muted, pastel, bright, dark, colorblind

    # If you want to quickly see what a palette looks like
    # Save a palette to a variable:
    palette = sns.color_palette("bright")
    
    # Use palplot and pass in the variable:
    sns.palplot(palette)

### Plotting with Seaborn
**Scatter Plot**

    sns.stripplot(x="x value column", y="y value column", data=df)     # Scatter plot with one categorical variable
    plt.show()

    sns.swarmplot(x="x value column", y="y value column", data=df)     # Categorical scatter plot with non-overlapping points
    plt.show()

**Bar Chart**

    sns.barplot(x="x value column", y="y value column", hue="column to compare", data=df)
    plt.show()

**Count Plot**

    sns.countplot(x="x value column", data=df, palette="bright")       # Show count of observations
    plt.show()

**Box Plot**

    sns.boxplot(x='label', y='value', data=df)
    plt.show()

**Violin Plot**

    sns.violinplot(x='label', y='value', data=df)
    plt.show()

### Further Customizations
- `plt.title("str")` - Add plot title
- `plt.ylabel("str")` - Adjust the label of the y-axis
- `plt.xlabel("str")` - Adjust the label of the x-axis
- `plt.ylim(0,100)` - Adjust the limits of the y-axis
- `plt.xlim(0,10)` - Adjust the limits of the x-axis

### Show or Save Plot
- `plt.show()` - Show the plot
- `plt.savefig("foo.png")` - Save the plot as a figure
- `plt.savefig("foo.png", transparent=True)` - Save transparent figure

### Close & Clear
- `plt.cla()` - Clear an axis
- `plt.clf()` - Clear an entire figure
- `plt.close()` - Close a window