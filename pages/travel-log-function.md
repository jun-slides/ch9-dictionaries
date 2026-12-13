---
layout: quote
---

# Exercise: Travel log using function

Write a function to add new entries to a travel log, then call it to insert a new country.

```python
travel_log = [
  {"country": "France", "visits": 12, "cities": ["Paris", "Lille", "Dijon"]},
  {"country": "Germany", "visits": 5, "cities": ["Berlin", "Hamburg", "Stuttgart"]},
]
```

<v-click>

Instructions

</v-click>

<v-clicks>

1. Write a function called `add_new_country` that takes 3 arguments and appends a new dictionary to `travel_log`
2. Call your function to add Brazil: 3 visits, cities São Paulo and Rio de Janeiro
3. Print the travel_log to verify it worked

</v-clicks>


---
layout: quote
---

# Starting code

```python
travel_log = [
  {"country": "France", "visits": 12, "cities": ["Paris", "Lille", "Dijon"]},
  {"country": "Germany", "visits": 5, "cities": ["Berlin", "Hamburg", "Stuttgart"]},
]

# TODO: Write the add_new_country() function here


# TODO: Call your function to add Brazil, then print the result
```


---
layout: quote
---

# Solution

````md magic-move {lines:true}
```python {*}
travel_log = [
  {"country": "France", "visits": 12, "cities": ["Paris", "Lille", "Dijon"]},
  {"country": "Germany", "visits": 5, "cities": ["Berlin", "Hamburg", "Stuttgart"]},
]
```

```python {6-8}
travel_log = [
  {"country": "France", "visits": 12, "cities": ["Paris", "Lille", "Dijon"]},
  {"country": "Germany", "visits": 5, "cities": ["Berlin", "Hamburg", "Stuttgart"]},
]

def add_new_country(country, visits, cities):
    new_country = {'country': country, 'visits': visits, 'cities': cities}
    travel_log.append(new_country)
```

```python {10}
travel_log = [
  {"country": "France", "visits": 12, "cities": ["Paris", "Lille", "Dijon"]},
  {"country": "Germany", "visits": 5, "cities": ["Berlin", "Hamburg", "Stuttgart"]},
]

def add_new_country(country, visits, cities):
    new_country = {'country': country, 'visits': visits, 'cities': cities}
    travel_log.append(new_country)

add_new_country(country='Brazil', visits=3, cities=['São Paulo', 'Rio de Janeiro'])
```

```python {12-13}
travel_log = [
  {"country": "France", "visits": 12, "cities": ["Paris", "Lille", "Dijon"]},
  {"country": "Germany", "visits": 5, "cities": ["Berlin", "Hamburg", "Stuttgart"]},
]

def add_new_country(country, visits, cities):
    new_country = {'country': country, 'visits': visits, 'cities': cities}
    travel_log.append(new_country)

add_new_country(country='Brazil', visits=3, cities=['São Paulo', 'Rio de Janeiro'])

print(f"I've been to {travel_log[2]['country']} {travel_log[2]['visits']} times.")
print(f"My favourite city was {travel_log[2]['cities'][0]}.")
```

```python {*}
travel_log = [
  {"country": "France", "visits": 12, "cities": ["Paris", "Lille", "Dijon"]},
  {"country": "Germany", "visits": 5, "cities": ["Berlin", "Hamburg", "Stuttgart"]},
]

def add_new_country(country, visits, cities):
    new_country = {'country': country, 'visits': visits, 'cities': cities}
    travel_log.append(new_country)

add_new_country(country='Brazil', visits=3, cities=['São Paulo', 'Rio de Janeiro'])

print(f"I've been to {travel_log[2]['country']} {travel_log[2]['visits']} times.")
print(f"My favourite city was {travel_log[2]['cities'][0]}.")
```
````
