# Longest Valid Parentheses

## Description
This project contains a Python solution to find the length of the longest valid (well-formed) parentheses substring.

## Problem Statement
Given a string containing only '(' and ')', return the length of the longest valid parentheses substring.

### Example

**Input:**
```
)()())
```

**Output:**
```
4
```

## Algorithm Used
- Stack
- Traverse the string from left to right.
- Store indices of opening parentheses.
- Update the maximum valid substring length whenever a matching pair is found.

## Time Complexity
O(n)

## Space Complexity
O(n)

## Language
Python 3

## File Structure
```
main.py
README.md
```

## Author
Abhijeet Singh
