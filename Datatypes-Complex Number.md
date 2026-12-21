# Datatypes: Complex Number Creation in Python

## Aim
To write a Python program that reads two integers, creates a complex number using them, and prints the complex number along with its real and imaginary parts.

## Algorithm
1. Read the real part as an integer from the user.
2. Read the imaginary part as an integer from the user.
3. Create a complex number using complex(real, imag).
4. Print the complex number, its real part and its imaginary part.

## Program
```python
real = int(input())
imag = int(input())
x = complex(real, imag)

print("Complex number:", x)
print("Real part:", x.real)
print("Imaginary part:", x.imag)
```

## Output
```
Complex number: (3+4j)
Real part: 3.0
Imaginary part: 4.0
```

## Result
Thus, the program was written and executed successfully, and the required output was obtained.
