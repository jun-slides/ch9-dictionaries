---
layout: quote
---

# Project: Higher Lower Game

Play the original higher lower game [here](https://www.higherorlowergame.com/), [here2](https://appbrewery.github.io/python-day14-demo/)

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/b88fc455fb39?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

Build the Higher or Lower game: the player guesses which of two Instagram accounts has more followers.

**Functionality:**

<v-clicks>

- Show two accounts (A and B) with their name, description, and country
- Ask the user: `Who has more followers? Type 'A' or 'B'`
- If correct: score goes up and the game continues (B becomes the new A)
- If wrong: print final score and game ends

</v-clicks>


---
layout: quote
---

# Helper functions and data files

**Helper functions to build:**

<v-clicks>

- `format_data(account)` — returns `"Name, a description, from country"`
- `check_answer(guess, a_followers, b_followers)` — returns `True` if correct

</v-clicks>

<v-click>

**Data files provided:** `game_data.py` (account list) and `art.py` (logo + vs graphic)

</v-click>


---
layout: quote
zoom: 0.7
---

# Starting code: main.py

```python
from art import logo, vs
from game_data import data
import random

score = 0
game_should_continue = True

# TODO-1: Print the logo

# TODO-2: Create format_data(account)
#         Return a string: "Name, a description, from country"
#         e.g. "Instagram, a Social media platform, from United States"

# TODO-3: Create check_answer(user_guess, a_followers, b_followers)
#         Return True if the user guessed the account with more followers

# TODO-4: Write the game loop (while game_should_continue):
#         a) Make account_b the new account_a
#         b) Pick a new random account_b
#         c) Print account A with format_data(), then vs, then account B
#         d) Ask: "Who has more followers? Type 'A' or 'B'"
#         e) Get both accounts' follower_count values
#         f) Call check_answer() → if correct: score += 1, print score
#            If wrong: print final score and set game_should_continue = False
#         g) Clear screen
```


---
layout: quote
zoom: 0.8
---

# Provided: art.py

```python
logo = r"""
    __  ___       __
   / / / (_)___ _/ /_  ___  _____
  / /_/ / / __ `/ __ \/ _ \/ ___/
 / __  / / /_/ / / / /  __/ /
/_/ ///_/\__, /_/ /_/\___/_/
   / /  /____/_      _____  _____
  / /   / __ \ | /| / / _ \/ ___/
 / /___/ /_/ / |/ |/ /  __/ /
/_____/\____/|__/|__/\___/_/
"""

vs = r"""
 _    __
| |  / /____
| | / / ___/
| |/ (__  )
|___/____(_)
"""
```


---
layout: quote
zoom: 0.8
---

# Provided: game_data.py

```python
data = [
    {
        'name': 'Instagram',
        'follower_count': 700,
        'description': 'Social media platform',
        'country': 'United States'
    },
    {
        'name': 'Cristiano Ronaldo',
        'follower_count': 672,
        'description': 'Footballer',
        'country': 'Portugal'
    },
    {
        'name': 'Ariana Grande',
        'follower_count': 371,
        'description': 'Musician and actress',
        'country': 'United States'
    },
    # ... 37 more accounts (40 in total), same four keys each
]
```


---
layout: quote
zoom: 0.7
---

# Solution (1/3): helper functions

````md magic-move {lines:true}
```python {*}
from art import logo, vs
from game_data import data
import random
```

```python {5-10}
from art import logo, vs
from game_data import data
import random

def format_data(account):
    """Takes the account data and returns the printable format."""
    account_name = account["name"]
    account_descr = account["description"]
    account_country = account["country"]
    return f"{account_name}, a {account_descr}, from {account_country}"
```

```python {12-19}
from art import logo, vs
from game_data import data
import random

def format_data(account):
    """Takes the account data and returns the printable format."""
    account_name = account["name"]
    account_descr = account["description"]
    account_country = account["country"]
    return f"{account_name}, a {account_descr}, from {account_country}"

def check_answer(user_guess, a_followers, b_followers):
    """Take a user's guess and the follower counts and returns if they got it right."""
    if user_guess == 'a' and a_followers >= b_followers:
        return True
    elif user_guess == 'b' and b_followers >= a_followers:
        return True

    return False
```

```python {21-24}
from art import logo, vs
from game_data import data
import random

def format_data(account):
    """Takes the account data and returns the printable format."""
    account_name = account["name"]
    account_descr = account["description"]
    account_country = account["country"]
    return f"{account_name}, a {account_descr}, from {account_country}"

def check_answer(user_guess, a_followers, b_followers):
    """Take a user's guess and the follower counts and returns if they got it right."""
    if user_guess == 'a' and a_followers >= b_followers:
        return True
    elif user_guess == 'b' and b_followers >= a_followers:
        return True

    return False

def get_random_account(data):
    index = random.randint(0, len(data)-1)
    item = data.pop(index)
    return item
```

```python {26-28}
from art import logo, vs
from game_data import data
import random

def format_data(account):
    """Takes the account data and returns the printable format."""
    account_name = account["name"]
    account_descr = account["description"]
    account_country = account["country"]
    return f"{account_name}, a {account_descr}, from {account_country}"

def check_answer(user_guess, a_followers, b_followers):
    """Take a user's guess and the follower counts and returns if they got it right."""
    if user_guess == 'a' and a_followers >= b_followers:
        return True
    elif user_guess == 'b' and b_followers >= a_followers:
        return True

    return False

def get_random_account(data):
    index = random.randint(0, len(data)-1)
    item = data.pop(index)
    return item

def clear():
    """Clears the console screen."""
    print("\033[H\033[J", end="")
```

```python {*}
from art import logo, vs
from game_data import data
import random

def format_data(account):
    """Takes the account data and returns the printable format."""
    account_name = account["name"]
    account_descr = account["description"]
    account_country = account["country"]
    return f"{account_name}, a {account_descr}, from {account_country}"

def check_answer(user_guess, a_followers, b_followers):
    """Take a user's guess and the follower counts and returns if they got it right."""
    if user_guess == 'a' and a_followers >= b_followers:
        return True
    elif user_guess == 'b' and b_followers >= a_followers:
        return True

    return False

def get_random_account(data):
    index = random.randint(0, len(data)-1)
    item = data.pop(index)
    return item

def clear():
    """Clears the console screen."""
    print("\033[H\033[J", end="")
```
````


---
layout: quote
zoom: 0.8
---

# Solution (2/3): the game loop

````md magic-move {lines:true}
```python {*}
# imports and helper functions as on the previous slide
```

```python {3-6}
# imports and helper functions as on the previous slide

while True:
    score = 0
    game_should_continue = True
    account_b = get_random_account(data)
```

```python {8-14}
# imports and helper functions as on the previous slide

while True:
    score = 0
    game_should_continue = True
    account_b = get_random_account(data)

    while game_should_continue:
        print(logo)

        if score > 0:
            print(f"You're right! Current score {score}")
        else:
            print(f'Current score {score}')
```

```python {16-21}
# imports and helper functions as on the previous slide

while True:
    score = 0
    game_should_continue = True
    account_b = get_random_account(data)

    while game_should_continue:
        print(logo)

        if score > 0:
            print(f"You're right! Current score {score}")
        else:
            print(f'Current score {score}')

        account_a = account_b
        account_b = get_random_account(data)

        print(f"Compare A: {format_data(account_a)}.")
        print(vs)
        print(f"Against B: {format_data(account_b)}.")
```

```python {*}
# imports and helper functions as on the previous slide

while True:
    score = 0
    game_should_continue = True
    account_b = get_random_account(data)

    while game_should_continue:
        print(logo)

        if score > 0:
            print(f"You're right! Current score {score}")
        else:
            print(f'Current score {score}')

        account_a = account_b
        account_b = get_random_account(data)

        print(f"Compare A: {format_data(account_a)}.")
        print(vs)
        print(f"Against B: {format_data(account_b)}.")
```
````


---
layout: quote
zoom: 0.8
---

# Solution (3/3): checking the answer

````md magic-move {lines:true}
```python {*}
while True:
    while game_should_continue:
        # score and accounts A and B shown as on the previous slide
```

```python {5-8}
while True:
    while game_should_continue:
        # score and accounts A and B shown as on the previous slide

        guess = input("Who has more followers? Type 'A' or 'B': ").lower()

        a_follower_count = account_a["follower_count"]
        b_follower_count = account_b["follower_count"]
```

```python {10-17}
while True:
    while game_should_continue:
        # score and accounts A and B shown as on the previous slide

        guess = input("Who has more followers? Type 'A' or 'B': ").lower()

        a_follower_count = account_a["follower_count"]
        b_follower_count = account_b["follower_count"]

        is_correct = check_answer(guess, a_follower_count, b_follower_count)

        if is_correct:
            score += 1
            clear()
        else:
            print(f"\nSorry, that's wrong. Final score: {score}.")
            game_should_continue = False
```

```python {19-23}
while True:
    while game_should_continue:
        # score and accounts A and B shown as on the previous slide

        guess = input("Who has more followers? Type 'A' or 'B': ").lower()

        a_follower_count = account_a["follower_count"]
        b_follower_count = account_b["follower_count"]

        is_correct = check_answer(guess, a_follower_count, b_follower_count)

        if is_correct:
            score += 1
            clear()
        else:
            print(f"\nSorry, that's wrong. Final score: {score}.")
            game_should_continue = False

    again = input("Do you want to play again?: ").lower()
    if again == 'y':
        clear()
    else:
        break
```

```python {*}
while True:
    while game_should_continue:
        # score and accounts A and B shown as on the previous slide

        guess = input("Who has more followers? Type 'A' or 'B': ").lower()

        a_follower_count = account_a["follower_count"]
        b_follower_count = account_b["follower_count"]

        is_correct = check_answer(guess, a_follower_count, b_follower_count)

        if is_correct:
            score += 1
            clear()
        else:
            print(f"\nSorry, that's wrong. Final score: {score}.")
            game_should_continue = False

    again = input("Do you want to play again?: ").lower()
    if again == 'y':
        clear()
    else:
        break
```
````
