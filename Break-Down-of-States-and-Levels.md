Instead of using states, the game has been divided in to area. Despite the name changes, it makes no difference as it just sounds right as oppose to calling it state it is simply replaced with area and serves the exact same purpose. 

area = 0: The menu of the game. Displays option such as start or quit which the player select.

area = 1: The beginning of the game. Initialized when the player press start in area = 0. Displays an input for the player to type in their name which will also be the name of the character.

area = 2: The second area in which the game will actually begin. The player's own home where they will be introduced to the premise of the game. This area is divided in to two if statements where if they visited the area once before(when they start the game) they will be given another section of dialogue. The area itself is the same but the dialogue and options will change. Same place but different events are taking place. May be changed depending on whether or not it works. 

area = 3: The guard barrack where the player begins his job as a city guard. Like area 2 there is a section that is hidden until the player visit the barrack a second time where the player will receive information regarding the victim's corpse such as cause of death, etc. 

area = 3.2: Technically area 3 but this area was created before using a boolean to trigger the hidden dialogue. The first time testing the hidden dialogue with a boolean caused some problem and instead an area 3.2 was created to substitute for the problem. Technically game wise located in the same place in area 3 but it is more or less its own state. Even if further testing with area 2 and the additional boolean triggers the hidden dialogue, 3.2 will not be changed to prevent any mishaps. Area 3.2 is where the morgue takes place but it is before the examination of the victim is complete. 

area = 4: The actual body of the victim is found. Thus beginning the investigation part of the game.

area = 4.2: Like 3.2, area 4.2 takes place also in area 4 but due to the hidden dialogue not working previously via boolean it was instead made in to a different state/area. 

area = 5: The blacksmith, a location where the player can interview witnesses for the murder.

area = 6: The general store besides the area where the victim was found. Again another witness is here. Like area 2, there is a second if statement with a boolean that when true reveals hidden dialogue during a second visit to the area.

area = 7: The church, another area of witnesses to the crime.

area = 8: Actual interrogation of the suspects or witnesses. This is where player determine and isolate those who are guilty and innocent. Depending on how the player act this will be the last area and will trigger nine possible endings. 

area = 9: If the player succeeded in isolating the most guilty members of all witnesses and suspect, the last area will be area 9 where the player determines between two most likely guilty suspect of who committed the crime and leads to three two additional possible ending. Due to the amount of if, if else and else statement in area 8, area 9 have been cut out and made separate to organize the code more otherwise, area 8 will be full of nested if among more nested if among even more nested ifs. 

area = 100: No actual reason to jump but it indicates that these are isolated areas. These areas does not belong to any actual area in the game and instead it is where the player and his partner will determine which area to go to next. Like the really big cross road or the lobby to the game so to speak. 

area = 100.1: Like 3.2, this area was created after testing hidden dialogue via boolean didn't work out so another separate area was created based on 100. Serves the same purpose as 100.

area = ENDING: Another separate area of the game where all of the possible ending are stored. They are kept in a separate area to prevent too much cluster in print statement and allows different branches of the story to reach the same conclusion. 