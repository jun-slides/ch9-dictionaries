---
layout: quote
---

# What is the NATO Phonetic Alphabet?

A standard set of code words, one for each letter, used to spell things out clearly over radio or phone.

| Letter | Code word |
| ------ | --------- |
| A      | Alfa      |
| B      | Bravo     |
| C      | Charlie   |
| D      | Delta     |

<v-click>

So **SOS** is spelled *Sierra, Oscar, Sierra*

</v-click>


---
layout: quote
---

# Why is it useful?

Many letters sound alike, especially on a noisy line

<v-clicks>

- **B, C, D, E, G, P, T, V, Z** all rhyme
- **M** and **N** are easy to mix up in names
- **F** and **S** are easy to mix up in addresses
- Code words like *Mike* and *November* sound clearly different

</v-clicks>


---
layout: quote
---
 
# A real-life example
 
A police officer reads a license plate over a crackly radio
 
<v-clicks>
 
- The officer says: "The plate is **B M T**"
- The dispatcher hears: "The plate is **D N T**"
- The wrong car gets looked up
- With NATO phonetics: "The plate is **Bravo, Mike, Tango**"
 
</v-clicks>

---
layout: quote
---

# Exercise: NATO Phonetics (Part 1)

Takes a word and returns a list of NATO phonetic codes for each letter — e.g. `"SOS"` → `['Sierra', 'Oscar', 'Sierra']`.



---
layout: quote
zoom: 0.9
---

# Instructions

The `phonetic_dict` is already provided — it maps each uppercase letter to its NATO code word

```python
phonetic_dict = {
    'A': 'Alfa', 'B': 'Bravo', 'C': 'Charlie', 'D': 'Delta', 'E': 'Echo',
    'F': 'Foxtrot', 'G': 'Golf', 'H': 'Hotel', 'I': 'India', 'J': 'Juliet',
    'K': 'Kilo', 'L': 'Lima', 'M': 'Mike', 'N': 'November', 'O': 'Oscar',
    'P': 'Papa', 'Q': 'Quebec', 'R': 'Romeo', 'S': 'Sierra', 'T': 'Tango',
    'U': 'Uniform', 'V': 'Victor', 'W': 'Whiskey', 'X': 'X-ray',
    'Y': 'Yankee', 'Z': 'Zulu'
}
```

<v-click>

Steps

1. Ask the user to enter a word and convert it to uppercase
2. Use a **list comprehension** to build `output_list` by looking up each letter in `phonetic_dict`
3. Print `output_list`

</v-click>

<v-click>

Expected output

```txt
Enter a word: Read
['Romeo', 'Echo', 'Alfa', 'Delta']
```

</v-click>


---
layout: quote
---

# Exercise: NATO Phonetics (Part 1)

Solution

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
word = input("Enter a word: ").upper()

# Step 2: Use a list comprehension to map each letter to its phonetic code
output_list = [phonetic_dict[letter] for letter in word]
print(output_list)
```

<v-click>

[MODIFY] What happens if the user types a number or a space? Add an `if` condition inside the comprehension to skip non-letter characters.

</v-click>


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
zoom: 0.9
---

# Exercise: NATO Phonetics (Part 2)

Builds the phonetic dictionary from a list of code words, then uses it to translate a word — e.g. `"SOS"` → `['Sierra', 'Oscar', 'Sierra']`.

Given list of code words

```python
phonetic_list = [
    'Alfa', 'Bravo', 'Charlie', 'Delta', 'Echo', 'Foxtrot', 'Golf',
    'Hotel', 'India', 'Juliet', 'Kilo', 'Lima', 'Mike', 'November',
    'Oscar', 'Papa', 'Quebec', 'Romeo', 'Sierra', 'Tango', 'Uniform',
    'Victor', 'Whiskey', 'X-ray', 'Yankee', 'Zulu'
]
```

Generate phonetic dictionary

```python
phonetic_dict = {
    'A': 'Alfa', 'B': 'Bravo', 'C': 'Charlie', 'D': 'Delta', 'E': 'Echo',
    'F': 'Foxtrot', 'G': 'Golf', 'H': 'Hotel', 'I': 'India', 'J': 'Juliet',
    'K': 'Kilo', 'L': 'Lima', 'M': 'Mike', 'N': 'November', 'O': 'Oscar',
    'P': 'Papa', 'Q': 'Quebec', 'R': 'Romeo', 'S': 'Sierra', 'T': 'Tango',
    'U': 'Uniform', 'V': 'Victor', 'W': 'Whiskey', 'X': 'X-ray',
    'Y': 'Yankee', 'Z': 'Zulu'
}
```

---
layout: quote
zoom: 0.8
---
# Exercise: NATO Phonetics (Part 2)

# Instructions

The `phonetic_list` is already provided — it holds the 26 NATO code words in alphabetical order

```python
phonetic_list = [
    'Alfa', 'Bravo', 'Charlie', 'Delta', 'Echo', 'Foxtrot', 'Golf',
    'Hotel', 'India', 'Juliet', 'Kilo', 'Lima', 'Mike', 'November',
    'Oscar', 'Papa', 'Quebec', 'Romeo', 'Sierra', 'Tango', 'Uniform',
    'Victor', 'Whiskey', 'X-ray', 'Yankee', 'Zulu'
]
```

<v-click>

Steps

1. Use a **dictionary comprehension** to build `phonetic_dict` from `phonetic_list` (hint: `"Alfa"[0]` → `"A"`)
2. Ask the user to enter a word and convert it to uppercase
3. Use a **list comprehension** to build `output_list`
4. Print `output_list`

</v-click>

<v-click>

Expected output

```txt
Enter a word: Python
['Papa', 'Yankee', 'Tango', 'Hotel', 'Oscar', 'November']
```

</v-click>


---
layout: quote
---

# Exercise: NATO Phonetics (Part 2)

Solution

```python
phonetic_list = [
    'Alfa', 'Bravo', 'Charlie', 'Delta', 'Echo', 'Foxtrot', 'Golf',
    'Hotel', 'India', 'Juliet', 'Kilo', 'Lima', 'Mike', 'November',
    'Oscar', 'Papa', 'Quebec', 'Romeo', 'Sierra', 'Tango', 'Uniform',
    'Victor', 'Whiskey', 'X-ray', 'Yankee', 'Zulu'
]

# Step 1: Use a dict comprehension to create phonetic_dict
phonetic_dict = {word[0]: word for word in phonetic_list}

# Step 2: Ask for a word and convert to uppercase
word = input("Enter a word: ").upper()

# Step 3: Use a list comprehension to build output_list
output_list = [phonetic_dict[letter] for letter in word]
print(output_list)
```

<v-click>

[MODIFY] Build a second dictionary that maps each code word back to its letter, then use it to decode `['Sierra', 'Oscar', 'Sierra']`.

</v-click>

