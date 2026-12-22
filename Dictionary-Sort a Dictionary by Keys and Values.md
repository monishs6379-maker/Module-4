# 🔤 Dictionary-Python Program to Sort a Dictionary by Keys and Values

This Python program demonstrates how to sort a dictionary:
- Alphabetically by keys
- Alphabetically by values

---

## 🎯 Aim

To write a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order

---

## 🧠 Algorithm

1. **Start the program.**
2. **Define** a dictionary with key-value pairs.
3. **Sort by Keys**:
   - Use `sorted(dictionary.items())`
   - Convert the result to a dictionary using `dict()`
4. **Sort by Values**:
   - Use `sorted(dictionary.items(), key=lambda item: item[1])`
   - Convert the result to a dictionary using `dict()`
5. **Display** the original and sorted dictionaries.
6. **End the program.**

---

## 🧪Program
dict1 = {'banana': 'yellow', 'apple': 'red', 'cherry': 'pink'}

# Sort by keys
key_sort = dict(sorted(dict1.items()))

# Sort by values
value_sort = dict(sorted(dict1.items(), key=lambda item: item[1]))

print("Original Dictionary:", dict1)
print("Sorted by Keys:", key_sort)
print("Sorted by Values:", value_sort)
## Sample Output
Original Dictionary: {'banana': 'yellow', 'apple': 'red', 'cherry': 'pink'}
Sorted by Keys: {'apple': 'red', 'banana': 'yellow', 'cherry': 'pink'}
Sorted by Values: {'apple': 'red', 'cherry': 'pink', 'banana': 'yellow'}
## Result
a Python program that sorts a dictionary's:
- Keys in alphabetical order
- Values in alphabetical order has been successfully executed.

