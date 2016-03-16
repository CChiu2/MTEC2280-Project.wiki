`while(True):`
	`if(area == "0"):`
		`#Menu of the game.`
		`print("Welcome to (Name of Game TBD) \n Type in a number to proceed \n 1. Start \n 2. Quit")`
		`userInput = input("")`

		`if(userInput == "1"):`
			`area = "1"`
		`elif(userInput == "2"):`
			`break`

	`if(area == "1"):`
		`#Enter player name `
		`print("What is your name?")`
		`name = input("")`
		`time.sleep(2)`
		`#Need to ask professor about function regarding time delays`
		`#And probably something about text wraps`
		`print("Greetings, " + name + " \nYou were once a citizen in a city named Corona, \nwhich is the capital of a massive alliance...but none of that really matter")`
		`time.sleep(2)`
		`print("Following the footstep of your father you decided to become a city guard.")`
		`time.sleep(2)`
		`print("This isn't a tale of grandeur or famous battle, nope just that of a city guard")`
		`time.sleep(2)`
		`print("At least the pay is good and less life threatening")`

		`area = "2"`
		`#The game begins and move towards its first scene`

`#___________PLAYER HOME, AREA IS 2, _________________________________`
	`if(area == "2"):`
		`print("____________________________________________")`
		`hidHomeDialogue = 0`
		`time.sleep(3)`
		`#Player home`
		`print(name + "'s House")`
		`time.sleep(2)`
		`print("Remember those customizable home in games?")`
		`time.sleep(2)`
		`print("This isn't one of those.")`
		`time.sleep(2)`
		`print("You hear the call of a rooster.")`
		`time.sleep(2)`
		`print("There's a knock on the door..")`
		`print("1. Answer the Door \n2. Ignore it")`
		`playerResp = input("")`

		`def areaOne(a1response):`
			`if(a1response == "1"):`
				`return(1)`
			`if(a1response == "2"):`
				`return(2)`
			`if(a1response == "3"):`
				`return(3)`

		`if(playerResp == "1"):`
			`time.sleep(1)`
			`print("There's a man in tattered clothing standing in your doorway")`
			`time.sleep(1)`
			`print("Messenger: Good morning Mr. " + name + "!")`
			`print("1.'Who are you?' \n2.'Good morning' \n3.[Close the Door]")`
			`messengerResp = input("")`
			`dialogueA1 = areaOne(messengerResp)`

		`if(playerResp == "2"):`
			`dialogueA1 = areaOne("3")`
`#------------------------DIALOGUE A1---------------------------------`
		`if(dialogueA1 == 1):`
				`print("'I'm the morning messenger sir. I am suppose to wake you this morning'")`
				`time.sleep(1)`
				`print(name + ": 'Ah right.'")`
				`time.sleep(1)`
				`print("1.'Good morning' \n2.[Close the Door]")`
				`messengerResp2 = input("")`
				`if(messengerResp2 == "2"):`
					`dialogueA1 = areaOne("3")`
				`elif(messengerResp2 == "1"):`
					`dialogueA1 = areaOne("2")`

		`if(dialogueA1 == 2):`
				`time.sleep(1)`
				`print("Morning Messenger:'Morning sir, now that I've woke you, I must wake the others.'")`
				`time.sleep(1)`
				`print("[The tattered man ran down the street and continue knocking on doors]")`

		`if(dialogueA1 == 3):`
				`print("'Mr. " + name + " you need to wake up! It's dawn!'")`
				`time.sleep(1)`
				`print("Finally, you got up and answered the door")`
				`time.sleep(2)`
				`print(name + ": '...Morning'")`
				`time.sleep(1)`
				`print("Morning Messenger:'Morning sir, now that I've woke you, I must wake the others.'")`
				`time.sleep(1)`
				`print("[The tattered man ran down the street and continue knocking on doors]")`
`#--------------------------------------------------------------------`
		
		`time.sleep(2)`
		`print("Today is your first day on the job.")`
		`time.sleep(2)`
		`print("Your partner awaits you in the barrack.")`
		`time.sleep(2)`
		`print("Your first day as a city guard...just like your father.")`
		`time.sleep(2)`
		`print("You don the once proud red armor of your father,")`
		`time.sleep(2)`
		`print("a typical Coronian armor that has endured much.")`
		`time.sleep(2)`
		`print("And proceeded to the guard barrack.")`
		`area = "3"`
`#-----------------Codes for Dialogue when returning home-------------`
		`#if(hidHomeDialogue == 1 and ):`
			`#If this is the second time player is in area 2 then different dialogue will be triggered even if the state is the same`

`#___________GUARD BARRACK, AREA IS 3,_______________________________`
`#Hidden Dialogue:Change the varaible that causes different if statement`
	`if(area == "3"):`
		`print("____________________________________________")`
		`time.sleep(3)`
		`print("Coronian Guard Barrack")`
		`time.sleep(1)`
		`print("A large building with brick exterior and a wooden interior")`
		`time.sleep(1)`
		`print("Wooden tables and chairs lying around with racks of weapons and armors to the side")`
		`time.sleep(1)`
		`print("The barrck is already full of guards both on and off duty \ndoing different things ranging from playing cards to eating \ntheir breakfast around the tables.")`
		`time.sleep(2)`
		`print("You approach the captain of the barrack and salute")`
		`time.sleep(1)`
		`print("Captain Faust: 'Welcome " + name + ". We've been expecting you.'")`
		`time.sleep(1)`
		`print(name + ": 'Good morning captain.'")`
		`time.sleep(1)`
		`print("Captain Faust: 'Nervous about your first day?'")`
		`print("1. 'Not at all.' \n2. 'A little.' \n3. 'Very..'")`
		`dialogueA3a = input("")`
		`if(dialogueA3a == "1"):`
			`time.sleep(1)`
			`print("Captain Faust: 'Really? Good keep up that energy.'")`
		`elif(dialogueA3a == "2"):`
			`time.sleep(1)`
			`print("Captain Faust: 'That's to be expected. No worries.'")`
		`elif(dialogueA3a == "3"):`
			`time.sleep(1)`
			`print("Captain Faust: 'Hah! Don't worry son. We don't bite'")`

		`time.sleep(1)`
		`print(name + ": 'Yes sir.'")`
		`time.sleep(1)`
		`print("Captain Faust: 'So. have you gotten a chance to meet your partner?'")`
		`time.sleep(1)`
		`print(name + ": 'No. I'm afraid not.'")`
		`time.sleep(1)`
		`print("Captain Faust: 'Well head on in.'")`
		`time.sleep(1)`
		`print("Captain Faust: 'His name is Adam Coleridge. Just look for him near the gambling table.'")`
		`time.sleep(1)`
		`print("1. 'Yes sir.' \n2. 'May I ask a few question?'")`
		`dialogueA3b = input("")`
		`if(dialogueA3b == "2"):`
				`time.sleep(1)`
				`print("Captain Faust: 'Sure, anything to keep me from the paper work.'")`
				`while(True):`
					`print("1. 'What's my partner, Coleridge like?' \n2. 'So what's my duty?' \n3. 'Tell me about the city.' \n4. 'Tell me about the barrack' \n5. 'Nevermind.'")`
					`dialogueA3c = input("")`
					`if(dialogueA3c == "1"):`
						`time.sleep(1)`
						`print("Captain Faust: 'Coleridege eh? Well from a professional standpoint he's a good guard.'")`
						`time.sleep(1)`
						`print("Captain Faust: 'On a personal though, he can get a little rowdy.'")`
						`time.sleep(1)`
						`print("Captain Faust: 'One of those tough guys but he's a good mentor I assure you just don't ever gamble with him.'")`
						`time.sleep(1)`
						`print(name + ": 'Why?'")`
						`time.sleep(1)`
						`print("Captain Faust: 'He has a bit of a temper when he loses and he does...a lot.")`
						`time.sleep(1)`
						`print("Captain Faust: 'If he's betting on you on a deadpool")`
						`print("you can bet your ass you'll be untouchable.'")`
						`time.sleep(1)`
						`print("Captain Faust: 'Hahaha!'")`
						`time.sleep(1)`
						`print("Captain Faust: 'Well! Do you need anything else?'")`
						`time.sleep(1)`
					`if(dialogueA3c == "2"):`
						`print("Captain Faust: 'Duty eh?'")`
						`time.sleep(1)`
						`print("Captain Faust: 'What every guard does I suppose. Keep the peace. Simple enough right?'")`
						`time.sleep(1)`
						`print(name + ": 'I guess...'")`
						`time.sleep(1)`
						`print("Captain Faust: 'Don't worry. Coleridge will brief you.")`
						`print(name + ": 'Right.'")`
						`time.sleep(1)`
						`print("Captain Faust: 'Anything else?'")`
						`time.sleep(1)`
					`if(dialogueA3c == "3"):`
						`print("Captain Faust: 'The city? Didn't you grow up here?'")`
						`time.sleep(1)`
						`print(name + ": 'Yes, but in a guard's point of view I suppose.'")`
						`time.sleep(1)`
						`print("Captain Faust: 'I suppose there are things we know that a civilian doesn't'")`
						`time.sleep(1)`
						`print("Captain Faust: 'Well as you know, Corona is divided in to three sections.")`
						`time.sleep(1)`
						`print("Captain Faust: 'The nobles, the commoners and the slums.'")`
						`time.sleep(1)`
						`print("Captain Faust: 'Our station is mostly the commons, the market especially.'")`
						`time.sleep(1)`
						`print("Captain Faust: 'In fact, you and Coleridge will be patrolling the markets today.'")`
						`time.sleep(1)`
						`print("Captain Faust: 'The worst of the market is really just petty thief and the occasion shouting match between merchants.'")`
						`time.sleep(1)`
						`print("Captain Faust: 'That's all I can spare for now, but if you want to know more, I'm sure you can find more information in the archive.'")`
						`time.sleep(1)`
						`print(name + ": 'Okay, thank you captain.'")`
						`time.sleep(1)`
						`print("Captain Faust: 'No problem, anything else?'")`
						`time.sleep(1)`
					`if(dialogueA3c == "4"):`
						`print("Captain Faust: 'The barrack? What's to tell?'")`
						`time.sleep(1)`
						`print("Captain Faust: 'Well, let's see..")`
						`time.sleep(1)`
						`print("Captain Faust: 'The building is pretty old.")`
						`time.sleep(1)`
						`print("Captain Faust: 'The mess hall is where our commons are.'")`
						`time.sleep(1)`
						`print("Captain Faust: 'Most of the guards are gathered there when they're off duty.")`
						`time.sleep(1)`
						`print("Captain Faust: 'I'm not really strict about the rule.'")`
						`time.sleep(1)`
						`print("Captain Faust: 'I only ask that there's no drinking in the barrack for obvious reasons.'")`
						`time.sleep(1)`
						`print(name + ": 'Right.'")`
						`time.sleep(1)`
						`print("Captain Faust: 'That's all I have to say about the barrack. Anything else?'")`
						`time.sleep(1)`
					`if(dialogueA3c == "5"):`
						`print("Captain Faust: 'Alright. Fair enough.'")`
						`time.sleep(1)`
						`print("Captain Faust: 'Head on in, and find Coleridge.'")`
						`time.sleep(1)`
						`print(name + ": 'Yes captain.'")`
						`time.sleep(1)`
						`break`

`#--------------------------Starting Dialogue with Partner-------------`
		`time.sleep(3)`
		`print("You approach your new partner \nwho sits at one of the table piled with cards and coins")`
		`time.sleep(2)`
		`print("[BEWARE OF RESPONSE TO YOUR PARTNER]")`
		`time.sleep(2)`
		`print("A gruff, hairy looking man with a weary looking complexion \n but clearly far too much energy for gambling looks up at you.")`
		`time.sleep(2)`
		`print("'What are you looking at?'")`
		`print("1. 'Good morning! I'm your partner!' \n2. 'I'm your new partner.' \n3. 'Dumbass, I'm your new partner.'")`
		`dialogueA3d = input("")`
`#------------------DIALOGUE A3D---------------------------------------`
		`if(dialogueA3d == "1"):`
			`time.sleep(1)`
			`print("Coleridge: '..You're kidding me..'")`
			`time.sleep(1)`
			`print(name + ": 'I'm not.'")`
			`time.sleep(1)`
			`print("Coleridge: 'Aw god...'")`
			`time.sleep(1)`
			`print(name + "'Is there a problem?'")`
			`time.sleep(1)`
			`print("Coleridge: 'No, no, absolute not. It's just..too early in the morning for rainbows and sunshine.")`
			`time.sleep(1)`
			`partnerRel = 3`

		`elif(dialogueA3d == "2"):`
			`time.sleep(1)`
			`print("The man looks up and down inspecting you")`
			`time.sleep(1)`
			`print("Coleridge: 'Alright..fair enough, you look competent enough.'")`
			`time.sleep(1)`
			`print(name + ": 'Fair enough. It's nice to meet you.'")`
			`time.sleep(1)`
			`partnerRel = 5`

		`elif(dialogueA3c == "3"):`
			`time.sleep(1)`
			`print("The man slowly stands up ")`
			`time.sleep(1)`
			`print("The other guards around the gambling table stops")`
			`time.sleep(1)`
			`print("Coleridge: 'New partner huh...'")`
			`time.sleep(1)`
			`print("Coleridge gives you a fake smile")`
			`time.sleep(1)`
			`print("Coleridge: 'Nice to meet you too..smart-ass'")`
			`time.sleep(1)`
			`parnterRel = 0`
`#------------------END DIALOGUE FOR AREA 3 FIRST VISIT----------------`
		`print("Coleridge: 'Name's Coleridge...")`
		`time.sleep(1)`
		`print(name + ": 'Yeah, I know. Captain Faust introduced you already.'")`
		`time.sleep(1)`
		`print(name + ": 'My name's " + name + ".'")`
		`time.sleep(1)`
		`print("Coleridge: 'Okay, alright. Well, seems like you're all ready to go.'")`
		`time.sleep(1)`
		`print(name + ": 'Yeah.'")`
		`time.sleep(1)`
		`print("Coleridge: 'Have you got a bag yet?'")`
		`time.sleep(1)`
		`print(name + ": 'Uh..bag?'")`
		`time.sleep(1)`
		`print("Coleridge: 'Yeah. All of us get a bag, to carry stuff just in case.'")`
		`time.sleep(1)`
		`print("[Coleridge tosses an empty brown bag at you.]")`
		`time.sleep(1)`
		`print("Coleridge: 'If you want to access your inventory press 'i' or type 'inventory''")`
		`time.sleep(1)`
		`print(name + ": 'Uh..what?'")`
		`time.sleep(1)`
		`print("Coleridge: 'I was breaking the fourth wall. We ain't got time for tutorial.'")`
		`time.sleep(1)`
		`print(name + ": 'Okay...'")`
		`time.sleep(1)`
		`area = "4"`
`#-----------------Codes for Dialogue when returning to barrack----------`
		`#if(hidBarrackDialogue == 1 and ):`
			`#If this is the second time player is in area 3 then different dialogue will be triggered even if the state is the same`
`#-----------------------------------------------------------------------`
	`if(area == "4"):`
		`time.sleep(3)`
		`print("____________________________________________")`

`#-----------------------------------------------------------------------`
