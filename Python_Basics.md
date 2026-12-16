# Python Basics

## Introduction

Python is one of the many programming language commonly used in bioinformatics, data science, and machine learning. Its simple syntax and extensive library support make it one of the most popular programming languages in scientific research.

------------------------------------------------------------------------

## Variables and Data Types

Variable are used to store information that can be reference and manipulated throughout the program.

``` python
    x = 5
    name = "Student's Name"
    age = Student's Age
    height = Student's height
    student = True
```

Some common data types include:

| Data Types | Example     |
|------------|-------------|
| Integer    | "5"         |
| Float      | "3.14"      |
| String     | "'Hello'"   |
| Boolean    | "True"      |
| List       | "[1, 2, 3]" |

------------------------------------------------------------------------

## Print Statements

The "print()" function displays information to the screen.

``` python
    print("Hello World")
```

Output:

``` text
    Hello World
```

Variables can also be printed:

``` python
    name = "Student's name"
    print(name)
```

------------------------------------------------------------------------

## User Input

Programs such as Python can accept input from users.

``` python
  name = input("Enter your name:")
  print("Hello", name)
```

------------------------------------------------------------------------
## Syntax

Python uses a relatively simple syntax, making it easier to read and understand than many other programming languages.

However, Python has several important rules.

Case Sensitivity
Python is case-sensitive, meaning uppercase and lowercase letters are treated differently.

sample = "DNA"
Sample = "RNA"

print(sample)
print(Sample)
Output:

DNA
RNA
Although the variable names look similar, Python recognizes them as two separate variables.

Comments
Comments allow programmers to explain their code without affecting how the program runs.

In Python, comments begin with #.

# This is a comment
print("Hello World")
Comments are particularly useful in bioinformatics because they help document analytical steps and make scripts easier to understand and reproduce.

Indentation
Unlike some programming languages, Python uses indentation to organize blocks of code.

For example:

sequence = "ATGC"

if len(sequence) == 4:
    print("Sequence contains 4 nucleotides")
The indentation tells Python that the print() statement belongs to the if statement.

Incorrect indentation can produce an IndentationError.
------------------------------------------------------------------------

## Lists

Lists store multiple values within a single variable.

``` python
  shopping_list = ["milk", "eggs", "cereal", "orange juice"]
```

Call on an element from this list:

``` python
    print(shopping_list[0])
```

Output:

``` text
  milk
```

We can also add items to the list:

``` python
    shopping_list.append("peanut butter")
```

------------------------------------------------------------------------

## Conditional Statements

Conditional statements allow Python to make decisions for us.

``` python
  temp = 80
  
  if temp > 75:
    print("Today's a warm day")
  else:
    print("Today's a cool day")
```

------------------------------------------------------------------------

## Loops

Loops repeat actions multiple times.

### For Loops

``` python
    for i in range(5):
      print(i)
```

Output:

``` text
  0
  1
  2
  3
  4
```

### While Loop

``` python
    count = 0
    
    while count < 3:
      print(count)
      count += 1
```

------------------------------------------------------------------------

## Functions

Functions help organize our reusable code.

``` python
    def greet():
      print("Hello")
```

Call the functions:

``` python
    greet()
```

Functions can also accept parameters:

``` python
    def greet(name):
      print("Hello", name)
      
    greet("Student's name")
```

# Making graphs/ figures in python

Install matplotlib 
import matplotlib.pyplot as plt

1. Define your data
```
x = [1, 2, 3, 4, 5]
y = [2, 4, 6, 8, 10]
```

3. Create the plot
```
plt.plot(x, y, color='blue', marker='o', linestyle='-')

```

4. Add labels and a title
```
plt.title("Simple Line Graph")
plt.xlabel("X-Axis Label")
plt.ylabel("Y-Axis Label")
```

6. Display the graph
```
plt.show()
```

Other types of charts 

```Bar chart. Use plt.bar(x, y) to compare categories.

Scatter plot. Use plt.scatter(x, y) to show individual data points without connecting lines.

Pie chart. Use plt.pie(y, labels=x) to show proportions.

Histogram. Use plt.hist(data) to show frequency distributions.
```

## Working with data in python 
```
pd.read_csv() / pd.read_excel() load experimental data.

df.groupby().agg(): summarize by condition, treatment, or species.

df.merge(): join tables, such as expression data with gene annotations.

df.pivot_table(): reshape data into sample-by-gene matrices.

df.describe(), df.isna().sum(): quick QC and missing-data checks.

np.mean(), np.std(), np.log2(): basic stats and fold-change calculations.
```



------------------------------------------------------------------------
## Installing and Importing Libraries (Bioingormatics)

Installing and Importing Libraries
Python libraries contain additional tools and functions that expand what Python can do.

Installing Libraries
Many libraries can be installed using pip.

For example, in a terminal:

python -m pip install biopython
Importing Libraries
After installing a library, you can import it into your Python script.

For example:

from Bio.Seq import Seq

dna = Seq("ATGCGTAC")

print(dna.reverse_complement())
Output:

GTACGCAT
Here, Biopython calculates the reverse complement of a DNA sequence.
------------------------------------------------------------------------
