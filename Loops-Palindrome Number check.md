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

<img width="532" height="289" alt="{2302584A-5A74-4A0F-98BC-5CC1583EDBE8}" src="https://github.com/user-attachments/assets/1c1f3c51-7a03-47a3-8529-d97a6f202990" />

## Output

<img width="458" height="238" alt="{26E95A5A-430E-4FEB-B77A-16CF473055FE}" src="https://github.com/user-attachments/assets/186c4d24-ad3e-4a57-9796-f4c17a230113" />

## Result
Thus the python prpgram to check whether the given number is palindrome or not has been successfully executed.
