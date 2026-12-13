---
layout: quote
---

# Exercise: Fahrenheit to Celsius

Converts a dictionary of daily Fahrenheit temperatures to Celsius using a dictionary comprehension.

Given dictionary

```python
weather_f = {
    "Monday": 53.6,
    "Tuesday": 57.2,
    "Wednesday": 59.0,
    "Thursday": 57.2,
    "Friday": 69.8,
    "Saturday": 71.6,
    "Sunday": 75.2,
}
```

Expected output

```python
{'Monday': 12.0, 'Tuesday': 14.0, 'Wednesday': 15.0, 'Thursday': 14.0, 'Friday': 21.0, 'Saturday': 22.0, 'Sunday': 24.0}
```


---
layout: quote
---

# Instructions

<v-clicks>

1. You're given `weather_f` — a dictionary of days mapped to Fahrenheit temperatures
2. Use a **dictionary comprehension** to create `weather_c` — same keys, but each value converted to Celsius
3. Formula: `(temp_f - 32) * 5/9`

</v-clicks>



---
layout: quote
---

# Fahrenheit to Celsius

Starting code

```python
weather_f = {
    "Monday": 53.6,
    "Tuesday": 57.2,
    "Wednesday": 59.0,
    "Thursday": 57.2,
    "Friday": 69.8,
    "Saturday": 71.6,
    "Sunday": 75.2,
}

# Use a dict comprehension to create weather_c
# Formula: (temp_f - 32) * 5/9
```

solution

```python
weather_c = {day: (weather_f[day] - 32) * 5/9 for day in weather_f}
print(weather_c)
```



<v-click>

[MODIFY] Round each Celsius value to 1 decimal place — use `round(value, 1)` inside the comprehension.

</v-click>
