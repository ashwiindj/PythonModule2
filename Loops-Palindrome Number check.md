## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
```
num = int(input("Enter a number: "))

temp = num
rev = 0

while temp > 0:
    rev = (10 * rev) + (temp % 10)
    temp = temp // 10

if rev == num:
    print("Palindrome")
else:
    print("Not a Palindrome")
```
## Output
<img width="237" height="67" alt="image" src="https://github.com/user-attachments/assets/23bc357d-b17a-427a-82d4-a46c14087325" /><br>
<img width="227" height="65" alt="image" src="https://github.com/user-attachments/assets/69420f2a-b605-47e5-8941-7a675d551537" />

## Result
Thus, the Python program to check whether a given number is a palindrome using a while loop was successfully executed and the output was verified.
