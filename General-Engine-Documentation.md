There's a script titled "How_To_make_a_new_Chapter" which should explain most things.
However, I figured it might be useful to also put some information here.

# [General Documentation for Game Maker](https://docs.yoyogames.com/)

***

##First some things to keep things roughly organized:
When duplicating scripts for new chapters/parts please rename them properly.
Make sure to create a new folder for every chapter in both scripts, sprite, sounds, and objects.

***

# Globals & Variables

For a general overview of all the global variables please look at **General/globalInit**.

### global.state
The state is used to determine what room you are in basically.
It can also be used to define different game states.
Such as in the very beginning of the game I used it to determine if the door was open or not.
However, I recommend using **global.actions** (see below) for small things like that.

There's 3 global lists to save variables to. They work roughly like python dictionaries but a little bit worse.
### global.actions
Use this to check for whether or not the player has completed an action.
For example I used this in the demo to check if the player has showered yet.
The code for that is located in **ChapterExamples/chPart1.gml**

### global.evidence
Use this to save the evidence the player collects at the end of each chapter.
I've been saving the entire string as the value but we could always use codenames.
When you put in new evidence to be used make sure to edit **General/evidenceList.gml** to include it.

### global.inventory
Use this to save what the player has on him.
For example I used this in the demo to allow the player to pick up a teddy in his sister's room.
Then in Chapter 1 part 2 I had it so that if you had the teddy you could ask mom a direct question about it.
The code for that is located in **ChapterExamples/chPart1.gml** & **ChapterExamples/chPart2.gml**

### global.log
This list is used exclusively to display information to the player.
In every chapter for each piece of dialogue it is added to this list.
The scripts in **Message Log/*** handle this.

## Since Commit 17 List Functions are no longer used in scripting chapters.
Instead, use the following:

### addAction(string);
Adds an action to the global.actions list. Replaces the following code:
ds_list_add(global.actions, string);

### checkAction(string);
Check for an action in the global.actions list. Returns true if it exists and false otherwise.
Replaces the following code:
ds_list_find_index(global.actions, string);

### removeAction(string);
Removes the action from global.actions list. Replaces the following code:
ds_list_delete(global.actions, ds_list_find_index(global.actions, string));

### addInventory(string);
Adds an inventory item to the global.inventory list.
ds_list_add(global.inventory, string);

### checkInventory(string);
Checks for an item in the global.inventory list. Returns true is it exists and false otherwise.
Replaces the following code:
ds_list_find_index(global.inventory, string);

### removeInventory(string);
Removes an item from global.inventory list. Replaces the following code:
ds_list_delete(global.inventory, ds_list_find_index(global.inventory, string));

### msg(string);
Adds the message to the player's message log, replaces the following code:
ds_list_add(global.log, string);

## Using Lists: Deprecated in Chapter Scripts
The documentation for lists can be found [here](https://docs.yoyogames.com/source/dadiospice/002_reference/data%20structures/ds%20lists/index.html).

Note: You can only store real integers and strings in lists.

For the most part however, you'll be using the following functions:

`ds_list_add(<list>, <value>); //Adds the <value> to the <list>. `

`//Example: ds_list_add(global.log, "Hello World!");`

`ds_list_find_index(<list>, <value>); //Finds the index of a <value> in the list. Used for checks. Returns -1 if not found in list.`

`//Example: if(ds_list_find_index(global.inventory, "teddy") == -1){//do stuff}; `

`ds_list_delete(<list>, <index>); //Use this in conjunction with ds_list_find_index() to delete things from the list.`

`//Example: ds_list_delete(global.inventory, ds_list_find_index(global.inventory, "teddy"));`

***

# Scripts
So I've written most functions into scripts to keep things easily accessible instead of looking through code snippets in objects. Here's what each script does.

### General/globalInit.gml
Initializes global variables.

### General/Functions/saveGame.gml
Saves global variables (including lists) so that we may save and load games.

### General/Functions/loadGame.gml
Loads saved global variables.

### General/Functions/continueGame.gml
This functions sends you to the correct place when you hit continue.
**You must add a case for each new chapter so remember to edit this is you make a new chapter.**

### General/Functions/switchToPart.gml
Literally used to switch between ch[x]Part[x] scripts. Just pass in the script you're switching to.
`switchToPart(arg);`

### General/Functions/draw_text_colortags.gml
This is a script I found that lets you basically highlight drawn text in specific areas.
This lets us print the red text on specific sections. Very useful.
This function is automatically called when printing the message log.
To use colours when you're putting text into global.log use the following:

`str = "[c=255] Red Text [/c]"                   //Only for red text where 255 is the brightness of Red`

`"str = [c="+string($FF0000)+"] Blue Text [/c]"  //I'm not sure why but the guy who wrote the script reversed rgb into bgr so remember that.`

### General/Functions/evidencePicker.gml
This creates three buttons for each of the pieces of evidence you present.
You use this by passing in each argument as a function.
It's also responsible for darkening your screen.
`evidencePicker(arg1, arg2, arg3);`

### General/evidenceList.gml
This will eventually be used to count up the evidence at the end of the game.
**Whenever you add evidence to be picked make sure to add the case in this file.**

### General/Message log/*
The scripts in here are used to display messages in the message box.

### General/Introduction/*
These scripts are responsible for rendering the introduction monologues.

### General/Textbox/*
These scripts are to draw the text and capture the text you're writing into the command line.

## Chapter Scripts
Note: There's a folder with ChapterExamples for reference. This is so that when we implement the real chapters we still have a reference for this documentation and for ourselves.

### Chapter[x]/ch[x]Introduction.gml
Used to define the messages at the start of a new chapter. (The monologue)
Instructions for use are commented in.

### Chapter[x]/initCh[x]Part[x].gml
Used to allow introductory text as well redirect you for the continue script.
**Make sure to edit this file to let continue work properly when you create a new part/chapter.**

### Chapter[x]/ch[x]Part[x].gml
This is where the main body of the game is defined. Here you will find the global.state cases as well as if/else statements.
There are a large amount of comments contained in here to help you along.
An example of moving parts is present in **ChapterExamples/chPart1.gml** and an example of initiating evidence is present in **ChapterExamples/chPart2.gml**

### Chapter[x]/ch[x]Background.gml
For each room a background must be defined here. It uses the current global.state to draw the background.
**Make sure you edit this and include every case for your chapter/part.**

***

# Objects
I'm going to only reference the ones you need to worry about here.

### Chapter[x]/chapter[x]IntroObj
This initiates the room for each chapter. 
The only thing you need to change is the script it's running under <create>.

### Chapter[x]/chapter[x]Part[x]Obj
This is the controller for the dialogue in each chapter/part.
You'll need to edit both <create> and <release<enter>> events to run the correct scripts for your chapter/part.

### Chapter[x]/chapter[x]BackgroundObj
Just change the script to the new background script.

***

# Rooms
To make a new room just duplicate one of the previous rooms.
You will then need to replace the following objects with new ones:

* chapter[x]BackgroundObj
* chapter[x]IntroObj
* chapter[x]Part[x]Obj


***
Please let me know if anything is confusing!
There's a lot to edit before a chapter can be made so just ask me if things go wrong.

- Jayden


