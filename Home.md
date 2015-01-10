# Voting Game
This is an awesome new Cookie Clicker type game created by Finn108 and
nice-shot. Your objective is to **win the Election!**<br>
Which election? ALL OF THEM!<br>
Collect Votes by clicking on the voting note. Some more efficient ways to get
votes will come along as you play.

## The Main Objects
So if you've come here you probably don't need an explanation on how to play
the game but how to create it. For this, let me explain what the main game
elements are:

### [[The Game Object]]
### [[VotesCounter]]
### [[Generator]]
### [[Upgrade]]

## Defining Generators
Generator definitions are written in the *generators_details.js* file. It creates a global variable: ```generatorsDetails``` that the Game object reads and creates the generator objects from.

## Defining Upgrades
Upgrade definitions will be in the *upgrades_details.js* file. It creates a global variable: ```upgradesDetails``` that the Game object reads from.

## Events
The game uses javascript's and specifically jQuery's events for certain game events. We currently support two main events the game objects trigger:
* VotesCounter -> votesChanged: This event is triggered whenever the votes changed. It doesn't care how  the votes were changed (user click, generator was bought, a game *tick* has passed and the VPS wasn't on zero).
* Generator -> buy: This event is triggered when a generator is bought.

To these two events we attach triggers with the following variables:
### VoteEvents
These events are triggered when the game reaches or passes a certain votes number. The event is written as an object that has the ```vote``` property to tell when to run it and the ```func``` property to say what that event will do. For example:
```js
var voteEvents = [
  { vote: 23,
    func: function (game) {
      var cookieGen = game.getGenById("Cookie");
      cookieGen.peekIn();
  }
]
```

### genBuyEvents
These events are triggered when a certain generator was bought a certain number of times. This can be used to show special upgrades that are related to certain generators.

```js
var genBuyEvents = {
  Cookie: {
    60: function (game) {
      var wantedUpgrade = game.getUpgById("SuperCookie");
      wantedUpgrade.display(); // Show the SuperCookie upgrade
    }
  }
}
```

## Levels

The game supports a basic level system. Currently the difference between each level is just its title as seen in the middle of the screen but we will add more level specific content in the future.

The level details are written in the *levels_details.js* file. It creates a global varriable: ```levelsDetails``` that the Game object uses to change the level. The level details are in the following format:
```js
{
  title: "ראשות וועד הבית",
  targetDesc: "170 דיירים בבניין שלך"
}
```
Where ``title`` is the name of the level (will be preceded by "במרוץ ל"), and ``targetDesc`` is the text that will appear below the title and will indicate how much votes do you need to complete the current level.

Additionally, to actually change the level we use the ``voteEvents`` list. We need to add the ``game.goUpLevel()`` method for the specific vote number we're looking for. So it ends up looking like this:
```js
var voteEvents = [
  {
    vote: 170,
    func: function (game) {
      game.goUpLevel();
    }
  }
]
```