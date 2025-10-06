Problem 1 
Title - Sum of Distinct Elements using Arrays

Description

This is an Algorithm that finds the sum of all distinct elements from two sets using arrays and nested loops.

 Algorithm Summary

Initialize two arrays and sum = 0.

Compare each element of the first array with the second array.

Add elements that are not found in the other array.

Repeat for the second array.

Print the total sum.
Example

Input:
Set1 = [3, 1, 7, 9]
Set2 = [2, 4, 1, 9, 3]
Output:
Sum of distinct elements = 13

Concepts Used

Arrays

Nested loops

Conditional logic (IF, BREAK)

Variable tracking



Problem 2 
Title - Dot Product and Orthogonal Vector Detection (Array-Based Algorithm)

 Description

This program calculates the dot (scalar) product of two vectors using arrays and determines if they are orthogonal. Two vectors are orthogonal if their dot product equals zero.

 Features

Implements both a procedure (pass-by-reference) and a function (return type).

Uses arrays to represent vectors.

Demonstrates nested loops and parameter passing.

Includes clear comments and modular design.

 Algorithm Summary

Read number of vector pairs.

For each pair:

Read the size of each vector (n).

Input elements for both vectors.

Call dot_product (procedure or function) to compute their scalar product.

Display whether they are orthogonal (dot product = 0).

Concepts Used

Arrays

Loops (including nested)

Functions and Procedures

Pass-by-Value and Pass-by-Reference

Conditional Logic

Example

Input:

n = 3
v1 = [2, 3, -4]
v2 = [1, -8, 6]


Output:

Dot product = 2*1 + 3*(-8) + (-4)*6 = -46
Vectors are not orthogonal.


If dot product = 0:

Vectors are orthogonal.
