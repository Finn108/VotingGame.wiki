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
