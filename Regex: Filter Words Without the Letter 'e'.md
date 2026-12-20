# Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
```
import re 
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']
string=(' ').join(items)
l1=[]
for i in string.split():
    if re.findall(r'e',i):
        pass
    else:
        l1.append(i)
print(l1)
```
## Output

<img width="513" height="116" alt="{BBACC9E7-BE2C-499C-9A24-9F0375430D08}" src="https://github.com/user-attachments/assets/68dc9315-b845-4c30-8a57-926a2039c07a" />

## Result
ode run successfully
