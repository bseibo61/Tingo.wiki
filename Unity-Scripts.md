# Unity Scripts

There are a few scripts that we maintain in Unity to keep the core of the game running.

### Feed
Feed is the script that deals with the health system.  The top variables are for changing the rate that the Tingo loses health, and how much health each berry is worth.

The start function goes into the PlayerPrefs, where variables can be saved even when the app is closed and opened, and sets the health bar, number of berries, and XP at the correct saved points.  It also takes in to account the new steps that were taken since the last time the app was opened and drains the proper amount of health.

The onClick function is for when the feed Tingo button is clicked.  It determines if the Tingo can be fed, and deducts berries.

OnHealthChange updates the health slider.

### Death
This is a short simple script which resets all stored values, sets berries to 5, and allows the user to change scenes back to main.

### Menu
This script has the variabe STEPS_PER_BERRY, which determines how much health each berry is worth and the variable STEPS_PER_XP, which determines how many steps are needed to level up.  This script primarily deals with steps but also gets the level and amount of XP from PlayerPrefs and allows the user to change back to the main scene.

### Camera Movement
This takes input from the touchscreen and moves the camera around the scene.  It also handles zooming and has bounds for where the person can move.

### Event Manager
Has a list of observers and notifies them when an action happens.  There is a dictionary of observers so multiple people can track one listener.  This handles all of the events related with speech recognition. 

### Speech Catcher 
Listens to the event manager and displays text on screen when voice is processed

### Step Text
Finds the current amount of steps that have been taken in the day using Unity pedometer library 

### Voice Button
Triggers the voice recording to start, listens to the speech, stops, then uses the event manager to dispatch an event to any observer that's listening.

### Parent Path
Sets the different paths across the scene that the Tingo will take

### Path Anim
A testing script for different animations

### Test Speach
Gets the words that were spoken as a string and parses it, checks for different animations it can do, and performs the correct animations.

### test Modal
Overlay panel to be used later for neural network feedback, allows user to tell whether or not the animation used was correct (will be used for later implementation).

### Bring To Front
Simple script to bring overlay to the front of the scene.

### Modal Panel
Overlay manager working with test Modal, adds listeners and gets the object needed to overlay the panel.