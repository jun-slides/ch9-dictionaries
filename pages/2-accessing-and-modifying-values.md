---
layout: quote
---

# Reading values

```python {*|3|4|7}
person = {"name": "Alice", "age": 28, "city": "London"}

print(person["name"])   # Alice
print(person["age"])    # 28

# f-strings with dictionaries (note: use different quote types)
print(f"{person['name']} is {person['age']} years old.")
```




---
layout: quote
---

# Adding and updating

```python {*|4|7|9}
person = {"name": "Alice", "age": 28}

# Add new key
person["city"] = "London"

# Update existing key
person["age"] = 29

print(person)
```


---
layout: quote
---

# Removing values

```python {*|4|7|8-9}
person = {"name": "Alice", "age": 28, "city": "London"}

# Remove and discard
del person["city"]

# Remove and get the value back
removed = person.pop("age")
print(f"Removed: {removed}")
print(person)
```


---
layout: quote
---

# Checking if a key exists

```python {*|3|4|6}
person = {"name": "Alice", "age": 28}

if "email" in person:
    print(person["email"])
else:
    print("No email on file.")
```

<v-click>

[QUESTION] What happens if you try `person["email"]` when it doesn't exist?

</v-click>


---
layout: quote
---

# KeyError

If you try to access a key that doesn't exist, Python raises a **KeyError**:

```python
person = {"name": "Alice", "age": 28}
print(person["email"])  # KeyError: 'email'
```


---
layout: quote
---

# The safe alternative: .get()

`.get()` returns `None` (or a default you choose) instead of crashing:

```python {*|3|4|5}
person = {"name": "Alice", "age": 28}

print(person.get("email"))           # None — no crash
print(person.get("email", "N/A"))    # N/A — your own default
print(person.get("name", "Unknown")) # Alice — key exists, returns the value
```




<v-click>

[TRY IT] Try accessing a key that doesn't exist with `[]` — see the error. Then try the same with `.get()`.

</v-click>

<v-click>

[QUESTION] When would you prefer `.get()` over `[]`?

</v-click>
