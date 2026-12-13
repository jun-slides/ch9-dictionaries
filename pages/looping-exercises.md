---
layout: quote
---

# Exercise 1: Print all entries

```python
inventory = {
    "apples": 50,
    "bananas": 30,
    "oranges": 20,
    "grapes": 15
}

# Loop and print each item like: "apples: 50 in stock"
```

<v-click>

**Solution 1**

```python
for item, quantity in inventory.items():
    print(f"{item}: {quantity} in stock")
```

</v-click>

<v-click>

**Solution 2**

```python
for fruit in inventory:
    quantity = inventory[fruit]
    print(f"{fruit}: {quantity} in stock")
```

</v-click>



---
layout: quote
---

# Exercise 2: Find the highest score

```python
scores = {"Alice": 92, "Bob": 78, "Charlie": 85, "Diana": 95}

# Loop through and find the person with the highest score
# Print: "Top scorer: Diana with 95"
```

<v-click>

**Solution**

```python
top_name = ""
top_score = 0

for name, score in scores.items():
    if score > top_score:
        top_score = score
        top_name = name

print(f"Top scorer: {top_name} with {top_score}")
```

</v-click>


---
layout: quote
---

# Exercise 3: Count values that match a condition

```python
stock = {"apples": 50, "bananas": 3, "oranges": 0, "grapes": 12, "mangoes": 1}

# Count how many items have fewer than 5 in stock
# Print: "X items are running low"
```

<v-click>

**Solution**

```python
low_stock = 0

for item, quantity in stock.items():
    if quantity < 5:
        low_stock += 1

print(f"{low_stock} items are running low")
```

</v-click>
