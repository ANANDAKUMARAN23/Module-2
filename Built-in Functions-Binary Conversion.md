# Built-in Functions -Binary Conversion Using Built-in Functions in Python

## 🎯 Aim
To write a Python program to convert the number **16** into its **binary representation** using built-in Python functions.

## 🧠 Algorithm
1. Assign the value `16` to a variable `a`.
2. Use the built-in `bin()` function to convert the number to binary.
3. Print the result.

## 🧾 Program
a = 16
binary_value = bin(a)
print(binary_value)
Add Code Here

## Output
0b10000
## Result
The integer 16 is converted to its binary string representation '0b10000' using Python's built-in bin() function (where 0b indicates binary). If you want the digits without the prefix, use format(a, 'b') or binary_value[2:] (10000).
