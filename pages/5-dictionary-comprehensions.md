---
layout: quote
---

# Dictionary comprehensions

Comprehensions also work for dictionaries — just use `{}` and a `key: value` expression:

```python {*|2|3}
# Square each number, stored as {number: square}
squares = {n: n * n for n in range(1, 6)}
# {1: 1, 2: 4, 3: 9, 4: 16, 5: 25}
```


---
layout: quote
---

# How the comprehension builds the dictionary

````md magic-move {lines:true}
```python {*|1}
squares = {n: n * n for n in range(1, 4)}
print(squares)
```

```python {1}
squares = {n: n * n for n in [1, 2, 3]}
print(squares)
```

```python {1|2}
squares = {1: 1, 2: 4, 3: 9}
print(squares)
```

```python {2}
squares = {1: 1, 2: 4, 3: 9}
print(squares)   # {1: 1, 2: 4, 3: 9}
```

```python {*}
squares = {n: n * n for n in range(1, 4)}
print(squares)
```

````


---
layout: quote
---

# Word length dictionary

```python {*|2|3}
words = ["cat", "elephant", "python"]
lengths = {w: len(w) for w in words}
# {'cat': 3, 'elephant': 8, 'python': 6}
```


---
layout: quote
---

# Filtering with if

You can also filter with `if`:

```python {*|2|3}
scores = {"Alice": 90, "Bob": 55, "Charlie": 80, "Dave": 45}
passing = {name: score for name, score in scores.items() if score >= 60}
# {'Alice': 90, 'Charlie': 80}
```


---
layout: quote
---

# Your turn

<v-click>

[MODIFY] Change the filter above to only include students who scored above 85.

</v-click>
