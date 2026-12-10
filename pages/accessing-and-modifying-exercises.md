---
layout: quote
---

# Exercises: Accessing and modifying dictionaries

Each exercise has two parts now. First type the dictionary yourself. Then solve the actual task using that dictionary.


---
layout: quote
---

# Exercise 1: Read and display, Part 1

```python
# Create a dictionary called movie with these keys and values:
# - title: The Matrix
# - year: 1999
# - rating: 8.7
# - genre: Sci-Fi
```

<v-click>

**Solution**

```python
movie = {
    "title": "The Matrix",
    "year": 1999,
    "rating": 8.7,
    "genre": "Sci-Fi"
}
```

</v-click>


---
layout: quote
zoom: 0.9
---

# Exercise 1: Read and display, Part 2

```python
movie = {
    "title": "The Matrix",
    "year": 1999,
    "rating": 8.7,
    "genre": "Sci-Fi"
}

# Print the title and year like this:
# The Matrix (1999)

# Print the rating.

# Print the genre.
```

<v-click>

**Solution**

```python
print(f"{movie['title']} ({movie['year']})")
print(movie["rating"])
print(movie["genre"])
```

</v-click>


---
layout: quote
---

# Exercise 2: Add, update, and delete, Part 1

```python
# Create a dictionary called profile with these keys and values:
# - username: coder99
# - level: 3
```

<v-click>

**Solution**

```python
profile = {
    "username": "coder99",
    "level": 3
}
```

</v-click>


---
layout: quote
zoom: 0.9
---

# Exercise 2: Add, update, and delete, Part 2

```python
profile = {
    "username": "coder99",
    "level": 3
}

# Add score with the value 1500.

# Update level to 5.

# Delete score.

# Print the final dictionary.
```

<v-click>

**Solution**

```python
profile["score"] = 1500
profile["level"] = 5
del profile["score"]

print(profile)
```

</v-click>


---
layout: quote
---

# Exercise 3: Safe lookup with .get(), Part 1

```python
# Create a dictionary called settings with these keys and values:
# - theme: dark
# - font_size: 14
```

<v-click>

**Solution**

```python
settings = {
    "theme": "dark",
    "font_size": 14
}
```

</v-click>


---
layout: quote
---

# Exercise 3: Safe lookup with .get(), Part 2

```python
settings = {
    "theme": "dark",
    "font_size": 14
}

# Use .get() to read language.
# It is missing, so default to English.

# Use .get() to read theme.
# It exists, but still provide the default light.
```

<v-click>

**Solution**

```python
print(settings.get("language", "English"))
print(settings.get("theme", "light"))
```

</v-click>


---
layout: quote
---

# Exercise 4: Check before you access, Part 1

```python
# Create a dictionary called student with these keys and values:
# - name: Mia
# - grade: B
# - age: 17
```

<v-click>

**Solution**

```python
student = {
    "name": "Mia",
    "grade": "B",
    "age": 17
}
```

</v-click>


---
layout: quote
---

# Exercise 4: Check before you access, Part 2

```python
student = {
    "name": "Mia",
    "grade": "B",
    "age": 17
}


# Check if age is in student.
# If yes, print: Age: 17
# If no, print: Age unknown.
```

<v-click>

**Solution**

```python
if "age" in student:
    print(f"Age: {student['age']}")
else:
    print("Age unknown.")
```

</v-click>
