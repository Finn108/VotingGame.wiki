This is the big one. This object is in charge of setting up and starting the
game. It is also connected to all the other game elements around.

#### Methods
To start the game there are two main methods at work:

##### reset (skipIntro, startingPoints)
This method is used to place all the different upgrades, event listeners and
other elements on the page and on the game element itself. It can recieve
several arguments:

1. ```skipIntro``` (true/false): Skips the add your party's initial and name
   part from the start of the game and enters a default value.
2. ```startingPoints``` (number): Adds the current number of points the user
   has.

##### start ()
Once the game was reset we can start it with this command. What this command
does is start the interval where each game *tick* happens. It's mainly
necessary to allow adding votes to the total votes counter according to the
current votes per second (VPS).

Here's an example of initializing the game with 60 points:
```js
var game = new Game();
game.reset(true, 60);
game.start();
```

#### Additional Methods
Some other usefull methods the game has include:
##### getGenById (generatorId)
Receives a string with the id of a given generator and returns the generator
object.<br>
For example:
```js
var voterGen = game.getGenById("Voter");
voterGen.reveal(); // Shows the generator on the screen
```

##### getUpgById (upgradeId)
Like getGenById but returns an upgrade object instead.

##### goUpLevel()
Changes the current level to the next one. This method should be called from a voting event that reaches the current level.