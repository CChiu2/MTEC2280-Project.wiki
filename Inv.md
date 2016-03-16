import sys
import random
import playerInv
import inventory

playerInv = "I" or "inventory"


print("to see items click 'I' or 'inventory'")

if (playerInv == "I" or playerInv == "inventory"):
    inventory = Inventory(apple,grapes)
    inventory.add_item(apple)
    inventory.add_item(Item)
    inventory.print_items(apple, grapes)
    inventory = {'': {''},

    for name, item in inventory.items():
    print "apple, grapes"

listItems = ["apple, grapes"]


while(True):

	command = input("Input something: ")

	command = command.strip()

	if(command == "exit"):
		break

	command = command.capitalize()

	#print(type(command))
	print(command)

	count = listItems.count(command)

	print("Number of " + str(command) + " in list: " + str(count))

print ("exit")
