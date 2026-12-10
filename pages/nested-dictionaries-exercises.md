---
layout: quote
zoom: 0.9
---

# Exercise 1: Access nested values

```python
product = {
    "name": "Laptop",
    "specs": {
        "ram": "16GB",
        "storage": "512GB",
        "screen": "15 inch"
    },
    "price": 999
}

# Print: "Laptop — $999"
# Print the RAM
# Print the screen size
```

<v-click>

**Solution**

```python
print(f"{product['name']} — ${product['price']}")
print(product["specs"]["ram"])
print(product["specs"]["screen"])
```

</v-click>


---
layout: quote
zoom: 0.9
---

# Exercise 2: Loop through a list of dictionaries

```python
students = [
    {"name": "Alice", "score": 88},
    {"name": "Bob", "score": 72},
    {"name": "Charlie", "score": 95},
]

# Print each name and score
# Then print the class average
```

<v-click>

**Solution**

```python
total = 0
for student in students:
    print(f"{student['name']}: {student['score']}")
    total += student["score"]

average = total / len(students)
print(f"Class average: {average:.1f}")
```

</v-click>


---
layout: quote
---

# Exercise 3: Build a list of dicts from scratch

```python
# Create an empty list called `library`
# Add 3 books — each with keys: "title", "author", "year"
# Loop and print each like: "The Hobbit by J.R.R. Tolkien (1937)"
```

<v-click>

**Solution**

```python
library = []

library.append({"title": "The Hobbit", "author": "J.R.R. Tolkien", "year": 1937})
library.append({"title": "1984", "author": "George Orwell", "year": 1949})
library.append({"title": "Dune", "author": "Frank Herbert", "year": 1965})

for book in library:
    print(f"{book['title']} by {book['author']} ({book['year']})")
```

</v-click>


---
layout: quote
---

# Exercise 4: Travel Log

A list of dictionaries tracks countries visited. Add a new entry and print its values.


---
layout: quote
zoom: 0.8
---

# Travel Log

```python
# Question 1: Add a new country entry directly to travel_log
# (add a dictionary with "country", "visits", and "cities" keys)
travel_log = [
    {"country": "France", "visits": 12, "cities": ["Paris", "Lille", "Dijon"]},
    {"country": "Germany", "visits": 5, "cities": ["Berlin", "Hamburg"]},
]

# Question 2: Access the values of your new entry and print them using an f-string
# Expected output (example):
# I've been to Brazil 2 times, my favorite cities were ['São Paulo', 'Rio de Janeiro']
```

<v-click>

**Solution**

```python
travel_log = [
    {"country": "France", "visits": 12, "cities": ["Paris", "Lille", "Dijon"]},
    {"country": "Germany", "visits": 5, "cities": ["Berlin", "Hamburg"]},
    {"country": "Brazil", "visits": 2, "cities": ["São Paulo", "Rio de Janeiro"]}
]

item = travel_log[2]
print(f"I've been to {item['country']} {item['visits']} times,")
print(f"My favorite cities were {item['cities']}")
```

</v-click>


---
layout: quote
---

# Your turn

<v-click>

[TRY IT] Add your own country — somewhere you've been or want to go!

</v-click>
