---
layout: quote
---

# Exercise: Restaurant Menu

Stores menu items and prices in a dictionary, displays the menu, and looks up prices for orders.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/ff5f3a20d679?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

<v-clicks>

1. Create a dictionary with item names as keys and prices as values
2. Loop through the dictionary and display the full menu
3. Ask what the user wants to order
4. Check if the item is in the dictionary: if yes show price, if no say sorry

</v-clicks>


---
layout: quote
---

# Menu items

<table>
  <thead>
    <tr><th>key</th><th>value</th></tr>
  </thead>
  <tbody>
    <tr v-click><td><code>burger</code></td><td>8.99</td></tr>
    <tr v-click><td><code>pizza</code></td><td>12.99</td></tr>
    <tr v-click><td><code>salad</code></td><td>7.50</td></tr>
    <tr v-click><td><code>fries</code></td><td>3.99</td></tr>
    <tr v-click><td><code>soda</code></td><td>1.99</td></tr>
  </tbody>
</table>


---
layout: quote
zoom: 0.9
---

# Starting code

```python
# Step 1: Create dictionaries of menu items
menu = {
    "burger": 8.99,
    "pizza": 12.99,
    "salad": 7.50,
    "fries": 3.99,
    "soda": 1.99
}

print("=== Menu ===")

# Step 2: Loop through menu and print each item with price

# Step 3: Ask what they want to order (use .lower())

# Step 4: Check if the order is in the menu
# If yes: show price
# If no: sorry message
```


---
layout: quote
zoom: 0.8
---

# Solution

````md magic-move {lines:true}
```python {*}
menu = {
    "burger": 8.99,
    "pizza": 12.99,
    "salad": 7.50,
    "fries": 3.99,
    "soda": 1.99
}
```

```python {9-11}
menu = {
    "burger": 8.99,
    "pizza": 12.99,
    "salad": 7.50,
    "fries": 3.99,
    "soda": 1.99
}

print("=== Menu ===")
for item, price in menu.items():
    print(f"{item}: ${price:.2f}")
```

```python {13-14}
menu = {
    "burger": 8.99,
    "pizza": 12.99,
    "salad": 7.50,
    "fries": 3.99,
    "soda": 1.99
}

print("=== Menu ===")
for item, price in menu.items():
    print(f"{item}: ${price:.2f}")

print()
order = input("What would you like? ").lower()
```

```python {16-19}
menu = {
    "burger": 8.99,
    "pizza": 12.99,
    "salad": 7.50,
    "fries": 3.99,
    "soda": 1.99
}

print("=== Menu ===")
for item, price in menu.items():
    print(f"{item}: ${price:.2f}")

print()
order = input("What would you like? ").lower()

if order in menu:
    print(f"\nThat will be ${menu[order]:.2f}")
else:
    print("\nSorry, we don't have that.")
```

```python {*}
menu = {
    "burger": 8.99,
    "pizza": 12.99,
    "salad": 7.50,
    "fries": 3.99,
    "soda": 1.99
}

print("=== Menu ===")
for item, price in menu.items():
    print(f"{item}: ${price:.2f}")

print()
order = input("What would you like? ").lower()

if order in menu:
    print(f"\nThat will be ${menu[order]:.2f}")
else:
    print("\nSorry, we don't have that.")
```
````


---
layout: quote
---

# How the price lookup works

````md magic-move {lines:true}
```python {*|4}
menu = {"burger": 8.99, "pizza": 12.99}
order = "pizza"

print(f"That will be ${menu[order]:.2f}")
```

```python {4}
menu = {"burger": 8.99, "pizza": 12.99}
order = "pizza"

print(f"That will be ${menu["pizza"]:.2f}")
```

```python {4}
menu = {"burger": 8.99, "pizza": 12.99}
order = "pizza"

print(f"That will be ${12.99:.2f}")
```

```python {4}
menu = {"burger": 8.99, "pizza": 12.99}
order = "pizza"

print(f"That will be $12.99")
```

```python {*}
menu = {"burger": 8.99, "pizza": 12.99}
order = "pizza"

print(f"That will be ${menu[order]:.2f}")
```

````


---
layout: quote
---

# Your turn

<v-click>

[MODIFY] Add more items. Make it loop so the user can order multiple things.

</v-click>
