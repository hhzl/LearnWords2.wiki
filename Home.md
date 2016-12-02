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

As of 2nd Dec 2016 this will result in the same word stored twice.
Because newWord does not have an _id field an _id field is assigned two times in the put method.