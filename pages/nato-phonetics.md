---
layout: quote
---

# Exercise: NATO Phonetics (Part 1)

Takes a word and returns a list of NATO phonetic codes for each letter — e.g. `"SOS"` → `['Sierra', 'Oscar', 'Sierra']`.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/470f05b7f4c1?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions (Part 1)

<v-clicks>

1. The `phonetic_dict` is already provided — it maps each uppercase letter to its NATO code word
2. Ask the user to enter a word and convert it to uppercase
3. Use a **list comprehension** to build `output_list` by looking up each letter in `phonetic_dict`
4. Print `output_list`

</v-clicks>


---
layout: quote
---

# Expected output (Part 1)

```txt
Enter a word: Python
['Papa', 'Yankee', 'Tango', 'Hotel', 'Oscar', 'November']
```


---
layout: quote
---

# Starting code (Part 1)

```python
phonetic_dict = {
    'A': 'Alfa', 'B': 'Bravo', 'C': 'Charlie', 'D': 'Delta', 'E': 'Echo',
    'F': 'Foxtrot', 'G': 'Golf', 'H': 'Hotel', 'I': 'India', 'J': 'Juliet',
    'K': 'Kilo', 'L': 'Lima', 'M': 'Mike', 'N': 'November', 'O': 'Oscar',
    'P': 'Papa', 'Q': 'Quebec', 'R': 'Romeo', 'S': 'Sierra', 'T': 'Tango',
    'U': 'Uniform', 'V': 'Victor', 'W': 'Whiskey', 'X': 'X-ray',
    'Y': 'Yankee', 'Z': 'Zulu'
}

# Step 1: Ask for a word and convert to uppercase

# Step 2: Use a list comprehension to map each letter to its phonetic code

print(output_list)
```


---
layout: quote
---

# Solution (Part 1)

````md magic-move {lines:true}
```python {*}
# phonetic_dict is provided: {'A': 'Alfa', 'B': 'Bravo', ..., 'Z': 'Zulu'}
```

```python {3}
# phonetic_dict is provided: {'A': 'Alfa', 'B': 'Bravo', ..., 'Z': 'Zulu'}

word = input("Enter a word: ").upper()
```

```python {5}
# phonetic_dict is provided: {'A': 'Alfa', 'B': 'Bravo', ..., 'Z': 'Zulu'}

word = input("Enter a word: ").upper()

output_list = [phonetic_dict[letter] for letter in word]
```

```python {7}
# phonetic_dict is provided: {'A': 'Alfa', 'B': 'Bravo', ..., 'Z': 'Zulu'}

word = input("Enter a word: ").upper()

output_list = [phonetic_dict[letter] for letter in word]

print(output_list)
```

```python {*}
# phonetic_dict is provided: {'A': 'Alfa', 'B': 'Bravo', ..., 'Z': 'Zulu'}

word = input("Enter a word: ").upper()

output_list = [phonetic_dict[letter] for letter in word]

print(output_list)
```
````


---
layout: quote
---

# How the list comprehension looks up each letter

````md magic-move {lines:true}
```python {*|4}
phonetic_dict = {'S': 'Sierra', 'O': 'Oscar'}

word = "SOS"
output_list = [phonetic_dict[letter] for letter in word]
print(output_list)
```

```python {4}
phonetic_dict = {'S': 'Sierra', 'O': 'Oscar'}

word = "SOS"
output_list = [phonetic_dict[letter] for letter in "SOS"]
print(output_list)
```

```python {4}
phonetic_dict = {'S': 'Sierra', 'O': 'Oscar'}

word = "SOS"
output_list = [phonetic_dict['S'], phonetic_dict['O'], phonetic_dict['S']]
print(output_list)
```

```python {4|5}
phonetic_dict = {'S': 'Sierra', 'O': 'Oscar'}

word = "SOS"
output_list = ['Sierra', 'Oscar', 'Sierra']
print(output_list)
```

```python {5}
phonetic_dict = {'S': 'Sierra', 'O': 'Oscar'}

word = "SOS"
output_list = ['Sierra', 'Oscar', 'Sierra']
print(output_list)   # ['Sierra', 'Oscar', 'Sierra']
```

```python {*}
phonetic_dict = {'S': 'Sierra', 'O': 'Oscar'}

word = "SOS"
output_list = [phonetic_dict[letter] for letter in word]
print(output_list)
```

````


---
layout: quote
---

# Your turn

<v-click>

[MODIFY] What happens if the user types a number or a space? Add an `if` condition inside the comprehension to skip non-letter characters.

</v-click>


---
layout: quote
---

# NATO Phonetics (Part 2)

Builds the phonetic dictionary itself from a list using a comprehension, then uses it to translate a word.


---
layout: quote
---

# Instructions (Part 2)

<v-clicks>

1. You're given `phonetic_list` — the 26 NATO code words in alphabetical order
2. Use a **dictionary comprehension** to build `phonetic_dict` that maps each letter to its code word (hint: `word[0]` gives the first character — e.g. `"Alfa"[0]` → `"A"`)
3. Ask the user to enter a word and convert it to uppercase
4. Use a **list comprehension** to build `output_list`
5. Print `output_list`

</v-clicks>


---
layout: quote
---

# Expected output (Part 2)

```txt
Enter a word: Python
['Papa', 'Yankee', 'Tango', 'Hotel', 'Oscar', 'November']
```


---
layout: quote
zoom: 0.8
---

# Starting code (Part 2)

```python
phonetic_list = [
    'Alfa', 'Bravo', 'Charlie', 'Delta', 'Echo', 'Foxtrot', 'Golf',
    'Hotel', 'India', 'Juliet', 'Kilo', 'Lima', 'Mike', 'November',
    'Oscar', 'Papa', 'Quebec', 'Romeo', 'Sierra', 'Tango', 'Uniform',
    'Victor', 'Whiskey', 'X-ray', 'Yankee', 'Zulu'
]

# Step 1: Use a dict comprehension to create phonetic_dict
# {'A': 'Alfa', 'B': 'Bravo', ...}
# Hint: word[0] gives the first character of each code word


# Step 2: Ask for a word and convert to uppercase


# Step 3: Use a list comprehension to build output_list


print(output_list)
```


---
layout: quote
---

# Solution (Part 2)

````md magic-move {lines:true}
```python {*}
# phonetic_list is provided: ['Alfa', 'Bravo', ..., 'Zulu']
```

```python {3}
# phonetic_list is provided: ['Alfa', 'Bravo', ..., 'Zulu']

phonetic_dict = {word[0]: word for word in phonetic_list}
```

```python {5-7}
# phonetic_list is provided: ['Alfa', 'Bravo', ..., 'Zulu']

phonetic_dict = {word[0]: word for word in phonetic_list}

word = input("Enter a word: ").upper()
output_list = [phonetic_dict[letter] for letter in word]
print(output_list)
```

```python {*}
# phonetic_list is provided: ['Alfa', 'Bravo', ..., 'Zulu']

phonetic_dict = {word[0]: word for word in phonetic_list}

word = input("Enter a word: ").upper()
output_list = [phonetic_dict[letter] for letter in word]
print(output_list)
```
````
