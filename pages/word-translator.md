---
layout: quote
---

# Exercise: Word Translator

Uses a dictionary to translate English words to Spanish.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/610455b1bdf1?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Create the Dictionary

Create a dictionary called `spanish` with **English words as keys** and **Spanish words as values**.

| English (key) | Spanish (value) |
| ------------- | --------------- |
| hello         | hola            |
| goodbye       | adiós           |
| please        | por favor       |
| thank you     | gracias         |
| yes           | sí              |
| no            | no              |

---
layout: quote
---

# Starting code

```python
spanish = {
    "hello": "hola",
    "goodbye": "adiós",
    "please": "por favor",
    "thank you": "gracias",
    "yes": "sí",
    "no": "no"
}

print("=== English to Spanish ===\n")

# Step 1: Ask for an English word (use .lower())

# Step 2: Check if the word is in the dictionary
# If yes: print the translation
# If no: print "Sorry, I don't know that word."
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}

```python {10}
spanish = {
    "hello": "hola",
    "goodbye": "adiós",
    "please": "por favor",
    "thank you": "gracias",
    "yes": "sí",
    "no": "no"
}

print("=== English to Spanish ===\n")
```

```python {12}
spanish = {
    "hello": "hola",
    "goodbye": "adiós",
    "please": "por favor",
    "thank you": "gracias",
    "yes": "sí",
    "no": "no"
}

print("=== English to Spanish ===\n")

word = input("Enter an English word: ").lower()
```

```python {14-17}
spanish = {
    "hello": "hola",
    "goodbye": "adiós",
    "please": "por favor",
    "thank you": "gracias",
    "yes": "sí",
    "no": "no"
}

print("=== English to Spanish ===\n")

word = input("Enter an English word: ").lower()

if word in spanish:
    print(f"'{word}' in Spanish is '{spanish[word]}'")
else:
    print("Sorry, I don't know that word.")
```

```python {*}
spanish = {
    "hello": "hola",
    "goodbye": "adiós",
    "please": "por favor",
    "thank you": "gracias",
    "yes": "sí",
    "no": "no"
}

print("=== English to Spanish ===\n")

word = input("Enter an English word: ").lower()

if word in spanish:
    print(f"'{word}' in Spanish is '{spanish[word]}'")
else:
    print("Sorry, I don't know that word.")
```
````


<v-click>

[MODIFY] Add more words to the dictionary. Make it loop so you can translate multiple words.

</v-click>


---
layout: quote
---

# How the lookup works

````md magic-move {lines:true}
```python {*|2}
spanish = {"hello": "hola", "yes": "sí"}
word = input("Enter an English word: ").lower()

if word in spanish:
    print(f"'{word}' in Spanish is '{spanish[word]}'")
```

```python {2}
spanish = {"hello": "hola", "yes": "sí"}
word = "Hello".lower()

if word in spanish:
    print(f"'{word}' in Spanish is '{spanish[word]}'")
```

```python {2|4}
spanish = {"hello": "hola", "yes": "sí"}
word = "hello"

if word in spanish:
    print(f"'{word}' in Spanish is '{spanish[word]}'")
```

```python {4}
spanish = {"hello": "hola", "yes": "sí"}
word = "hello"

if "hello" in spanish:
    print(f"'{word}' in Spanish is '{spanish[word]}'")
```

```python {4|5}
spanish = {"hello": "hola", "yes": "sí"}
word = "hello"

if True:
    print(f"'{word}' in Spanish is '{spanish[word]}'")
```

```python {5}
spanish = {"hello": "hola", "yes": "sí"}
word = "hello"

if True:
    print(f"'hello' in Spanish is 'hola'")
```

```python {*}
spanish = {"hello": "hola", "yes": "sí"}
word = input("Enter an English word: ").lower()

if word in spanish:
    print(f"'{word}' in Spanish is '{spanish[word]}'")
```

````

