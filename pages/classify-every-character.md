---
layout: quote
---

# Exercise: Classify Every Character

Loops through a string and counts how many characters are letters, digits, spaces, and other symbols.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/6c0617b1a321?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions


Given a string, loop through each character and classify it as a letter, digit, space or other
Count each category and print the totals




**Example input:** `"Hello, World! 123"`


**Expected output:**

```txt
Letters: 10
Digits: 3
Spaces: 2
Other: 2
```



---
layout: quote
---

# Starting code

```python
msg = 'Hello World, python 3.14!'

count = {
    'letters': 0,
    'digits': 0,
    'spaces': 0,
    'other': 0
}

# Loop through each character in text
# Increment the right counter

# Print all four counts
```


---
layout: quote
---

# Solution without dictionaries


```python {*}
text = input("Please type something: ")
print()

letters = 0
digits = 0
spaces = 0
other = 0

for char in text:
    if char.isalpha():
        letters += 1
    elif char.isdigit():
        digits += 1
    elif char.isspace():
        spaces += 1
    else:
        other += 1

print(f"Letters: {letters}")
print(f"Digits: {digits}")
print(f"Spaces: {spaces}")
print(f"Other: {other}")
```


---
layout: quote
---

# Solving using dictionaries

````md magic-move {lines:true}
```python {*}
msg = input("Please type something: ")
```

```python {3-8}
msg = input("Please type something: ")

count = {
    'letters': 0,
    'digits': 0,
    'spaces': 0,
    'other': 0
}
```

```python {10-18}
msg = input("Please type something: ")

count = {
    'letters': 0,
    'digits': 0,
    'spaces': 0,
    'other': 0
}

for char in msg:
    if char.isalpha():
        count['letters'] += 1
    elif char.isdigit():
        count['digits'] += 1
    elif char.isspace():
        count['spaces'] += 1
    else:
        count['other'] += 1
```

```python {20-21}
msg = input("Please type something: ")

count = {
    'letters': 0,
    'digits': 0,
    'spaces': 0,
    'other': 0
}

for char in msg:
    if char.isalpha():
        count['letters'] += 1
    elif char.isdigit():
        count['digits'] += 1
    elif char.isspace():
        count['spaces'] += 1
    else:
        count['other'] += 1

for key in count:
    print(f"{key.title()}: {count[key]}")
```

```python {*}
msg = 'Hello World, python 3.14!'

count = {
    'letters': 0,
    'digits': 0,
    'spaces': 0,
    'other': 0
}

for char in msg:
    if char.isalpha():
        count['letters'] += 1
    elif char.isdigit():
        count['digits'] += 1
    elif char.isspace():
        count['spaces'] += 1
    else:
        count['other'] += 1

for key in count:
    print(f"{key.title()}: {count[key]}")
```
````

