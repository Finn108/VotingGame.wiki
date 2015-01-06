This object is in charge of creating the different generators. It receives an object with basic details and creates the appropriate generator. For example this input:
```js
myGen = new Generator({
  id: "Voter",
  name: "מצביע",
  votesPerSec: 0.2,
  description: "יצביע בשבילך כל 5 שניות לא משנה מה תעשה. כמו אנשים אחרים שאתה מכיר.",
  price: 13,
  picture: "loneVoter.png",
});
```
Will create this button:

![](https://github.com/Finn108/VotingGame/wiki/img/VoterGeneratorSample.png)

The generator also receives a reference to the game's VotingCounter object and the div element in which the generators should be placed.

### Methods

#### checkAvailability ()
See if the generator can be bought and change the display class accordingly. This method is currently called by the manager every *tick*.

#### updateVotesPerSecond (newVPS)
Changes the current generator's votes per second. If the given value is a number it sets the VPS as that number. If the newVPS is a string, it tries to evaluate it as if creates an expression with the current votes:

```js
myGen.updateVotesPerSecond(3) // Every second this generator will yield 3 votes for each time the generator was bought
myGen.updateVotesPerSecond("-1") // Now it will yield only 2 votes per second for each buy
```

#### getLevel ()
See how many of this generator were bought

### Animation Methods
#### peekIn ()
Shows a bit of the generator image. This method will be called when the user has reached some percent of the initial price for this generator.<br>
For example, if my generator costs 15 than it will peek at around 10 points (if it was set this way in the game configuration).


#### reveal ()
Shows the entire generator button. When the number of current votes is reached this will be triggered.