Welcome to the LearnWords2 Developer notes wiki!

## LWdb API notes


### LWdb.put(aWord)

What happens in the following scenario?

```
var db = new LWdb("LW");
var newWord = { "word": "melon", "translate": "die Melone" };
db.put(newWord);
db.put(newWord);
```