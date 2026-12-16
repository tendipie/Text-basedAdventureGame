# Text-based Zodiac Adventure Game
# A python-based zodiac adventure game that demonstrates conditional logic, nested dictionaries, iterative programming, and user input validation.

def show_instructions():  # Prints a main menu and the commands.
    print("Zodiac Realm Text Adventure Game")
    print("Collect all six celestial relics before facing the Nightmare Constellation.")
    print("Move commands: go North, go South, go East, go West")
    print("Add item to inventory: get item name")
    print("Exit the game: exit")
    print("*" * 30)   # Prints a divider to make the game a little easier to read.

def show_status(current_room, inventory, rooms): # Displays the player's current room, inventory, and visible item.
    print("\nYou are in the", current_room)
    print("Inventory:", inventory)

    if "item" in rooms[current_room]:
        print("You see a", rooms[current_room]["item"])

    print("*" * 30)

def main(): # Entire section controls the entire main gameplay loop.
    rooms = {  # The dictionary linking rooms, directions, and room items.
        "Astral Observatory": {
            "East": "Sun Sanctuary"
        },
        "Sun Sanctuary": {
            "North": "Lion's Den",
            "South": "Scorpion Cavern",
            "East": "Hall of Gemini",
            "West": "Astral Observatory",
            "item": "Solar Crown"
        },
        "Lion's Den": {
            "South": "Sun Sanctuary",
            "East": "Chamber of Nightmares",
            "item": "Lion Whisker"
        },
        "Hall of Gemini": {
            "West": "Sun Sanctuary",
            "North": "Moon Temple",
            "item": "Twin Mirror"
        },
        "Moon Temple": {
            "South": "Hall of Gemini",
            "item": "Moonstone"
        },
        "Scorpion Cavern": {
            "North": "Sun Sanctuary",
            "East": "Celestial Library",
            "item": "Scorpion Stinger"
        },
        "Celestial Library": {
            "West": "Scorpion Cavern",
            "item": "Star Chart of Destiny"
        },
        "Chamber of Nightmares": {
            "West": "Lion's Den",
            "villain": "Nightmare Constellation"
        }
    }
    current_room = "Astral Observatory" # Shows starting room/inventory.
    inventory = []

    required_items = 6  # The player needs six items to win.

    show_instructions()

    while True: # Main gameplay loop
        show_status(current_room, inventory, rooms)
        if "villain" in rooms[current_room]: # Checks if the player entered the villain room.
            if len(inventory) == required_items:
                print("You use the Star Chart of Destiny to cast the correct spell!")
                print("The Nightmare Constellation is defeated.")
                print("Balance has returned to the stars. You win!")
            else:
                print("The Nightmare Constellation sees every fear hidden in your soul.")
                print("You entered the Chamber of Nightmares before collecting all six relics.")
                print("Game Over!")
            break

        player_command = input("Enter your move:\n").strip()  # Gets player input.

        if player_command == "exit":  # Exits the game.
            print("Thanks for playing!")
            break

        elif player_command.startswith("go "): # Handles movement commands.
            direction = player_command[3:].title()

            if direction in rooms[current_room]:
                current_room = rooms[current_room][direction]
            else:
                print("You cannot go that way!")


        elif player_command.startswith("get "): # Loop that handles item collection commands such as retrieving or deleting.
            item_name = player_command[4:]

            if "item" in rooms[current_room]:
                current_item = rooms[current_room]["item"]

                if item_name == current_item:
                    inventory.append(current_item)
                    print(current_item, "retrieved!")

                    del rooms[current_room]["item"]   # Removes the item from the room after it is collected.
                else:
                    print("That item is not in this room.")
            else:
                print("There is no item in this room.")


        else:  # Handles invalid commands.
            print("Invalid command!")


# Start the game
main()
