---
layout: quote
zoom: 0.9
---

# Nested dictionaries

Dictionaries can contain other dictionaries — useful when a value itself has multiple pieces of information:

````md magic-move {lines:true}
```python 
student = {
    "name": "Alice",
    "math": 92,
    "english": 88,
    "science": 95
    "email": "alice@school.com",
    "phone": "555-1234"
}

```


```python 
student = {
    "name": "Alice",
    "score_math": 92,
    "score_english": 88,
    "score_science": 95
    "contact_email": "alice@school.com",
    "contact_phone": "555-1234"
}
```


```python 
student = {
    "name": "Alice",
    "grades": {
        "math": 92,
        "english": 88,
        "science": 95
    },
    "contact_email": "alice@school.com",
    "contact_phone": "555-1234"
}
```

```python 
student = {
    "name": "Alice",
    "grades": {
        "math": 92,
        "english": 88,
        "science": 95
    },
    "contact": {
        "email": "alice@school.com",
        "phone": "555-1234"
    }
}

```


```python {*|3-7|8-11|14|15|16}
student = {
    "name": "Alice",
    "grades": {
        "math": 92,
        "english": 88,
        "science": 95
    },
    "contact": {
        "email": "alice@school.com",
        "phone": "555-1234"
    }
}

print(student["name"])               # Alice
print(student["grades"]["math"])     # 92
print(student["contact"]["email"])   # alice@school.com
```
````


---
layout: quote
---

# How a nested lookup resolves

````md magic-move {lines:true}
```python {*|9}
student = {
    "name": "Alice",
    "grades": {
        "math": 92, 
        "english": 88
    }
}

print(student["grades"]["math"])
```

```python {9}
student = {
    "name": "Alice",
    "grades": {
        "math": 92, 
        "english": 88
    }
}

print({"math": 92, "english": 88}["math"])
```

```python {9}
student = {
    "name": "Alice",
    "grades": {
        "math": 92, 
        "english": 88
    }
}

print(92)
```

```python {*}
student = {
    "name": "Alice",
    "grades": {
        "math": 92, 
        "english": 88
    }
}

print(student["grades"]["math"])
```

````

<v-click>

[QUESTION] How would you access Alice's math grade?

</v-click>


---
layout: quote
---

# Adding to a nested dict

Using the same `student` dictionary:

```python {*|1|2}
student["grades"]["history"] = 85
print(student["grades"])
```



---
layout: quote
---

# List of dictionaries

Often you'll have a **list of dictionaries** — where each item in the list is its own dictionary. This is how most real-world data is structured (think: a list of users, a list of songs, a list of orders).

```python {*|2-7|8-13}
contacts = [
    {
        "name": "Alice",
        "phone": "555-1234",
        "email": "alice@email.com",
        "city": "London"
    },
    {
        "name": "Bob",
        "phone": "555-6778",
        "email": "bob@email.com",
        "city": "Boston"
    },
]
```


---
layout: quote
---

# Accessing a list of dictionaries

Access each dictionary by its index in the list, then look up the key:

```python {*|1|2}
print(contacts[0]["name"])   # Alice
print(contacts[1]["city"])   # Boston
```



How `contacts[1]["city"]` resolves

````md magic-move {lines:true}
```python {*|3}
contacts = [{"name": "Alice", "city": "London"}, {"name": "Bob", "city": "Boston"}]

print(contacts[1]["city"])
```

```python {3}
contacts = [{"name": "Alice", "city": "London"}, {"name": "Bob", "city": "Boston"}]

print({"name": "Bob", "city": "Boston"}["city"])
```

```python {3}
contacts = [{"name": "Alice", "city": "London"}, {"name": "Bob", "city": "Boston"}]

print("Boston")
```

```python {*}
contacts = [{"name": "Alice", "city": "London"}, {"name": "Bob", "city": "Boston"}]

print(contacts[1]["city"])
```

````


---
layout: quote
---

# Looping through all contacts

To loop through all contacts:

```python {*|1|2}
for contact in contacts:
    print(f"{contact['name']} — {contact['city']}")
```