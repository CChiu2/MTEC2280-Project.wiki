#### Python Game Idea:(Copied from MTEC2280 Repository)

My idea is to create a detective or a investigative type game. Text adventure and this genre of game will work together well overall seeing as it is more dialogue heavy and requires less usage of directions. Instead of a traditional detective game however, it will be taken place in more fantasy and medieval setting where magic is involve and makes the situation slightly more complicated. The game will mostly be interaction through dialogue and securing evidence or testimony that opens up more dialogue choices and eventually leading to the player accusing a killer.

#### Future Development and Expansion
For our future goal we wish to finish the game with at least two mode of game play. In addition to the regular dialogue required and investigation to obtain any additional evidence, the second mode will be the interrogation in which the player must use deductive reasoning and present the evidence they collected to create additional routes or information to appear. In addition to the area that is already done, there is several more additional area with evidences and witnesses, including the blacksmith, the general store and the church. These area will also have extra dialogue that varies depending on which area you visit first or changes that are caused by information. As of now the evidence list is short, so we want to expand on the item and usage of inventory as the game progresses.

Besides finishing the code itself we also wish to implement music to the menu theme or variation of the same song with different tempo based on whether the game has reached a high or low point. We also will implement three LED that will turn on based on how well the player is interrogating the suspect or witness with green being, not so well, yellow being the suspect or witness is on edge or showing suspicious behavior/withheld evidence and last with red indicating that the suspect or witness is starting to become fluster and displays contradictions and inconsistency.

####The Project:
The project functions to an extend. The testing version and actual version runs without any visible syntax error. There are several oddity such as the repeat of different if statements or if statements that are not suppose to run are running but for the most part the game can run a great deal without hitting an error(on the testing version anyway). Most of it consist of print statement and if statements in nested if statements. 

Several areas or states that contain hidden dialogue that are triggered by an additional boolean was the most problematic for either one or two problem.

1. The first person is that the boolean aren't define. In order to fix this, I place the boolean on top of the code and have it as false as a default until it becomes true and execute the if statement.

![](https://raw.githubusercontent.com/CChiu2/MTEC2280-Project/master/Error%201.JPG)

![](https://raw.githubusercontent.com/CChiu2/MTEC2280-Project/master/Code%205.JPG)

2. The second problem being that when the first if statement such as 

![](https://raw.githubusercontent.com/CChiu2/MTEC2280-Project/master/Code%202.JPG)

runs the other if statement also runs...

![](https://raw.githubusercontent.com/CChiu2/MTEC2280-Project/master/Code%204.JPG)

and causes the two statement to run together. In order to fix this I added a false to the first statement..

![](https://raw.githubusercontent.com/CChiu2/MTEC2280-Project/master/Code%203.JPG)

so the first code won't run. Since most of the code are print statement there isn't a great deal of issue. The other problematic area is working with the inventory and the notepad. 

Due to the heavily narrative nature of the game majority of the code consist of print statements. The main mechanic lies in the inventory and the notepad system in which the player type in "inventory" or "i" during interview to access inventory and access a list of item which they can view to review any information or evidence they have. The list of item comes from arrays which throughout the game have evidence in the game that are constantly being added to it. 

![](https://raw.githubusercontent.com/CChiu2/MTEC2280-Project/master/Code%209.JPG)

These are the arrays originally and throughout the game more objects are added...

![](https://raw.githubusercontent.com/CChiu2/MTEC2280-Project/master/Code%208.JPG)
![](https://raw.githubusercontent.com/CChiu2/MTEC2280-Project/master/Code%2010.JPG)

In order to display each of the object in an organized list, a loop was created for until the player types exit and quit the inventory or notepad...

![](https://raw.githubusercontent.com/CChiu2/MTEC2280-Project/master/Code%206.JPG)

List of some objects in the game along with their description:

![](https://raw.githubusercontent.com/CChiu2/MTEC2280-Project/master/Code%207.JPG)

The notepad for the game goes inside the function for the inventory as well. The notepad can be access via the inventory and therefore they are in the same function and same set of loops.

![](https://github.com/CChiu2/MTEC2280-Project/blob/master/Code%2011.JPG)

The notepad works slightly different than the inventory however. The inventory displays item description when the item name is typed. In the notepad, testimony and notes are often display together in a list with each of their description. 

![](https://raw.githubusercontent.com/CChiu2/MTEC2280-Project/master/Code%2013.JPG)

A small list of some of the notes and testimony:

![](https://raw.githubusercontent.com/CChiu2/MTEC2280-Project/master/Code%2012.JPG)

The actual game running the notepad:

![](https://raw.githubusercontent.com/CChiu2/MTEC2280-Project/master/Code%2014.JPG)

In order to finish the game, the player as the detective must find the real culprit of the crime. This is done through series of if and else statement where the player are shown your list of evidence and they must determine which evidence makes sense. By typing in the correct name of the evidence it will trigger the if statement which will be the correct answer and move you closer towards a conviction or an else statement in which the accused will dismiss the unsupported evidence and goes free.

![](https://raw.githubusercontent.com/CChiu2/MTEC2280-Project/master/Code%2015.JPG)

![](https://raw.githubusercontent.com/CChiu2/MTEC2280-Project/master/Code%2016.JPG)

Depending how well you did and which criminal you successfully or fail to convict it will lead to twelve different ending...

![](https://github.com/CChiu2/MTEC2280-Project/blob/master/Code%2017.JPG)

You can literally accuse every character you come across(Except two that I forgot)

![](https://raw.githubusercontent.com/CChiu2/MTEC2280-Project/master/Code%2018.JPG)

but accusing people who for sure is not the murderer have consequences.

![](https://raw.githubusercontent.com/CChiu2/MTEC2280-Project/master/Code%2019.JPG)

Overall the coding of the game wasn't too problematic. The syntax error heavily stem from misspelling of the word partner to parnter which require finding the typos in control + F which was quite a few as well as some missing colons at the end of if statements or mismatch indentation. The most difficult part of coding this is simply the sheer length. Even without the time.sleep statements the game compose of a total of 3779 lines but since most of them were print statement, not a great deal of trouble was there. 

