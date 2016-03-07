`import sys
import time

#The game consists of six area being, Blacksmith, Church, Street
#Guard Barrack, Home, Mage Tower. Six states are required

area = "0"
#Additional state/area will be required due to additional dialogue 
#Choices or tutorial/menu other areas etc.

#Will put function on hold until a proper structure is created
#Function probably used for invalid input
#def invalidInput(PInput):
#	if(PInput == 0):
#		print("Invalid response, try again")

while(True):
	if(area == "0"):
		#Menu of the game.
		print("Welcome to (Name of Game TBD) \n Type in a number to proceed \n 1. Start \n 2. Quit")
		userInput = input("")

		if(userInput == "1"):
			area = "1"
		elif(userInput == "2"):
			break

	if(area == "1"):
		#Enter player name 
		print("What is your name?")
		name = input("")
		time.sleep(2)
		#Need to ask professor about function regarding time delays
		#And probably something about text wraps
		print("Greetings, " + name + " \nYou were once a citizen in a city named Corona, \nwhich is the capital of a massive alliance...but none of that really matter")
		time.sleep(2)
		print("Following the footstep of your father you decided to become a city guard.")
		time.sleep(2)
		print("This isn't a tale of grandeur or famous battle, nope just that of a city guard")
		time.sleep(2)
		print("At least the pay is good and less life threatening")

		area = "2"
		#The game begins and move towards its first scene

#___________PLAYER HOME, AREA IS 2, _________________________________
	if(area == "2"):
		print("____________________________________________")
		hidHomeDialogue = 0
		time.sleep(3)
		#Player home
		print(name + "'s House")
		time.sleep(2)
		print("Remember those customizable home in games?")
		time.sleep(2)
		print("This isn't one of those.")
		time.sleep(2)
		print("You hear the call of a rooster.")
		time.sleep(2)
		print("There's a knock on the door..")
		print("1. Answer the Door \n2. Ignore it")
		playerResp = input("")

		def areaOne(a1response):
			if(a1response == "1"):
				return(1)
			if(a1response == "2"):
				return(2)
			if(a1response == "3"):
				return(3)

		if(playerResp == "1"):
			time.sleep(1)
			print("There's a man in tattered clothing standing in your doorway")
			time.sleep(1)
			print("Messenger: Good morning Mr. " + name + "!")
			print("1.'Who are you?' \n2.'Good morning' \n3.[Close the Door]")
			messengerResp = input("")
			dialogueA1 = areaOne(messengerResp)

		if(playerResp == "2"):
			dialogueA1 = areaOne("3")
#--------------------------------------------------------------------
		if(dialogueA1 == 1):
				print("'I'm the morning messenger sir. I am suppose to wake you this morning'")
				time.sleep(1)
				print(name + ": 'Ah right.'")
				time.sleep(1)
				print("1.'Good morning' \n2.[Close the Door]")
				messengerResp2 = input("")
				if(messengerResp2 == "2"):
					dialogueA1 = areaOne("3")
				elif(messengerResp2 == "1"):
					dialogueA1 = areaOne("2")

		if(dialogueA1 == 2):
				time.sleep(1)
				print("Morning Messenger:'Morning sir, now that I've woke you, I must wake the others.'")
				time.sleep(1)
				print("The tattered man ran down the street and continue knocking on doors")

		if(dialogueA1 == 3):
				print("'Mr. " + name + " you need to wake up! It's dawn!'")
				time.sleep(1)
				print("Finally, you got up and answered the door")
				time.sleep(2)
				print(name + ": '...Morning'")
				time.sleep(1)
				print("Morning Messenger:'Morning sir, now that I've woke you, I must wake the others.'")
				time.sleep(1)
				print("The tattered man ran down the street and continue knocking on doors")
#--------------------------------------------------------------------
		
		time.sleep(2)
		print("Today is your first day on the job.")
		time.sleep(2)
		print("Your partner awaits you in the barrack.")
		time.sleep(2)
		print("Your first day as a city guard...just like your father.")
		time.sleep(2)
		print("You don the once proud red armor of your father,")
		time.sleep(2)
		print("a typical Coronian armor that has endured much.")
		time.sleep(2)
		print("And proceeded to the guard barrack.")
		area = "3"
#-----------------Codes for Dialogue when returning home-------------
		#if(hidHomeDialogue == 1 and ):
			#If this is the second time player is in area 2 then different dialogue will be triggered even if the state is the same

#___________GUARD BARRACK, AREA IS 3,_______________________________
#Hidden Dialogue:Change the varaible that causes different if statement
	if(area == "3"):
		print("____________________________________________")
		time.sleep(3)
		print("Coronian Guard Barrack")
		time.sleep(1)
		print("A large building with brick exterior and a wooden interior")
		time.sleep(1)
		print("Wooden tables and chairs lying around with racks of weapons and armors to the side")
		time.sleep(1)
		print("The barrck is already full of guards both on and off duty \ndoing different things ranging from playing cards to eating \ntheir breakfast around the tables.")\
		print("You approach the captain of the barrack and salute")
		print("Captain Leis: 'Welcome " + name + ". We've been expecting you.'")
		print("1. 'Morning Captain!'' \n2.'Greetings Captain Leis' \n3.'")

	#--------------------------Dialogue with Partner-----------------
		time.sleep(3)
		print("You approach your new partner \nwho sits at one of the table piled with cards and coins")
		time.sleep(2)
		print("A gruff, hairy looking man with a weary looking complexion \n but clearly far too much energy for gambling looks up at you.")
		time.sleep(2)
		print("'What are you looking at?'")
		print("1. 'Good morning! I'm your partner!' \n2. 'I'm your new partner.' \n3. 'Dumbass, I'm your new partner.'")
		dialogueA3 = input("")
		if(dialogueA3b = "1"):
			time.sleep(1)
			print("'..You're kidding me..'")
			time.sleep(1)
			print(name + ": 'I'm not.'")
			time.sleep(1)
			print("'Aw god...'")
			time.sleep(1)
			print(name + "'Is there a problem?'")
			time.sleep(1)
			print("'No, no, absolute not. It's just..too early in the morning for rainbows and sunshine.")
			time.sleep(1)
		elif(dialogueA3b = "2"):
			time.sleep(1)
			print("The man looks up and down inspecting you")
			print("'Alright..fair enough, you look competent enough.'")
			print(name + ": 'Fair enough. It's nice to meet you.'")
		elif(dialogueA3b = "3"):
			print("The man slowly stands up ")
`
