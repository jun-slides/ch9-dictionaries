---
layout: quote
---

# Exercise: Word Lengths

Creates a dictionary mapping each word in a sentence to its length.


---
layout: quote
---

# Word Lengths

```python
sentence = "the quick brown fox jumps over the lazy dog"

# Use a dictionary comprehension to create:
# {'the': 3, 'quick': 5, 'brown': 5, ...}
# Hint: sentence.split() gives you a list of words

word_lengths = {}  # Replace with a dict comprehension
print(word_lengths)
```

<v-click>

**Solution**

```python
sentence = "the quick brown fox jumps over the lazy dog"
word_lengths = {word: len(word) for word in sentence.split()}
print(word_lengths)
```

</v-click>


---
layout: quote
---

# Your turn

<v-click>

[MODIFY] Filter it to only include words longer than 3 letters.

</v-click>
