**Original, JSON**
Originally, I was using a "JSON" file as my source to hold data. However, after a discussion with Bustamante, SQLite and the DB Browser became the main tools. I'm still going to include what I used for my JSON version (Smaller Scale).

***
**Data File**
<pre><code>data.json</code></pre>

**Imports:**
<pre><code>import json
import os</code></pre>

**clear screen Function**
<pre><code>def clear_screen():
    if os.name == 'nt':  # For Windows
        os.system('cls')
    else:  # For Linux and macOS
        os.system('clear')</code></pre>

**Load Data Function**
<pre><code>def load_data():
    if not os.path.exists("data.json"):
        with open("data.json", "w") as file:
            json.dump({}, file)  # Initialize with an empty dictionary
    with open("data.json") as file:
        try:
            data = json.load(file)
        except json.JSONDecodeError:
            data = {}  # Initialize with an empty dictionary if JSON is invalid
    return data</code></pre>

**God / Record Function**
<pre><code>def add_god(data):
    clear_screen()
    name = input("Enter the name of the god: ")
    godOf = input("Enter the god of what: ")
    title = input("Enter the title of the god: ")
    symbol = input("Enter the symbol of the god: ")
    greek_name = input("Enter the Greek name of the god: ")
    roman_name = input("Enter the Roman name of the god: ")
    description = input("Enter the description of the god: ")
    childOf = input("Enter the god's parent: ")
    data[name] = {
        "title": title,
        "god of": godOf,
        "symbol": symbol,
        "greek_name": greek_name,
        "roman_name": roman_name,
        "description": description,
        "child of": childOf,
    }
    with open("data.json", "w") as file:
        json.dump(data, file, indent=4)
    print("God added successfully!")
    exit = input("Press enter to continue...")
    clear_screen()</code></pre>

**Search for a God / Record Function**
<pre><code>def search_god(data):
    clear_screen()
    name = input("Enter the name of the god: ")
    if name in data:
        clear_screen()
        print("#--------------------------------#")
        print(f"Title: {data[name]['title']}")
        print(f"God of: {data[name]['god of']}")
        print(f"Symbol: {data[name]['symbol']}")
        print(f"Greek Name: {data[name]['greek_name']}")
        print(f"Roman Name: {data[name]['roman_name']}")
        print(f"Description: {data[name]['description']}")
        print(f"Child of: {data[name]['child of']}")
        print("#--------------------------------#")

        exit = input("Press enter to continue...")
        clear_screen()
    else:
        print("God not found!")</code></pre>

**Search for a god / record based on word or letter Function**
<pre><code>def search_god_by_letter(data):
    clear_screen()
    letter = input("Enter the letter or word to search for: ")
    found = False
    if letter.lower() == "olympians":
        print("#--------------------------------#")
        print("Zeus")
        print("Hera")
        print("Poseidon")
        print("Hades")
        print("Athena")
        print("Apollo")
        print("Artemis")
        print("Ares")
        print("Aphrodite")
        print("Hephaestus")
        print("Hermes")
        print("Hestia")
        print("#--------------------------------#")
        exit = input("Press enter to continue...")
        clear_screen()
        return
    else: 
        print("#--------------------------------#")
        for god in data:
            if letter.lower() in god.lower():
                print(god)
                found = True
        print("#--------------------------------#")
        exit = input("Press enter to continue...")
        clear_screen()
        if not found:
            print("No gods found!")</code></pre>

**Delete god / record Function**
<pre><code>def delete_god(data):
    clear_screen()
    name = input("Enter the name of the god: ")
    if name in data:
        del data[name]
        with open("data.json", "w") as file:
            json.dump(data, file, indent=4)
        print("God deleted successfully!")
    else:
        print("God not found!")</code></pre>

**Display gods / records Function**
<pre><code>def display_gods(data):
    clear_screen()
    if data:
        print("#--------------------------------#")
        for god in sorted(data):
            print(god)
        print("#--------------------------------#")
        print("\nTotal gods:", len(data))
        print("#--------------------------------#")
        exit = input("Press enter to continue...")
        clear_screen()
    else:
        print("No gods found!")</code></pre>

**Edit a record Function**
<pre><code>def edit_god(data):
    clear_screen()
    name = input("Enter the name of the god: ")
    if name in data:
        print("Enter the information you want to edit: ")
        print("1. Title")
        print("2. God of")
        print("3. Symbol")
        print("4. Greek Name")
        print("5. Roman Name")
        print("6. Description")
        print("7. Child of")
        choice = input("Enter your choice: ")
        if choice == "1":
            print("Old Title: ", data[name]["title"])
            data[name]["title"] = input("Enter the new title: ")
        elif choice == "2":
            print("Old \"god of\": ", data[name]["god of"])
            data[name]["god of"] = input("Enter the new god of: ")
        elif choice == "3":
            print("Old symbol: ", data[name]["symbol"])
            data[name]["symbol"] = input("Enter the new symbol: ")
        elif choice == "4":
            print("Old greek_name: ", data[name]["greek_name"])
            data[name]["greek_name"] = input("Enter the new Greek name: ")
        elif choice == "5":
            print("Old roman_name: ", data[name]["roman_name"])
            data[name]["roman_name"] = input("Enter the new Roman name: ")
        elif choice == "6":
            print("Old description: ", data[name]["description"])
            data[name]["description"] = input("Enter the new description: ")
        elif choice == "7":
            print("Old \"child of\": ", data[name]["child of"])
            data[name]["child of"] = input("Enter the new child of: ")
        with open("data.json", "w") as file:
            json.dump(data, file, indent=4)
        print("God information updated successfully!")
    else:
        print("God not found!")</code></pre>

**Menu Function**
<pre><code>def menu():
    print("1. Add a god")
    print("2. Search for a god's information")
    print("3. Search for a god by letter or  key word")
    print("4. Delete a god")
    print("5. Display all gods")
    print("6. Edit a god")
    print("7. Exit")
    choice = input("Enter your choice: ")
    return choice</code></pre>

**Main Program**
<pre><code>clear_screen()
data = load_data()
while True:
    choice = menu()
    if choice == "1":
        add_god(data)
    elif choice == "2":
        search_god(data)
    elif choice == "3":
        search_god_by_letter(data)
    elif choice == "4":
        delete_god(data)
    elif choice == "5":
        display_gods(data)
    elif choice == "6":
        edit_god(data)
    elif choice == "7":
        break
    else:
        print("Invalid choice!")
        exit = input("Press enter to continue...")
        clear_screen()
clear_screen()</code></pre>