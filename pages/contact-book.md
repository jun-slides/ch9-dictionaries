---
layout: quote
---

# Mini-Project: Contact Book

A menu-driven contact book that stores contacts as a list of dictionaries — supports adding, searching by name, and listing all contacts.

<div v-click>
  <iframe
    v-if="$clicks >= 1"
    src="https://trinket.strivemath.org/embed/python3/2b47a013dff3?outputOnly=true&runOption=run&start=result"
    class="w-full h-80 rounded-lg border border-gray-500/40 mt-6"
  ></iframe>
</div>


---
layout: quote
---

# Instructions

Build a contact book with 4 options:

<v-clicks>

1. **Add contact** — ask for name, phone, and email → append a new dictionary to `contacts`
2. **Look up contact** — ask for a name, loop through the list to find a match, print their details
3. **List all contacts** — loop through and print every contact
4. **Quit** — exit the program

</v-clicks>

<v-click>

Use `while True` for the menu loop.

</v-click>


---
layout: quote
zoom: 0.9
---

# Starting code

```python
contacts = [
    {"name": "Alice", "phone": "555-1234", "email": "alice@email.com"},
    {"name": "Bob",   "phone": "555-7890", "email": "bob@email.com"},
]

print("=== Contact Book ===")

# TODO-1: while True loop with menu
    # Print options 1-4

    # TODO-2: Get user choice

    # TODO-3: Handle each choice:
    # 1: ask name, phone, email -> append {"name": ..., "phone": ..., "email": ...}
    # 2: ask name to look up -> loop through contacts, check if name matches
    # 3: loop and print all contacts
    # 4: print goodbye and break
```


---
layout: quote
zoom: 0.8
---

# Solution (1/2): setup, menu and adding

````md magic-move {lines:true}
```python {*}
contacts = [
    {"name": "Alice", "phone": "555-1234", "email": "alice@email.com"},
    {"name": "Bob",   "phone": "555-7890", "email": "bob@email.com"},
]
```

```python {6}
contacts = [
    {"name": "Alice", "phone": "555-1234", "email": "alice@email.com"},
    {"name": "Bob",   "phone": "555-7890", "email": "bob@email.com"},
]

print("=== Contact Book ===")
```

```python {8-14}
contacts = [
    {"name": "Alice", "phone": "555-1234", "email": "alice@email.com"},
    {"name": "Bob",   "phone": "555-7890", "email": "bob@email.com"},
]

print("=== Contact Book ===")

while True:
    print("1. Add contact")
    print("2. Look up contact")
    print("3. List all contacts")
    print("4. Quit")

    choice = input("\nChoice: ")
```

```python {16-21}
contacts = [
    {"name": "Alice", "phone": "555-1234", "email": "alice@email.com"},
    {"name": "Bob",   "phone": "555-7890", "email": "bob@email.com"},
]

print("=== Contact Book ===")

while True:
    print("1. Add contact")
    print("2. Look up contact")
    print("3. List all contacts")
    print("4. Quit")

    choice = input("\nChoice: ")

    if choice == "1":
        name = input("Name: ")
        phone = input("Phone: ")
        email = input("Email: ")
        contacts.append({"name": name, "phone": phone, "email": email})
        print(f"Added {name}!")
```

```python {*}
contacts = [
    {"name": "Alice", "phone": "555-1234", "email": "alice@email.com"},
    {"name": "Bob",   "phone": "555-7890", "email": "bob@email.com"},
]

print("=== Contact Book ===")

while True:
    print("1. Add contact")
    print("2. Look up contact")
    print("3. List all contacts")
    print("4. Quit")

    choice = input("\nChoice: ")

    if choice == "1":
        name = input("Name: ")
        phone = input("Phone: ")
        email = input("Email: ")
        contacts.append({"name": name, "phone": phone, "email": email})
        print(f"Added {name}!")
```
````


---
layout: quote
zoom: 0.7
---

# Solution (2/2): look up, list and quit

````md magic-move {lines:true}
```python {*}
while True:
    # menu, choice and option 1 (add) as on the previous slide
```

```python {4-14}
while True:
    # menu, choice and option 1 (add) as on the previous slide

    elif choice == "2":
        name = input("Name to look up: ").lower()
        found = False
        for contact in contacts:
            if contact["name"].lower() == name:
                print(f"\nName: {contact['name']}")
                print(f"Phone: {contact['phone']}")
                print(f"Email: {contact['email']}")
                found = True
        if not found:
            print("Contact not found.")
```

```python {16-22}
while True:
    # menu, choice and option 1 (add) as on the previous slide

    elif choice == "2":
        name = input("Name to look up: ").lower()
        found = False
        for contact in contacts:
            if contact["name"].lower() == name:
                print(f"\nName: {contact['name']}")
                print(f"Phone: {contact['phone']}")
                print(f"Email: {contact['email']}")
                found = True
        if not found:
            print("Contact not found.")

    elif choice == "3":
        if len(contacts) == 0:
            print("No contacts yet.")
        else:
            print("Name     |  Phone       | Email")
            for item in contacts:
                print(f"{item['name']:<8} | {item['phone']:<12} | {item['email']}")
```

```python {24-26}
while True:
    # menu, choice and option 1 (add) as on the previous slide

    elif choice == "2":
        name = input("Name to look up: ").lower()
        found = False
        for contact in contacts:
            if contact["name"].lower() == name:
                print(f"\nName: {contact['name']}")
                print(f"Phone: {contact['phone']}")
                print(f"Email: {contact['email']}")
                found = True
        if not found:
            print("Contact not found.")

    elif choice == "3":
        if len(contacts) == 0:
            print("No contacts yet.")
        else:
            print("Name     |  Phone       | Email")
            for item in contacts:
                print(f"{item['name']:<8} | {item['phone']:<12} | {item['email']}")

    elif choice == "4":
        print("Goodbye!")
        break
```

```python {28}
while True:
    # menu, choice and option 1 (add) as on the previous slide

    elif choice == "2":
        name = input("Name to look up: ").lower()
        found = False
        for contact in contacts:
            if contact["name"].lower() == name:
                print(f"\nName: {contact['name']}")
                print(f"Phone: {contact['phone']}")
                print(f"Email: {contact['email']}")
                found = True
        if not found:
            print("Contact not found.")

    elif choice == "3":
        if len(contacts) == 0:
            print("No contacts yet.")
        else:
            print("Name     |  Phone       | Email")
            for item in contacts:
                print(f"{item['name']:<8} | {item['phone']:<12} | {item['email']}")

    elif choice == "4":
        print("Goodbye!")
        break

    print()
```

```python {30}
while True:
    # menu, choice and option 1 (add) as on the previous slide

    elif choice == "2":
        name = input("Name to look up: ").lower()
        found = False
        for contact in contacts:
            if contact["name"].lower() == name:
                print(f"\nName: {contact['name']}")
                print(f"Phone: {contact['phone']}")
                print(f"Email: {contact['email']}")
                found = True
        if not found:
            print("Contact not found.")

    elif choice == "3":
        if len(contacts) == 0:
            print("No contacts yet.")
        else:
            print("Name     |  Phone       | Email")
            for item in contacts:
                print(f"{item['name']:<8} | {item['phone']:<12} | {item['email']}")

    elif choice == "4":
        print("Goodbye!")
        break

    print()

print("Thanks for using the program...")
```

```python {*}
while True:
    # menu, choice and option 1 (add) as on the previous slide

    elif choice == "2":
        name = input("Name to look up: ").lower()
        found = False
        for contact in contacts:
            if contact["name"].lower() == name:
                print(f"\nName: {contact['name']}")
                print(f"Phone: {contact['phone']}")
                print(f"Email: {contact['email']}")
                found = True
        if not found:
            print("Contact not found.")

    elif choice == "3":
        if len(contacts) == 0:
            print("No contacts yet.")
        else:
            print("Name     |  Phone       | Email")
            for item in contacts:
                print(f"{item['name']:<8} | {item['phone']:<12} | {item['email']}")

    elif choice == "4":
        print("Goodbye!")
        break

    print()

print("Thanks for using the program...")
```
````


---
layout: quote
---

# Your turn

<v-click>

[MODIFY] Add a "Delete contact" option — ask for a name, find it in the list, and remove it.

</v-click>
