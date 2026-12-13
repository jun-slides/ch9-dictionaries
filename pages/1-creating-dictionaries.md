---
layout: quote
---

# Creating dictionaries

A dictionary stores **key-value pairs**:

```python {lines:true}
person = {
    "name": "Alice",
    "age": 28,
    "city": "London",
    "email": "alice@email.com"
}

print(person)
```

<v-click>

Key points

</v-click>

<v-clicks>

- Curly braces `{}`
- Each item is `key: value`
- Keys are usually strings
- Values can be anything — strings, numbers, lists, even other dicts

</v-clicks>


---
layout: quote
---

# More dictionary examples

```python {*|2|4-10}
# Empty dictionary
contact = {}

# Dictionary with mixed value types
movie = {
    "title": "Inception",
    "year": 2010,
    "rating": 8.8,
    "genres": ["Sci-Fi", "Thriller"]
}
```


