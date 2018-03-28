# Unity Scripts

There are a few scripts that we maintain in Unity to keep the core of the game running.

### Feed
Feed is the script that deals with the health system.  The top variables are for changing the rate that the Tingo loses health, earns berries, earns XP, and how much the berries are worth.

The start function goes into the PlayerPrefs, where variables can be saved even when the app is closed and opened, and sets the health bar, number of berries, and XP at the correct saved points.  It also takes in to account the new steps that were taken since the last time the app was opened and calculates the number of berries or XP that the user should get from these steps.  The health drain is also computed in this function.

The onClick function is for when the feed Tingo button is clicked.  It determines if the Tingo can be fed, and deducts berries

OnHealthChange updates the health slider

### Death
This is a short simple script which resets all stored values, sets berries to 5, and allows the user to change scenes back to main

### Menu
This script only gets the level and ammount of XP from PlayerPrefs and allows the user to change back to the main scene

