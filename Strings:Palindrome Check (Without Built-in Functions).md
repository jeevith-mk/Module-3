# Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
```
a='google'
if a==a[::-1]:
    print("The string is palindrome")
else:
    print("The string is not a palindrome")
```

## Output

<img width="654" height="187" alt="{77FA7531-5FAA-44C3-9332-6B1BD7849639}" src="https://github.com/user-attachments/assets/731f6e3f-966a-4a7c-8889-d8f2a62a96a7" />

## Result
Code run successfully
