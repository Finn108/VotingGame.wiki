An upgrade is one time purchasable item that changes the game somehow. An upgrade receives the Game object, the div to which it will be placed and an object with some basic details. One of the details the Upgrade receives is a function that gets the Game object and manipulates it somehow.<br>
For example:
```js
var myUpg = new Upgrade(game, $("#upgrades"), {
  id: "ClickPlus1",
  name: "שדרוג קליק",
  price: 10,
  description: "כל קליק שווה פי 2",
  func: function(game) {
    game.votesClickValue ++;
  }
});
```
Will create an upgrade that when bought, increases the value of a single mouse click by one.

### Methods
#### buy ()
Buys the given updater and changes the game according to it's input function.

#### display ()
Animation function that displays this upgrade

#### wasDisplayed ()
Returns false/true whether this upgrade was already seen. This might become useful if we add upgrade dependencies.