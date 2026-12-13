---
layout: quote
---

# The Problem with Lists

With lists, you access items by position:

```python {lines:true}
person = ["Alice", 28, "London", "alice@email.com"]
print(person[0])  # Name
print(person[2])  # City... or was it index 1?
```

<v-click>

[QUESTION] What's the problem with this approach?

</v-click>

<v-click>

It's hard to remember what each position means — especially as the list grows.


Dictionaries solve this by giving each value a **name**.

</v-click>
