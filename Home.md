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

See also #36
Because newWord does not have an _id field an _id field is assigned two times in the put method.


At the moment we only have as main use case

````
"use strict";
var LW = function(){

    var db = new LWdb('learnWords');

    db.loadWords(....)

    var box = new LWBoxOfQuestions(db);

    return box
}();
````

So storing the same word without an _id field twice will not happen.
 

