---
layout: quote
---

# Exercise: Grade Labels

Convert a list of scores to "pass" or "fail" using a ternary inside a comprehension.


Starting code

```python
scores = [72, 45, 88, 30, 91, 50]

# Use a list comprehension with a ternary expression to create:
# ['pass', 'fail', 'pass', 'fail', 'pass', 'pass']

results = []  # Replace with comprehension + ternary
print(results)
```

<v-click>

**Solution**

```python
scores = [72, 45, 88, 30, 91, 50]
results = ["pass" if s >= 50 else "fail" for s in scores]
print(results)
```

</v-click>
