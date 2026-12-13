---
layout: quote
---

# Looping through dictionaries
Like looping through lists you can also loop through dictionaries

---
layout: quote
---

# Loop through a dictionary

```python {*|3|4}
person = {"name": "Alice", "age": 28, "city": "London"}

for i in person():
    print(i)
```


---
layout: quote
---

# Using .keys() and .values()

Loop through keys with .keys()

```python 
person = {"name": "Alice", "age": 28, "city": "London"}

for key in person.keys():
    print(key)
```

<v-click>

Loop through values with .values()

```python 
for value in person.values():
    print(value)
```

</v-click>

---
layout: quote
---

# Loop through both with .items()

Using the same `person` dictionary:

```python
for key, value in person.items():
    print(f"{key}: {value}")
```


---
layout: quote
---

# How .items() gives you key and value

````md magic-move {lines:true}
```python {*|3}
person = {"name": "Alice", "age": 28}

for key, value in person.items():
    print(f"{key}: {value}")
```

```python {3|4}
person = {"name": "Alice", "age": 28}

for key, value in [("name", "Alice"), ("age", 28)]:
    print(f"{key}: {value}")
```

```python {4}
person = {"name": "Alice", "age": 28}

for key, value in [("name", "Alice"), ("age", 28)]:
    print(f"name: Alice")
```

```python {4}
person = {"name": "Alice", "age": 28}

for key, value in [("name", "Alice"), ("age", 28)]:
    print(f"age: 28")
```

```python {*}
person = {"name": "Alice", "age": 28}

for key, value in person.items():
    print(f"{key}: {value}")
```

````




---
layout: quote
---

# You don't need to memorise .keys()

Looping through a dictionary without any method already gives you the keys — so you can access the values yourself inside the loop. This means `.keys()` is rarely needed in real code.

```python
for key in person:
    value = person[key]
    print(f"{key}: {value}")
```

<v-click>

This produces the same output as `.items()`. The takeaway: **you only really need `.items()` and the default loop** — the rest is good to recognise, not memorise.

</v-click>




---
layout: quote
---

# Useful dictionary methods

```python {*|3|4|5|6}
scores = {"Alice": 92, "Bob": 85, "Charlie": 78}

print(scores.keys())    # All keys
print(scores.values())  # All values
print(scores.items())   # Key-value pairs
print(len(scores))      # Number of entries
```
