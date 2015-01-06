The VotesCounter is in charge of holding the current number of votes and the
current votes per second (VPS). It is also responsible to update the display
according the the vote's current status. This object has a lot of important
methods for effecting the game status and it is part of the main game object:

```js
var game = new Game();
game.reset();

game.votesCounter.getVotes(); // will output 0
game.votesCounter.updateVotes(5);
game.votesCounter.getVotes(); // 5
```

#### Methods

##### updateVotes (frameRate)
This method is supposed to run in every *tick* of the game to and update the
votes number occurding to the current VPS.

##### addVotes (numOfVotes)
Add the given number of votes to the counter

##### removeVotes (numOfVotes)
Removes a bunch of votes from the counter. This will work the same as passing a
negetive value to ```addVotes```

##### getVotes ()
Return the current number of votes in the counter

##### addVotesPerSecond (numOfVPS)
Like the name says

##### removeVotesPerSecond (numOfVPS)
Removes the current votes per second. Usefull for buying new generators cause
this allows to remove all traces of the previous generator level VPS and add
the new data without fear of overlapping.

##### getVotesPerSecond ()
You can probably guess.

##### revealCounter ()
An animation method that triggers the fade-in of the counter.

##### revealVPS ()
An animation method that triggers the fade-in of the votes per second display.
