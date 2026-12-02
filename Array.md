# **Unit 1: Arrays / Lists in Data Structures and Algorithms (DSA)**

# **1.1 Introduction and Definition of an Array**

## **Introduction to Array**

An Array is a linear data structure used to store multiple elements of the same data type under a single variable name.
Each element is stored at a specific position called an index.

**Example:**
Suppose we want to store the marks of five students:

```
marks = [75, 80, 85, 90, 95]
```

Instead of creating five different variables, we can store all values in one array or list.

### **Array Diagram**

<img width="796" height="177" alt="image" src="https://github.com/user-attachments/assets/78337301-4eaf-4646-9cdd-bf9299e8de27" />


### **Definition of Array**

An Array is a linear data structure that stores a collection of elements of the same data type in contiguous memory locations, and each element can be accessed using its index.

### **Characteristics of an Array**

1. Stores multiple elements under one variable name.
2. Elements are accessed using indexes.
3. In a traditional static array, size is fixed.
4. Elements are generally of the same data type.
5. Supports easy and fast access using indexes.
6. Elements are stored in continuous memory locations.

### **Advantages of Array**

- Easy to store multiple values.
- Fast access using index.
- Simple to implement.
- Useful for sorting and searching.
- Reduces the need for multiple variables.

### **Disadvantages of Array**

- Fixed size in traditional static arrays.
- Insertion and deletion can be costly.
- Requires contiguous memory allocation.
- Inserting elements may require shifting other elements.

### **Types of Arrays**

Arrays are mainly classified into:

1. One-Dimensional Array (1D)
2. Two-Dimensional Array (2D)
3. Multidimensional Array

**1. One-Dimensional Array**

A one-dimensional array stores elements in a single row or linear sequence.

Example:

```
numbers = [10, 20, 30, 40, 50]
```

Diagram:

```
+----+----+----+----+----+
| 10 | 20 | 30 | 40 | 50 |
+----+----+----+----+----+
  0    1    2    3    4
```

**2. Two-Dimensional Array**

A two-dimensional array stores elements in rows and columns, similar to a table or matrix.

Example:

```
matrix = [    [1, 2, 3],    [4, 5, 6],    [7, 8, 9]]
```

Diagram:

```
+---+---+---+
| 1 | 2 | 3 |
+---+---+---+
| 4 | 5 | 6 |
+---+---+---+
| 7 | 8 | 9 |
+---+---+---+
```

**3. Multidimensional Array**

An array having more than two dimensions is called a multidimensional array.

Example:

```
arr = [    [[1, 2], [3, 4]],    [[5, 6], [7, 8]]]
```

# **1.2 Memory Allocation and Indexing**

## **A. Memory Allocation**

Memory allocation means reserving space in the computer's memory to store array elements.

In traditional arrays, elements are stored in contiguous (continuous) memory locations.

### **Example**

Suppose an integer array contains five elements:

```
arr = [10, 20, 30, 40, 50]
```

Assume each integer occupies 4 bytes and the starting memory address is 1000.

| Index | Value | Memory Address |
| ----- | ----- | -------------- |
| 0     | 10    | 1000           |
| 1     | 20    | 1004           |
| 2     | 30    | 1008           |
| 3     | 40    | 1012           |
| 4     | 50    | 1016           |

### **Memory Diagram**

```
Address     Value
+---------+------+
|  1000   |  10  |
+---------+------+
|  1004   |  20  |
+---------+------+
|  1008   |  30  |
+---------+------+
|  1012   |  40  |
+---------+------+
|  1016   |  50  |
+---------+------+
```

Notice that each element occupies the next 4 bytes.

### **Array Address Calculation Formula**

The address of an array element can be calculated using:

\\[ LOC(A[i])=BA+(i\times W) \\]

Where:

- LOC(A[i]) = Address of the required element.
- BA = Base address (starting address).
- i = Index of the element.
- W = Size of each element in bytes.

**Example:**

Given:

- Base address = 1000
- Index = 3
- Element size = 4 bytes

Find the address of A[3].

\\[ LOC(A[3])=1000+(3\times4) \\]

\\[ =1000+12 \\]

\\[ \boxed{1012} \\]

Therefore, the address of A[3] is 1012.

*Note: This formula describes a conventional zero-based, contiguous array. Python lists internally store references to objects, so their memory layout is different.*

## **B. Indexing**

Indexing means accessing an array element using its position number.

In most programming languages, array indexing starts from 0.

Example:

```
arr = [10, 20, 30, 40, 50]
```

| Index | Element |
| ----- | ------- |
| 0     | 10      |
| 1     | 20      |
| 2     | 30      |
| 3     | 40      |
| 4     | 50      |

Python program:

```
arr = [10, 20, 30, 40, 50]
print(arr[0])
print(arr[2])
print(arr[4])
```

Output:

```
10
30
50
```

### **Types of Indexing**

**1. Positive Indexing**

Starts from the beginning of the array using index 0.

```
arr = [10, 20, 30, 40]
print(arr[0])  # 10
print(arr[1])  # 20
```

**2. Negative Indexing**

Starts accessing elements from the end using -1.

```
arr = [10, 20, 30, 40]
print(arr[-1])  # 40
print(arr[-2])  # 30
```

### **Advantages of Indexing**

- Direct access to elements.
- Fast element retrieval.
- Easy modification of values.
- Useful for searching and sorting.

# **1.3 Operations on 1-D and 2-D Arrays/Lists**

An array supports different operations to manage and manipulate elements.

The main operations are:

1. Traversal
2. Insertion
3. Deletion
4. Searching
5. Updating
6. Sorting
7. Merging

## **A. Operations on 1-D Array**

### **1. Traversal**

**Definition:** Traversal means visiting and displaying every element of an array one by one.

Example:

```
arr = [10, 20, 30, 40, 50]
for i in arr:
   print(i)
```

Output:

```
10
20
30
40
50
```

Algorithm:

1. Start.
2. Initialize the array.
3. Visit each element from first to last.
4. Display each element.
5. Stop.

### **2. Insertion**

**Definition:** Insertion means adding a new element at a specific position in an array.

Example:

Original array:

```
10  20  30  40
```

Insert 25 at index 2.

After insertion:

```
10  20  25  30  40
```

Python program:

```
arr = [10, 20, 30, 40]
arr.insert(2, 25)
print(arr)
```

Output:

```
[10, 20, 25, 30, 40]
```

### **3. Deletion**

**Definition:** Deletion means removing an element from an array.

Example:

Original:

```
10  20  30  40  50
```

Delete 30.

After deletion:

```
10  20  40  50
```

Python program:

```
arr = [10, 20, 30, 40, 50]
arr.remove(30)
print(arr)
```

Output:

```
[10, 20, 40, 50]
```

To delete by index:

```
arr = [10, 20, 30, 40]
del arr[2]
print(arr)
```

Output:

```
[10, 20, 40]
```

### **4. Searching**

**Definition:** Searching means finding a particular element in an array.

Example:

```
arr = [10, 20, 30, 40, 50]
search = 30
if search in arr:
  print("Element Found")
else:
   print("Element Not Found")
```

Output:

```
Element Found
```

**Linear Search Algorithm:**

1. Start from the first element.
2. Compare each element with the search value.
3. If matched, return its position.
4. Otherwise, move to the next element.
5. If the array ends, display not found.

### **5. Updating**

**Definition:** Updating means changing the value of an existing array element.

Example:

Original:

```
10  20  30  40
```

Update index 2 to 35.

After updating:

```
10  20  35  40
```

Python program:

```
arr = [10, 20, 30, 40]
arr[2] = 35
print(arr)
```

Output:

```
[10, 20, 35, 40]
```

### **6. Sorting**

**Definition:** Sorting means arranging array elements in ascending or descending order.

Example:

```
arr = [50, 10, 40, 20, 30]
arr.sort()
print(arr)
```

Output:

```
[10, 20, 30, 40, 50]
```

Descending order:

```
arr.sort(reverse=True)
print(arr)
```

Output:

```
[50, 40, 30, 20, 10]
```

### **7. Merging**

**Definition:** Merging means combining two or more arrays into a single array.

Example:

```
a = [10, 20, 30]
b = [40, 50, 60]
c = a + bprint(c)
```

Output:

```
[10, 20, 30, 40, 50, 60]
```

## **B. Operations on 2-D Arrays**

A 2-D array stores data in rows and columns.

Example:

```
arr = [    [10, 20, 30],    [40, 50, 60],    [70, 80, 90]]
```

### **1. Traversal of 2-D Array**

Traversal means visiting all elements row by row.

Python program:

```
arr = [    [10, 20, 30],    [40, 50, 60],    [70, 80, 90]]
for row in arr:
   for element in row:
    print(element, end=" ")
   print()
```

Output:

```
10 20 30
40 50 60
70 80 90
```

### **2. Insertion in 2-D Array**

In Python, we can insert a new row using `append()`.

```
arr = [    [10, 20],    [30, 40]]
arr.append([50, 60])
for row in arr:
  print(row)
```

Output:

```
[10, 20]
[30, 40]
[50, 60]
```

### **3. Deletion in 2-D Array**

We can delete a row using `pop()`.

```
arr = [    [10, 20],    [30, 40],    [50, 60]]
arr.pop(1)
print(arr)
```

Output:

```
[[10, 20], [50, 60]]
```

### **4. Searching in 2-D Array**

We can search an element using nested loops.

```
arr = [    [10, 20, 30],    [40, 50, 60],    [70, 80, 90]]
search = 50
found = False
for i in range(len(arr)):
   for j in range(len(arr[i])):
    if arr[i][j] == search:
         print("Element Found at:", i, j)
          found = True

if not found:
  print("Element Not Found")
```

Output:

```
Element Found at: 1 1
```

Here, 1 is the row index and 1 is the column index.

### **5. Updating in 2-D Array**

We can update an element using its row and column indexes.

```
arr = [    [10, 20],    [30, 40]]
arr[1][1] = 45
print(arr)
```

Output:

```
[[10, 20], [30, 45]]
```

### **6. Addition of Two Matrices**

Matrix addition means adding corresponding elements of two matrices.

Example:

<img width="915" height="287" alt="image" src="https://github.com/user-attachments/assets/66ed5b66-ed94-477b-ae29-67c837102c63" />

Python program:

```
A = [    [1, 2],    [3, 4]]
B = [    [5, 6],    [7, 8]]
C = [    [0, 0],    [0, 0]]
for i in range(2):
    for j in range(2):
        C[i][j] = A[i][j] + B[i][j]

print("Addition of Matrices:")

for row in C:
   print(row)
```

Output:

```
Addition of Matrices:
[6, 8]
[10, 12]
```

### **7. Transpose of a Matrix**

Transpose means converting rows into columns and columns into rows.

Example:

<img width="661" height="297" alt="image" src="https://github.com/user-attachments/assets/6d0b1579-ab0f-42df-85db-6fa8fc4bbd64" />

Python program:

```
A = [    [1, 2, 3],    [4, 5, 6]]
for i in range(3):
   for j in range(2):
      print(A[j][i], end=" ")
    print()
```

Output:

```
1 4
2 5
3 6
```

# **1.4 Arrays and Their Applications**

Arrays are used in many real-world applications because they allow us to store and process multiple values efficiently.

### **Important Applications of Arrays**

**1. Student Marks Management**

Arrays store marks of multiple students.

```
marks = [75, 80, 85, 90, 95]
print("Student Marks:", marks)
print("Total:", sum(marks))
print("Average:", sum(marks) / len(marks))
```

**2. Searching and Sorting**

Arrays are used to implement searching algorithms such as:

- Linear Search
- Binary Search

Sorting algorithms:

- Bubble Sort
- Selection Sort
- Insertion Sort
- Merge Sort
- Quick Sort

**3. Matrix Operations**

Two-dimensional arrays are used for:

- Matrix addition.
- Matrix multiplication.
- Matrix transpose.
- Scientific calculations.

**4. Image Processing**

Digital images are represented using arrays of pixels.

For example, a grayscale image can be represented by a 2-D array where each element represents pixel intensity.

**5. Database Management**

Arrays can temporarily store and process records such as:

- Employee IDs.
- Student marks.
- Product prices.
- Customer information.

**6. Game Development**

Arrays are used to store:

- Game scores.
- Player positions.
- Game boards.
- Character information.

**7. Mathematical Calculations**

Arrays are used in:

- Statistics.
- Scientific computing.
- Numerical analysis.
- Machine learning.

# **1.5 Sparse Matrices**

## **Introduction**

A Sparse Matrix is a matrix in which most of the elements are zero.

In a sparse matrix, the number of zero elements is much greater than the number of non-zero elements.

### **Definition**

A Sparse Matrix is a matrix that contains mostly zero elements and only a few non-zero elements.

### **Example**

Consider the following matrix:

<img width="815" height="150" alt="image" src="https://github.com/user-attachments/assets/0b08e2dd-cb2b-462d-ad38-c37d8eb3a000" />

Here:

- Total elements = 16
- Zero elements = 13
- Non-zero elements = 3

<img width="835" height="291" alt="image" src="https://github.com/user-attachments/assets/3cefa367-c3eb-4c71-adb4-d6130278a1d1" />


### **Advantages of Sparse Matrix**

1. Saves memory space.
2. Reduces unnecessary storage of zero values.
3. Improves efficiency for suitable matrix operations.
4. Useful for handling large datasets.

### **Disadvantages**

1. Implementation is more complex.
2. Accessing elements can be slower in some representations.
3. Requires special storage techniques.

## **Representation of Sparse Matrix**

There are different ways to represent sparse matrices.

### **1. Triplet Representation (3-Tuple Representation)**

In this method, we store only non-zero elements along with their row and column indexes.

The first row stores:

- Total number of rows.
- Total number of columns.
- Total number of non-zero elements.

Consider:

<img width="928" height="155" alt="image" src="https://github.com/user-attachments/assets/1d62a84a-8c8d-4346-972d-16b8ccd5cdcc" />

Triplet representation:

| Row | Column | Value |
| --- | ------ | ----- |
| 4   | 4      | 3     |
| 0   | 2      | 3     |
| 2   | 0      | 5     |
| 3   | 3      | 8     |

Explanation:

- First row: 4 rows, 4 columns, 3 non-zero elements.
- Second row: Value 3 at row 0, column 2.
- Third row: Value 5 at row 2, column 0.
- Fourth row: Value 8 at row 3, column 3.

### **Python Program for Sparse Matrix Representation**

```
matrix = [    [0, 0, 3, 0],    [0, 0, 0, 0],    [5, 0, 0, 0],    [0, 0, 0, 8]]
sparse = []
rows = len(matrix)
cols = len(matrix[0])
count = 0
for i in range(rows):
    for j in range(cols):
       if matrix[i][j] != 0:
            sparse.append([i, j, matrix[i][j]])
           count += 1

print("Rows Columns Values")
print(rows, cols, count)
for item in sparse:
    print(item[0], item[1], item[2])
```

Output:

```
Rows Columns Values
4 4 3

0 2 3
2 0 5
3 3 8
```

### **Applications of Sparse Matrix**

1. Graph representation.
2. Scientific computing.
3. Machine learning.
4. Image processing.
5. Network analysis.
6. Recommendation systems.

# **1.6 String Manipulation Using Arrays**

## **Introduction to String**

A String is a sequence of characters stored together and used to represent text.

Example:

```
name = "PANKAJ"
```

Here, each character has an index.

### **String Diagram**

**String: PANKAJ**

<img width="807" height="182" alt="image" src="https://github.com/user-attachments/assets/7be83f99-f44e-41fe-8ac7-83dd8cea9fb4" />

### **Definition of String**

A String is a collection or sequence of characters used to represent words, sentences, and other textual information.

In Python, strings are immutable, meaning their individual characters cannot be changed directly.

## **Important String Operations**

### **1. Traversal**

Traversal means accessing each character of a string one by one.

```
name = "PANKAJ"for ch in name:    print(ch)
```

Output:

```
P
A
N
K
A
J
```

### **2. Finding String Length**

The `len()` function returns the total number of characters.

```
name = "PANKAJ"print(len(name))
```

Output:

```
6
```

### **3. String Concatenation**

Concatenation means joining two or more strings.

```
a = "Hello"b = "World"c = a + " " + bprint(c)
```

Output:

```
Hello World
```

### **4. String Slicing**

Slicing means extracting a part of a string.

Syntax:

```
string[start:end]
```

Example:

```
name = "PANKAJ"print(name[0:3])print(name[2:5])
```

Output:

```
PAN
NKA
```

### **5. String Reversing**

Reversing means displaying a string from the last character to the first character.

```
name = "PANKAJ"print(name[::-1])
```

Output:

```
JAKNAP
```

### **6. String Searching**

Searching means finding a particular character or substring.

```
name = "PANKAJ"
if "K" in name:
    print("Character Found")
else:
  print("Character Not Found")
```

Output:

```
Character Found
```

### **7. String Replacement**

Replacement means replacing an existing character or word with another.

```
text = "Hello World"
new_text = text.replace("World", "Python")
print(new_text)
```

Output:

```
Hello Python
```

### **8. Changing Uppercase and Lowercase**

Python provides `upper()` and `lower()` methods.

```
name = "Pankaj"print(name.upper())print(name.lower())
```

Output:

```
PANKAJ
pankaj
```

### **9. Counting Characters**

The `count()` method counts how many times a character appears.

```
name = "PROGRAMMING"print(name.count("M"))
```

Output:

```
2
```

### **10. Checking Palindrome String**

A palindrome is a word that reads the same forward and backward.

Examples:

- MADAM
- LEVEL
- NITIN

Python program:

```
text = input("Enter a string: ")if text == text[::-1]:    print("Palindrome")else:    print("Not Palindrome")
```

Output:

```
Enter a string: MADAM
Palindrome
```

### **Applications of String Manipulation**

1. Text editors.
2. Search engines.
3. Password validation.
4. Data processing.
5. Web applications.
6. Text searching and matching.
7. Natural Language Processing (NLP).

# **7. Important Time Complexity of Array Operations**

Time complexity tells us how much time an operation takes as the number of elements increases.

| Operation                        | Time Complexity |
| -------------------------------- | --------------- |
| Access by index                  | O(1)            |
| Traversal                        | O(n)            |
| Linear search                    | O(n)            |
| Binary search (sorted array)     | O(log n)        |
| Update by index                  | O(1)            |
| Insertion at beginning           | O(n)            |
| Deletion at beginning            | O(n)            |
| Insertion at end (dynamic array) | O(1) amortized  |
| Deletion at end                  | O(1)            |

For a 2-D array with `m` rows and `n` columns:

- Traversal: O(m × n)
- Searching: O(m × n)
- Access by row and column index: O(1)

# **8. Important Differences for Examinations**

## **Array vs List in Python**

| Array                                                 | Python List                          |
| ----------------------------------------------------- | ------------------------------------ |
| Traditional array generally stores same-type elements | Can store different data types       |
| Often has fixed size                                  | Dynamic size                         |
| Requires contiguous memory                            | Stores references in a dynamic array |
| May require an array module or NumPy in Python        | Built-in data structure              |
| Used for efficient numerical storage                  | Used for general-purpose collections |

## **Normal Matrix vs Sparse Matrix**

| Normal Matrix                   | Sparse Matrix                        |
| ------------------------------- | ------------------------------------ |
| Contains many non-zero elements | Contains mostly zero elements        |
| Stores all elements             | Can store only non-zero elements     |
| May require more memory         | Can save memory                      |
| Simple representation           | Special representation is often used |

## **String vs Array**

| String                 | Array                            |
| ---------------------- | -------------------------------- |
| Stores characters      | Stores elements                  |
| Used for text          | Used for different types of data |
| Immutable in Python    | Python lists are mutable         |
| Accessed using indexes | Accessed using indexes           |

# **9. Important Questions for MCA Examination**

These are important questions to prepare from Unit 1.

### **2 Marks Questions**

1. Define an Array.
2. What is indexing?
3. What is memory allocation?
4. What is a one-dimensional array?
5. What is a two-dimensional array?
6. Define traversal.
7. What is insertion?
8. What is deletion?
9. Define sparse matrix.
10. What is string manipulation?
11. What is string slicing?
12. What is string concatenation?

### **4–5 Marks Questions**

1. Explain memory allocation in arrays with an example.
2. Explain different types of arrays.
3. Explain various operations on a 1-D array.
4. Explain operations on a 2-D array.
5. Explain applications of arrays.
6. Explain sparse matrix with triplet representation.
7. Explain different string manipulation operations with examples.
8. Differentiate between 1-D and 2-D arrays.

### **8–10 Marks Questions**

1. Explain arrays, their characteristics, advantages and disadvantages.
2. Explain memory allocation and indexing with suitable examples.
3. Explain all operations on 1-D and 2-D arrays with Python programs.
4. Explain sparse matrices and their representation with suitable examples.
5. Explain string manipulation operations with suitable Python programs.
6. Explain different applications of arrays in real-world applications.

# **10. Quick Revision Notes**

| Topic                  | Remember                           |
| ---------------------- | ---------------------------------- |
| Array                  | Collection of elements             |
| Indexing               | Accessing elements using positions |
| Base Address           | Starting memory address            |
| Traversal              | Visiting all elements              |
| Insertion              | Adding an element                  |
| Deletion               | Removing an element                |
| Searching              | Finding an element                 |
| Updating               | Modifying an element               |
| Sorting                | Arranging elements                 |
| Merging                | Combining arrays                   |
| 1-D Array              | Single row                         |
| 2-D Array              | Rows and columns                   |
| Sparse Matrix          | Mostly zero elements               |
| Triplet Representation | Row, Column, Value                 |
| String                 | Sequence of characters             |
| Concatenation          | Joining strings                    |
| Slicing                | Extracting part of a string        |
| Palindrome             | Same forward and backward          |

## **11. Practical Programs You Should Practise**

For your MCA DSA practical and theory examinations, give special attention to these programs:

**DSA Practice Checklist**

0/15 completed

Array operations (insert, delete, search, update, display)

Find largest and smallest element in an array

Linear search

Binary search

Bubble sort

Selection sort

Insertion sort

Addition of two matrices

Transpose of a matrix

Multiplication of two matrices

Sparse matrix triplet representation

String reversal

Palindrome checking

Count vowels and consonants

String character frequency

Reset checklist

**My advice:** For this unit, focus especially on array insertion, deletion, searching, sorting, matrix operations, sparse matrix representation, and string manipulation. Practise drawing memory diagrams and writing Python programs without looking at the answers. These will help you in both theory and practical examinations.
