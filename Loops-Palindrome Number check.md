## Loops in Python: Palindrome Number Checker

## 🎯 Aim

To write a Python program that checks whether a given number is a *palindrome* using loops.

## 🧠 Algorithm

1. Get input from the user and assign it to a variable `n`.
2. Assign the value of `n` to a temporary variable `t`.
3. Initialize a variable `r` to `0` (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `t > 0`:
     - `r = (10 * r) + t % 10`
     - `t = t // 10`
5. After the loop, compare `r` with `n`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program

```python
n = int(input("Enter a number: "))
t = n
r = 0

while t > 0:
    r = (10 * r) + t % 10
    t = t // 10

if r == n:
    print(f"{n} is a palindrome.")
else:
    print(f"{n} is not a palindrome.")
```

## Output

```text
Enter a number: 121
121 is a palindrome.
```

```text
Enter a number: 123
123 is not a palindrome.
```

## Result

Thus, the Python program to check whether a given number is a palindrome using loops has been written, executed, and verified successfully.
