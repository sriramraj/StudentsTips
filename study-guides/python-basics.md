# Beginner Python Cheat Sheet

A quick, copy-paste reference of core Python syntax and concepts for students, freshers, and beginners preparing for coding interviews or automation projects.

---

## 1. Variables & Data Types
```python
name = "Aarav"          # str (string)
age = 21                # int (integer)
cgpa = 8.4              # float (decimal)
is_student = True       # bool (boolean)
```

---

## 2. Core Data Structures
```python
# List (ordered, changeable)
skills = ["Python", "SQL", "Git"]
skills.append("Docker")

# Dictionary (key-value pairs)
profile = {"name": "Aarav", "role": "Intern"}
print(profile["role"])

# Tuple (ordered, unchangeable)
coords = (12.97, 77.59)

# Set (unique items only)
unique_tags = {"ai", "python", "ai"}  # {"ai", "python"}
```

---

## 3. Conditionals & Loops
```python
score = 78
if score >= 75:
    print("Distinction")
elif score >= 40:
    print("Pass")
else:
    print("Try again")

# For loop
for skill in skills:
    print(skill)

# While loop
count = 0
while count < 3:
    print(count)
    count += 1
```

---

## 4. Functions
```python
def greet(name, role="Student"):
    return f"Hello {name}, welcome ({role})!"

print(greet("Aarav"))
```

---

## 5. Reading & Writing Files
```python
# Write to a file
with open("notes.txt", "w") as f:
    f.write("Python basics completed!\n")

# Read from a file
with open("notes.txt", "r") as f:
    print(f.read())
```

---

## 6. Quick Error Handling
```python
try:
    num = int("abc")
except ValueError:
    print("Please enter a valid number.")
```

---

> Explore more free guides and career resources at [StudentsTips](https://github.com/studentstips/StudentsTips) | [studentstips.com](https://studentstips.com)
