---
layout: quote
---

# Conditional expression (ternary operator)

You've written this kind of thing before:

```python {*|2|4}
if score >= 50:
    result = "pass"
else:
    result = "fail"
```


---
layout: quote
---

# The ternary expression

Python lets you collapse this into one line using a **ternary expression**:

```python
result = "pass" if score >= 50 else "fail"
```

<v-click>

Same logic. One line. Read it like English: *result is 'pass' if score >= 50, else 'fail'*.

</v-click>


---
layout: quote
---

# Ternary step by step

````md magic-move {lines:true}
```python {*|2}
score = 72
result = "pass" if score >= 50 else "fail"
print(result)
```

```python {2}
score = 72
result = "pass" if 72 >= 50 else "fail"
print(result)
```

```python {2}
score = 72
result = "pass" if True else "fail"
print(result)
```

```python {2|3}
score = 72
result = "pass"
print(result)
```

```python {3}
score = 72
result = "pass"
print(result)   # pass
```

```python {*}
score = 72
result = "pass" if score >= 50 else "fail"
print(result)
```

````


---
layout: quote
---

# Predict

<v-click>

[PREDICT] What does `label = "even" if 7 % 2 == 0 else "odd"` produce?

</v-click>


---
layout: quote
---

# The syntax

```text
value_if_true  if  condition  else  value_if_false
```

The whole thing is an **expression** — it evaluates to a single value. You can use it anywhere a value is expected.


---
layout: quote
---

# Where you can use it

```python {*|2|5|8}
# In an assignment
status = "adult" if age >= 18 else "minor"

# Directly in a print
print("Yes" if is_member else "No")

# In a list comprehension
results = ["pass" if s >= 50 else "fail" for s in scores]
```


---
layout: quote
---

# Your turn

<v-click>

[TRY IT] Write a one-liner that sets `absolute` to the absolute value of a number `n` (without using `abs()`).

</v-click>

<v-click>

**Answer**

```python
absolute = n if n >= 0 else -n
```

</v-click>


---
layout: quote
---

# When to use it

**Use ternary when** the condition and both values are short and clear:

```python {*|1|2}
ticket_price = 5 if is_student else 10
greeting = "Good morning" if hour < 12 else "Good afternoon"
```


---
layout: quote
---

# When not to use it

**Avoid ternary when** it becomes hard to read at a glance:

```python
# Hard to read — just use if/else
result = process_data(x) if x is not None and x > 0 and x < MAX else default_value(x)
```

<v-click>

The goal is **clarity**, not line count. If the ternary is harder to read than a regular `if`/`else`, use the `if`/`else`.

</v-click>
