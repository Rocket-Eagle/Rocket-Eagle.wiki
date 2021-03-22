# Feb 27
* Going to be using Mirror for Multiplayer Networking
* Mirror works with ‘host servers’: https://mirror-networking.gitbook.io/docs/general 

* Multiplayer Menu needs:
> * Are we going to have user accounts or room ID’s?
> * Can a player request to be a host? Among Us style where last to leave/first player in the lobby is host
> * Have the level selection screen
> * Does the level get selected and then you go to a lobby, 
> * Or, do you get put into a lobby that the host selected

* Customization menu needs:
> * Need to display the BirdCoin
> * Animation and sound for purchases?
> * Need to be able to slide through the skins
> * Differentiate between purchased and not purchased
> * Display the cost of the skin
> * Need to purchase a skin
> * Test to see that the money went down
> * That the purchase persists

* Map making
> * Have a way that the player gravity can be tied to the map data so that different maps can have different gravities and can be easily changed.

* Making items
> * Make an item class?
> * Making a crate to drop items

* Player levels
> * Make a level class?
> * Having an abstract class that contains gravity and lap count

* Adding BirdCoin
> * Create an algorithm that takes the time and place a person finished in to give them X amount of BirdCoin.
> * Figure out how to store it,
> * Locally in a binary file?

* Making Skins to be purchased

* Adding sound effects
* Effects to the bird
* Background music

* Adding Tests
> * Please do as you are working on things that need tests
> * Adding things to the ‘Manual Tests Document’ as necessary




* John: Continue working on menu system. This includes doing the multiplayer and customization menus
* David: multiplayer 
* Britt: multiplayer 
* Kory: additional maps 



# March 4
* Discussed multiplayer and birdcoin (local data vs account) 
* Decided to keep data local like birdcoin and a user name
* Have multiplayer game be hosted by individual who starts the lobby 
* Discussed idea for maps like having pipes be related to the map (jellyfish for underwater level) 
* Check up on everyone’s progress and see if there are any issues 
* Plan tentative meeting if needed so Saturday March 13th


# March 13
* Discussing what we are going to do for the presentation
* Could do a crash course on Unity
* Could go over the multiplay aspect of the game (unclear if we have enough content)

# March 15
* Finishing up basic presentation for tomorrow
* Planned to meet tomorrow for 9:30am to go over the presentation ‘live’ one more time
* Going over the Sprint 3 requirements and what else needs to be finished
* Planned a meeting for Monday 22 11:30am

# March 22
* Merging all the branches to see what works well together and what doesn’t
* Found bug(s) with the Birdcoin currency not working properly, David and John debugged and fixed this during the meeting
* Kory is currently finishing up the maps
* Britt worked on documentation/acceptance testing
* Planning out the rest of the week
> * We are not going to add anymore features to the game, we are going to focus on getting what we have working and getting the tests finished
* Write acceptance tests for user stories 
> * Go through tests and make sure the acceptance tests pass for finished user stories
