# -PilarGuerreror-.github.io
Telephone Directory 
import json

def get_user_info():
    """
    Collect basic info about the person using the telephone directory.
    """
    print("Welcome to the Telephone Directory!")
    name = input("Please enter your name: ").strip()
    if not name:
        name = "User"
    email = input("Enter your email (optional): ").strip()
    return {"name": name, "email": email}

def load_contacts(filename="contacts.json"):
    """
    Load contacts from a JSON file, if it exists.
    Returns a list of contacts.
    """
    try:
        with open(filename, "r", encoding="utf-8") as f:
            data = json.load(f)
        if isinstance(data, list):
            return data
        return []
    except FileNotFoundError:
        return []
    except json.JSONDecodeError:
        print("Warning: Could not read contacts file, starting with an empty directory.")
        return []

def save_contacts(contacts, filename="contacts.json"):
    """
    Save contacts list to a JSON file.
    """
    try:
        with open(filename, "w", encoding="utf-8") as f:
            json.dump(contacts, f, indent=4)
    except Exception as e:
        print(f"Error while saving contacts: {e}")

def print_menu():
    """
    Display the main menu.
    """
    print("\n" + "=" * 40)
    print("        TELEPHONE DIRECTORY")
    print("=" * 40)
    print("1. Add new contact")
    print("2. Delete a contact")
    print("3. Modify a contact")
    print("4. Search contacts")
    print("5. Display all contacts")
    print("0. Exit")
    print("=" * 40)

def get_menu_choice():
    """
    Get a valid menu choice from the user.
    Shows 'Wrong Key Pressed' for invalid or unexpected input.
    """
    choice = input("Enter your choice: ").strip()
    if choice not in {"1", "2", "3", "4", "5", "0"}:
        print("Wrong Key Pressed. Please try again.")
        return None
    return choice

def add_contact(contacts):
    """
    Add a new contact to the list.
    """
    print("\n--- Add New Contact ---")
    first_name = input("First Name: ").strip()
    last_name = input("Last Name: ").strip()
    phone = input("Phone Number: ").strip()
    email = input("Email (optional): ").strip()
    address = input("Address (optional): ").strip()

    if not first_name or not phone:
        print("First Name and Phone Number are required. Contact not added.")
        return

    # Check if phone already exists
    for c in contacts:
        if c["phone"] == phone:
            print("A contact with this phone number already exists. Contact not added.")
            return

    contact = {
        "first_name": first_name,
        "last_name": last_name,
        "phone": phone,
        "email": email,
        "address": address,
    }
    contacts.append(contact)
    print("Contact added successfully!")

def find_contacts(contacts, key, value):
    """
    Generic search helper: returns a list of contacts where contact[key] matches value (case-insensitive).
    """
    results = []
    value_lower = value.lower()
    for c in contacts:
        field = str(c.get(key, "")).lower()
        if field == value_lower:
            results.append(c)
    return results

def search_menu():
    """
    Display the search menu and return the selected search type.
    """
    print("\n--- Search Contacts ---")
    print("1. By First Name")
    print("2. By Last Name")
    print("3. By Phone Number")
    print("0. Back to Main Menu")
    choice = input("Enter your choice: ").strip()
    if choice not in {"1", "2", "3", "0"}:
        print("Wrong Key Pressed. Returning to search menu.")
        return None
    return choice

def search_contacts(contacts):
    """
    Search contacts by first name, last name or phone number.
    """
    while True:
        choice = search_menu()
        if choice is None:
            continue
        if choice == "0":
            return

        if choice == "1":
            term = input("Enter First Name to search: ").strip()
            results = find_contacts(contacts, "first_name", term)
        elif choice == "2":
            term = input("Enter Last Name to search: ").strip()
            results = find_contacts(contacts, "last_name", term)
        elif choice == "3":
            term = input("Enter Phone Number to search: ").strip()
            results = find_contacts(contacts, "phone", term)
        else:
            print("Wrong Key Pressed.")
            continue

        if results:
            print(f"\nFound {len(results)} contact(s):")
            for idx, c in enumerate(results, start=1):
                print_contact(c, idx)
        else:
            print("No matching contacts found.")

def print_contact(contact, index=None):
    """
    Pretty print a single contact.
    """
    prefix = f"{index}. " if index is not None else ""
    full_name = f"{contact['first_name']} {contact['last_name']}".strip()
    print(f"{prefix}{full_name}")
    print(f"   Phone  : {contact['phone']}")
    if contact.get("email"):
        print(f"   Email  : {contact['email']}")
    if contact.get("address"):
        print(f"   Address: {contact['address']}")

def display_all_contacts(contacts):
    """
    Display all contacts in the directory.
    """
    print("\n--- All Contacts ---")
    if not contacts:
        print("No contacts to display.")
        return
    for idx, c in enumerate(contacts, start=1):
        print_contact(c, idx)

def choose_contact_by_phone(contacts, action_name="select"):
    """
    Helper function: ask user for a phone number and return the matching contact (or None).
    This is used for delete and modify actions.
    """
    phone = input(f"Enter the Phone Number of the contact to {action_name}: ").strip()
    matches = [c for c in contacts if c["phone"] == phone]
    if not matches:
        print("No contact found with that phone number.")
        return None
    if len(matches) > 1:
        print("Warning: multiple contacts with the same phone number. Using the first one.")
    return matches[0]

def delete_contact(contacts):
    """
    Delete a contact identified by phone number.
    """
    print("\n--- Delete Contact ---")
    contact = choose_contact_by_phone(contacts, "delete")
    if not contact:
        return
    contacts.remove(contact)
    print("Contact deleted successfully.")

def modify_contact(contacts):
    """
    Modify an existing contact identified by phone number.
    """
    print("\n--- Modify Contact ---")
    contact = choose_contact_by_phone(contacts, "modify")
    if not contact:
        return

    print("Leave a field blank to keep the current value.")
    print("Current values are shown in brackets [].")

    new_first = input(f"First Name [{contact['first_name']}]: ").strip()
    new_last = input(f"Last Name [{contact['last_name']}]: ").strip()
    new_phone = input(f"Phone Number [{contact['phone']}]: ").strip()
    new_email = input(f"Email [{contact.get('email', '')}]: ").strip()
    new_address = input(f"Address [{contact.get('address', '')}]: ").strip()

    if new_first:
        contact["first_name"] = new_first
    if new_last:
        contact["last_name"] = new_last
    if new_phone:
        # Check if the new phone already exists for another contact
        for c in contacts:
            if c is not contact and c["phone"] == new_phone:
                print("Another contact with this phone number already exists. Phone not changed.")
                break
        else:
            contact["phone"] = new_phone
    if new_email:
        contact["email"] = new_email
    if new_address:
        contact["address"] = new_address

    print("Contact updated successfully.")

def main():
    user_info = get_user_info()
    contacts = load_contacts()

    print(f"\nHello, {user_info['name']}! Your telephone directory is ready.\n")

    while True:
        try:
            print_menu()
            choice = get_menu_choice()
            if choice is None:
                continue

            if choice == "1":
                add_contact(contacts)
            elif choice == "2":
                delete_contact(contacts)
            elif choice == "3":
                modify_contact(contacts)
            elif choice == "4":
                search_contacts(contacts)
            elif choice == "5":
                display_all_contacts(contacts)
            elif choice == "0":
                save_contacts(contacts)
                print(f"\nThank you, {user_info['name']}, for using the Telephone Directory. Goodbye!")
                break
        except KeyboardInterrupt:
            # Handle Ctrl+C gracefully
            print("\nKeyboard interrupt detected. If you want to exit, choose option 0 from the menu.")
        except Exception as e:
            # Generic catch-all to prevent accidental termination
            print(f"An unexpected error occurred: {e}")
            print("But don't worry, the program is still running.")

if __name__ == "__main__":
    main()

