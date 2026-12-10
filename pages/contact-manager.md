---
layout: quote
---

# Project: Contact Manager

A full contact manager with add, search, list, and delete — contacts are saved to a file so they persist between runs. Several utility functions are provided so you can focus on the main logic.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/0e5d9f340b6a?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions (1/2)

<v-clicks>

1. Read through the utility functions in the starting code — they handle file saving, display, search, and input validation for you
2. Load the contacts at the start using `load_data()`
3. Write a `while True` menu loop with 5 options: add, look up, list, delete, quit
4. **Add**: ask for name, phone and email, create the contact dictionary then add to the contacts list. Call `save_data(contacts)` to persist the new contact into storage.

</v-clicks>


---
layout: quote
---

# Instructions (2/2)

<v-clicks>

5. **Look up**: ask for a name → if results found, display contacts; else print "No results"
6. **List**: list all contacts in a table format
7. **Delete**: display contacts to show numbered entries → ask to type number to pick one → `pop()` the chosen entry → call `save_data(contacts)` to persist the change
8. **Quit**: print goodbye and break

</v-clicks>

<v-click>

Call `clear()` and re-print the menu at the top of each loop iteration to keep the screen clean.

</v-click>


---
layout: quote
zoom: 0.62
---

# Starting code

```python
import json

filename = 'contacts.json'

# ----- Utility functions (provided — read them, don't change them) -----

def load_data():
    """Loads contacts from a file. Returns default data if no file exists yet."""
    default_data = [
        {'name': 'Alice',   'phone': '123-45678', 'email': 'alice@gmail.com'},
        {'name': 'Bob',     'phone': '555-66778', 'email': 'bob@gmail.com'},
        {'name': 'Charlie', 'phone': '445-98763', 'email': 'charlie@gmail.com'},
        {'name': 'David',   'phone': '223-93244', 'email': 'david@gmail.com'},
    ]
    try:
        with open(filename, mode='r', encoding='utf-8') as f:
            data = json.load(f)
    except FileNotFoundError:
        data = default_data
    return data

def save_data(data):
    """Saves the contacts list to a file."""
    with open(filename, mode='w', encoding='utf-8') as f:
        json.dump(data, f, indent=4)

def clear():
    """Clears the console screen."""
    print("\033[H\033[J", end="")


# ----- Your code below -----

# Step 1: Load contacts
contacts = load_data()

menu = """=== Contacts Manager ==="""

# Step 2: Write the while True loop.
# - Clear the screen and print the menu each iteration.
# - Ask the user for a choice.
# - 1 (add):    ask for name, phone, email → append to contacts → save.
# - 2 (search): ask for a name → loop through contacts to find matches → print them, or "No results".
# - 3 (list):   loop through contacts and print each one.
# - 4 (delete): print contacts numbered → ask which to remove → pop it → save.
# - 5 (quit):   print goodbye and break.
```


---
layout: quote
zoom: 0.8
---

# Solution (1/4): saving and loading

````md magic-move {lines:true}
```python {*}
import json

filename = 'contacts.json'
```

```python {5-17}
import json

filename = 'contacts.json'

def load_data():
    default_data = [
        {'name': 'Alice',   'phone': '123-45678', 'email': 'alice@gmail.com'},
        {'name': 'Bob',     'phone': '555-66778', 'email': 'bob@gmail.com'},
        {'name': 'Charlie', 'phone': '445-98763', 'email': 'charlie@gmail.com'},
        {'name': 'David',   'phone': '223-93244', 'email': 'david@gmail.com'},
    ]
    try:
        with open(filename, mode='r', encoding='utf-8') as f:
            data = json.load(f)
    except FileNotFoundError:
        data = default_data
    return data
```

```python {19-21}
import json

filename = 'contacts.json'

def load_data():
    default_data = [
        {'name': 'Alice',   'phone': '123-45678', 'email': 'alice@gmail.com'},
        {'name': 'Bob',     'phone': '555-66778', 'email': 'bob@gmail.com'},
        {'name': 'Charlie', 'phone': '445-98763', 'email': 'charlie@gmail.com'},
        {'name': 'David',   'phone': '223-93244', 'email': 'david@gmail.com'},
    ]
    try:
        with open(filename, mode='r', encoding='utf-8') as f:
            data = json.load(f)
    except FileNotFoundError:
        data = default_data
    return data

def save_data(data):
    with open(filename, mode='w', encoding='utf-8') as f:
        json.dump(data, f, indent=4)
```

```python {23-24}
import json

filename = 'contacts.json'

def load_data():
    default_data = [
        {'name': 'Alice',   'phone': '123-45678', 'email': 'alice@gmail.com'},
        {'name': 'Bob',     'phone': '555-66778', 'email': 'bob@gmail.com'},
        {'name': 'Charlie', 'phone': '445-98763', 'email': 'charlie@gmail.com'},
        {'name': 'David',   'phone': '223-93244', 'email': 'david@gmail.com'},
    ]
    try:
        with open(filename, mode='r', encoding='utf-8') as f:
            data = json.load(f)
    except FileNotFoundError:
        data = default_data
    return data

def save_data(data):
    with open(filename, mode='w', encoding='utf-8') as f:
        json.dump(data, f, indent=4)

def clear():
    print("\033[H\033[J", end="")
```

```python {*}
import json

filename = 'contacts.json'

def load_data():
    default_data = [
        {'name': 'Alice',   'phone': '123-45678', 'email': 'alice@gmail.com'},
        {'name': 'Bob',     'phone': '555-66778', 'email': 'bob@gmail.com'},
        {'name': 'Charlie', 'phone': '445-98763', 'email': 'charlie@gmail.com'},
        {'name': 'David',   'phone': '223-93244', 'email': 'david@gmail.com'},
    ]
    try:
        with open(filename, mode='r', encoding='utf-8') as f:
            data = json.load(f)
    except FileNotFoundError:
        data = default_data
    return data

def save_data(data):
    with open(filename, mode='w', encoding='utf-8') as f:
        json.dump(data, f, indent=4)

def clear():
    print("\033[H\033[J", end="")
```
````


---
layout: quote
zoom: 0.7
---

# Solution (2/4): input and display helpers

````md magic-move {lines:true}
```python {*}
def get_valid_choice(min_val, max_val):
    while True:
        try:
            choice = int(input('> '))
            if min_val <= choice <= max_val:
                return choice
        except ValueError:
            pass
```

```python {10-14}
def get_valid_choice(min_val, max_val):
    while True:
        try:
            choice = int(input('> '))
            if min_val <= choice <= max_val:
                return choice
        except ValueError:
            pass

def get_contact():
    name  = input("Enter a name: ").title().strip()
    phone = input("Enter a phone number: ").strip()
    email = input("Enter an email address: ").lower().strip()
    return {'name': name, 'phone': phone, 'email': email}
```

```python {16-21}
def get_valid_choice(min_val, max_val):
    while True:
        try:
            choice = int(input('> '))
            if min_val <= choice <= max_val:
                return choice
        except ValueError:
            pass

def get_contact():
    name  = input("Enter a name: ").title().strip()
    phone = input("Enter a phone number: ").strip()
    email = input("Enter an email address: ").lower().strip()
    return {'name': name, 'phone': phone, 'email': email}

def search_contact(contacts, name):
    results = []
    for item in contacts:
        if name.lower().strip() in item['name'].lower():
            results.append(item)
    return results
```

```python {23-30}
def get_valid_choice(min_val, max_val):
    while True:
        try:
            choice = int(input('> '))
            if min_val <= choice <= max_val:
                return choice
        except ValueError:
            pass

def get_contact():
    name  = input("Enter a name: ").title().strip()
    phone = input("Enter a phone number: ").strip()
    email = input("Enter an email address: ").lower().strip()
    return {'name': name, 'phone': phone, 'email': email}

def search_contact(contacts, name):
    results = []
    for item in contacts:
        if name.lower().strip() in item['name'].lower():
            results.append(item)
    return results

def display_contacts(contacts):
    print('-' * 53)
    print(f"| No. | {'Name':^9} | {'Phone':^10} | {'Email':^18} |")
    print('-' * 53)
    for i, item in enumerate(contacts, start=1):
        name, phone, email = item['name'], item['phone'], item['email']
        print(f"| {i:02d}. | {name.title():<9} | {phone:<10} | {email:<18} |")
    print('-' * 53)
```

```python {*}
def get_valid_choice(min_val, max_val):
    while True:
        try:
            choice = int(input('> '))
            if min_val <= choice <= max_val:
                return choice
        except ValueError:
            pass

def get_contact():
    name  = input("Enter a name: ").title().strip()
    phone = input("Enter a phone number: ").strip()
    email = input("Enter an email address: ").lower().strip()
    return {'name': name, 'phone': phone, 'email': email}

def search_contact(contacts, name):
    results = []
    for item in contacts:
        if name.lower().strip() in item['name'].lower():
            results.append(item)
    return results

def display_contacts(contacts):
    print('-' * 53)
    print(f"| No. | {'Name':^9} | {'Phone':^10} | {'Email':^18} |")
    print('-' * 53)
    for i, item in enumerate(contacts, start=1):
        name, phone, email = item['name'], item['phone'], item['email']
        print(f"| {i:02d}. | {name.title():<9} | {phone:<10} | {email:<18} |")
    print('-' * 53)
```
````


---
layout: quote
zoom: 0.62
---

# Solution (3/4): the menu, add and look up

````md magic-move {lines:true}
```python {*}
# imports and helper functions as on the previous slides
```

```python {3-11}
# imports and helper functions as on the previous slides

contacts = load_data()

menu = '''=== Contacts Manager ==
1. add a new contact
2. look up a contact
3. list all contacts
4. delete a contact
5. quit
'''
```

```python {13-15}
# imports and helper functions as on the previous slides

contacts = load_data()

menu = '''=== Contacts Manager ==
1. add a new contact
2. look up a contact
3. list all contacts
4. delete a contact
5. quit
'''

while True:
    print(menu)
    choice = get_valid_choice(1, 5)
```

```python {17-23}
# imports and helper functions as on the previous slides

contacts = load_data()

menu = '''=== Contacts Manager ==
1. add a new contact
2. look up a contact
3. list all contacts
4. delete a contact
5. quit
'''

while True:
    print(menu)
    choice = get_valid_choice(1, 5)

    if choice == 1:
        contact = get_contact()
        contacts.append(contact)
        save_data(contacts)
        print('Contact added successfully\n')
        input("Press enter to continue: ")
        clear()
```

```python {25-34}
# imports and helper functions as on the previous slides

contacts = load_data()

menu = '''=== Contacts Manager ==
1. add a new contact
2. look up a contact
3. list all contacts
4. delete a contact
5. quit
'''

while True:
    print(menu)
    choice = get_valid_choice(1, 5)

    if choice == 1:
        contact = get_contact()
        contacts.append(contact)
        save_data(contacts)
        print('Contact added successfully\n')
        input("Press enter to continue: ")
        clear()

    elif choice == 2:
        name = input("Enter a name: ")
        results = search_contact(contacts, name)
        if results:
            print(f'==== FOUND {len(results)} RESULTS ====')
            display_contacts(results)
        else:
            print("No results...")
        input("Press enter to continue: ")
        clear()
```

```python {*}
# imports and helper functions as on the previous slides

contacts = load_data()

menu = '''=== Contacts Manager ==
1. add a new contact
2. look up a contact
3. list all contacts
4. delete a contact
5. quit
'''

while True:
    print(menu)
    choice = get_valid_choice(1, 5)

    if choice == 1:
        contact = get_contact()
        contacts.append(contact)
        save_data(contacts)
        print('Contact added successfully\n')
        input("Press enter to continue: ")
        clear()

    elif choice == 2:
        name = input("Enter a name: ")
        results = search_contact(contacts, name)
        if results:
            print(f'==== FOUND {len(results)} RESULTS ====')
            display_contacts(results)
        else:
            print("No results...")
        input("Press enter to continue: ")
        clear()
```
````


---
layout: quote
zoom: 0.8
---

# Solution (4/4): list, delete and quit

````md magic-move {lines:true}
```python {*}
while True:
    # menu, choice, add and look up as on the previous slide
```

```python {4-8}
while True:
    # menu, choice, add and look up as on the previous slide

    elif choice == 3:
        print("Displaying all contacts")
        display_contacts(contacts)
        input("\nPress enter to continue: ")
        clear()
```

```python {10-20}
while True:
    # menu, choice, add and look up as on the previous slide

    elif choice == 3:
        print("Displaying all contacts")
        display_contacts(contacts)
        input("\nPress enter to continue: ")
        clear()

    elif choice == 4:
        print("Choose from the contacts below")
        display_contacts(contacts)
        num = get_valid_choice(1, len(contacts))
        removed = contacts.pop(num - 1)
        save_data(contacts)
        name, phone, email = removed['name'], removed['phone'], removed['email']
        print("The following record was removed successfully")
        print(f"{num:02d}. | {name.title():<8} | {phone:<8} | {email}")
        input("Press enter to continue: ")
        clear()
```

```python {22-24}
while True:
    # menu, choice, add and look up as on the previous slide

    elif choice == 3:
        print("Displaying all contacts")
        display_contacts(contacts)
        input("\nPress enter to continue: ")
        clear()

    elif choice == 4:
        print("Choose from the contacts below")
        display_contacts(contacts)
        num = get_valid_choice(1, len(contacts))
        removed = contacts.pop(num - 1)
        save_data(contacts)
        name, phone, email = removed['name'], removed['phone'], removed['email']
        print("The following record was removed successfully")
        print(f"{num:02d}. | {name.title():<8} | {phone:<8} | {email}")
        input("Press enter to continue: ")
        clear()

    elif choice == 5:
        print('Goodbye')
        break
```

```python {*}
while True:
    # menu, choice, add and look up as on the previous slide

    elif choice == 3:
        print("Displaying all contacts")
        display_contacts(contacts)
        input("\nPress enter to continue: ")
        clear()

    elif choice == 4:
        print("Choose from the contacts below")
        display_contacts(contacts)
        num = get_valid_choice(1, len(contacts))
        removed = contacts.pop(num - 1)
        save_data(contacts)
        name, phone, email = removed['name'], removed['phone'], removed['email']
        print("The following record was removed successfully")
        print(f"{num:02d}. | {name.title():<8} | {phone:<8} | {email}")
        input("Press enter to continue: ")
        clear()

    elif choice == 5:
        print('Goodbye')
        break
```
````


---
layout: quote
---

# How the delete option picks the right entry

````md magic-move {lines:true}
```python {*|4}
contacts = ['Alice', 'Bob', 'Charlie']
num = 2

removed = contacts.pop(num - 1)
print(removed)
print(contacts)
```

```python {4}
contacts = ['Alice', 'Bob', 'Charlie']
num = 2

removed = contacts.pop(2 - 1)
print(removed)
print(contacts)
```

```python {4|5}
contacts = ['Alice', 'Bob', 'Charlie']
num = 2

removed = contacts.pop(1)
print(removed)
print(contacts)
```

```python {5|6}
contacts = ['Alice', 'Bob', 'Charlie']
num = 2

removed = contacts.pop(1)
print(removed)   # Bob
print(contacts)
```

```python {6}
contacts = ['Alice', 'Bob', 'Charlie']
num = 2

removed = contacts.pop(1)
print(removed)   # Bob
print(contacts)   # ['Alice', 'Charlie']
```

```python {*}
contacts = ['Alice', 'Bob', 'Charlie']
num = 2

removed = contacts.pop(num - 1)
print(removed)
print(contacts)
```

````


---
layout: quote
---

# Your turn

<v-click>

[TRY IT] Run option 3 first — you’ll see the 4 pre-loaded contacts in the table. Then add yourself and run option 3 again to confirm you’re in the list.

</v-click>

<v-click>

[MODIFY] Add a search option that returns all contacts whose name partially matches — e.g. searching `"a"` returns Alice and Charlie.

</v-click>
