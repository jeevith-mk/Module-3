# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program
```
remove=input('Enter a string: ')
n=int(input("Enter a number: "))
a=''
for i in remove:
    if i!=remove[n]:
        a=a+i
    else:
        a=a+' '
print(a)
```

## Output

<img width="553" height="195" alt="{6C9914CC-340D-4F75-BFB1-A368A1FB43A1}" src="https://github.com/user-attachments/assets/f8f803b3-5e3b-4036-8c49-cf9c2d8a701c" />

## Result
Code run successfully
