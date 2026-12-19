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
<img width="516" height="521" alt="Screenshot 2026-12-19 204557" src="https://github.com/user-attachments/assets/49e16009-9be9-4729-bf2d-3e16b2970de3" />


## Output
<img width="296" height="77" alt="Screenshot 2026-12-19 204603" src="https://github.com/user-attachments/assets/44dba8dd-2d33-42f6-8461-3faddf16b075" />


## Result
The Python program successfully checks whether a given number is a palindrome by reversing its digits using a while loop and comparing the reversed number with the original input.
