# Table of contents
[**Main Menu Tests**](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Manual-Test-Plan##Test-Main-Menu-fuctionality)  
[**Single Player Tests**](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Manual-Test-Plan##Test-Single-Player-fuctionality)  
[**Multiplayer Tests**](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Manual-Test-Plan##Test-Multiplayer-Fuctionality)  
[**Customization Tests**](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Manual-Test-Plan##Test-Customization-Fuctionality)  
[**Options Tests**](https://github.com/Rocket-Eagle/Rocket-Eagle/wiki/Manual-Test-Plan##Test-Options-Fuctionality)  


## Test Main Menu Functionality  
> **Verify the main menu navigation works as expected**
> > * Verify the main menu loads as expected 
> > * Select single player 
> > * Verify the single player screen loads as expected 
> > * Press the back button 
> > * Verify the main menu loads as expected 
> > * Select multiplayer 
> > * Verify the single player screen loads as expected 
> > * Press the back button 
> > * Verify the main menu loads as expected 
> > * Select customization 
> > * Verify the single player screen loads as expected 
> > * Press the back button 
> > * Verify the main menu loads as expected 
> > * Select settings 
> > * Verify the single player screen loads as expected 
> > * Press the back button 
> > * Verify the main menu loads as expected 


## Test Single Player Functionality
> **Verify Single Player Menu Navigation**
> > * Verify the main menu is loaded as expected 
> > * From main menu select single player 
> > * Verify single player is loaded as expected 
> > * Verify pressing back button returns player to the main menu 
> > * Select single player again 
> > * Verify the left arrow swaps the map preview image 
> > * Verify the right arrow swaps the map preview image 

> **Verify Single Player Gameplay**
> > * From the main menu select single player 
> > * Select a map
> > * Verify the player spawns in 
> > * Verify tapping the screen makes the player move upwards 
> > * Verify gravity is in effect 
> > * Verify the player can complete a lap 
> > * Verify the lap count increments properly 
> > * Verify the finish line is visible 
> > * Verify the player can finish the game 
> > * Verify the final time is displayed 
> > * Verify the total BirdCoin earned is displayed
> > * Verify the player can replay the level 
> > * Verify the player can return to the main menu 

> **Verify Single Player Items**
> > * Pick up an item crate
> > * Verify a random item is shown in the UI
> > * Use the item
> > * Verify the item works properly
> > * Verify the item properly affects player
> > * Verify the item can no longer be used
> > * Verify the item is no longer displayed in the player UI

> **Verify Single Player Map Selection**
> > * From the main menu select single player 
> > * Choose a map to play 
> > * Verify that map displayed is the one loaded 
> > * Repeat for all the game maps


## Test Multiplayer Functionality 
> **Verify Multiplayer Navigation**
> > * Verify the main menu is loaded as expected 
> > * From the main menu select multiplayer 
> > * Verify display name is shown as expected
> > * Verify back takes you to the main menu
> > * From the main menu select multiplayer 
> > * Verify continue button takes player to the landing page 
> > * Verify back button takes player to the display name page
> > * Press continue button 
> > * Verify pressing host lobby brings up lobby screen
> > * Verify join lobby button leads to game code screen 
> > * Verify back button displays the landing page 
> > * Press join lobby button 
> > * Verify the join button brings up the lobby screen

> **Verify Joining a Lobby**
> > * From the main menu select multiplayer 
> > * Create a display name 
> > * Select Join Lobby 
> > * Verify the room code text input can be changed 
> > * Enter a valid room code (localhost for local testing)
> > * Click join button 
> > * Verify player can join and the lobby is correct

> **Verify Lobby System Consistency Between Players**
> > * Start 2-4 instances of the game 
> > * From main menu select multiplayer for all instances 
> > * Create display names for all instances 
> > * For one instance, select host a lobby 
> > * Have the other instances join the lobby 
> > * Verify the names being displayed are correct and consistent between all instances 
> > * Verify one player toggling the ready status is properly reflected in the UI between all lobby instances 
> > * Verify the start button is ineffective if all players aren’t ready 
> > * Verify all players can ready up 
> > * Verify the start button is only visible for the host instance 
> > * Verify the start button can be pressed when all players are ready

> **Verify Loading a Lobby into a Game**
> > * Start 2-4 instances of the game 
> > * From main menu select multiplayer for all instances 
> > * Create display names for all instances 
> > * For one instance, select host a lobby 
> > * Have the other instances join the lobby 
> > * Have all instances ready up 
> > * Have the host press the start button 
> > * Verify the same map is loaded for all players 
> > * Verify all players in the lobby are loaded into the same map instance 
> > * Verify all players have a visible character in the scene 

> **Verify Gameplay**
> > * Verify the countdown timer is displayed 
> > * Verify players can all move their own character 
> > * Verify players can only control one character 
> > * Verify movements are synchronized across the network 
> > * Verify tapping the screen makes the player move upwards 
> > * Verify gravity is in effect 
> > * Verify the player can complete a lap 
> > * Verify the lap count increments properly 
> > * Verify the finish line is visible 
> > * Verify the player can finish the game 
> > * Verify all players are taken to end screen   
> > * Verify all players are correctly told if they won or lost
> > * Verify players can be taken to the next match
> > * Verify players can end the server session by exiting on the finish screen 

> **Verify MultiPlayer Items**
> > * Pick up an item crate
> > * Verify a random item is shown in the UI
> > * Use the item
> > * Verify the item works properly
> > * Verify the item properly affects player
> > * Verify the item can no longer be used
> > * Verify the item is no longer displayed in the player UI

## Test Customization Functionality 
> **Verify Customization Menu Navigation**
> > * Verify the main menu is loaded as expected 
> > * From main menu select customization 
> > * Verify customization is loaded as expected 
> > * Verify clicking the left arrow changes the skin being displayed
> > * Verify clicking the right arrow changes the skin being displayed
> > * Verify the BirdCoin total is being displayed
> > * Verify select skins button shows up for owned skins and can be clicked 
> > * Verify purchase skin button shows up for skins that are not owned and can be clicked 
	
> **Verify Skin Purchasing**
> > * From the main menu select customization 
> > * Use arrows to display a skin not owned with a cost greater than the BirdCoin amount you have
> > * Verify the skin cannot be purchased and the error message is displayed 
> > * Use arrows to display a skin not owned with a cost less than the BirdCoin amount you have
> > * Verify the skin can be purchased and the “purchase” button is replaced with a “select skin” button

> **Verify Skin Selection**
> > * From the main menu select customization 
> > * Select a different skin 
> > * Go back to the main menu and select single player 
> > * Select a map to play 
> > * Verify the bird loaded in is the chosen skin
> > * Go back to the main menu and select a different skin 
> > * Go back to the main menu and select single player 
> > * Select a map to play 
> > * Verify the bird loaded in is the chosen skin

> **Verify Earning BirdCoin**
> > * From the main menu select customization 
> > * Make note of the birdcoin amount 
> > * Go back to the main menu and select single player 
> > * Select a map to play 
> > * Complete the level
> > * Take note of the birdcoin amount earned from the race
> > * Go back to the main menu and select customization
> > * Verify the birdcoin amount total is correct (old value + earned amount)


## Test Options Functionality 
> **Verify Navigation**
> > * Verify main menu is loaded as expected 
> > * From main menu select options 
> > * Verify options is loaded as expected 

> **Verify Volume Control**
> > * From main menu select options 
> > * In options lower the volume bar 
> > * Press buttons to verify the sound is quieter  
> > * Go back to the main menu and select single player
> > * Choose a map 
> > * Verify the game sounds are lower
> > * Go back to the main menu and select options 
> > * In options raise the volume bar 
> > * Press buttons to verify the sound is louder 
> > * Go back to the main menu and select single player
> > * Choose a map 
> > * Verify the game sounds are louder

