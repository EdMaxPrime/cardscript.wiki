After the Game, a Pile is the next largest organizational unit. A Pile is a data structure that holds cards. Since you can not interact with cards directly, the Pile class provides many useful methods to get/set cards.

# Creation #
````javascript
    var app = new cards.Game();
    var pile = app.createPile([]);
````
### Constructor
There is no constructor for a Pile. Instead, you create it using the `createPile` method of a `Game` object. It takes two parameters; both are optional. The first parameter is an array of strings, where each string is a representation of a card. This is usually its rank followed by its suit. See the wiki page on <u>Representations</u> for more info.

By default, the pile will be empty. You fill it with cards by putting things in the array as the first argument.

The second argument is the name of the pile. This is used for events, so that an event listener may know that this is the pile it is waiting for.

### Other
The `Game` object also has a convenience method named `createDeck52` which makes a pile of 52 cards, of the standard four suits and thirteen ranks.

# Methods
NOTE: all methods are chainable unless otherwise stated.    
NOTE: Indices (plural of index) refers to a valid index. A valid index is an integer from 0 to `pile.size()` (exclusive at the end), or a negative integer from -1 to `-pile.size()`. If it is negative, the index will wrap around as if the size of the pile were added to it to create a positive index. For example, -1 refers to the last element, -2 refers to the second-to-last element, and so on.
+ `add(arrayOfCards, where)` - adds the cards starting at the index where. 
+ `count()` - returns the number of cards selected
+ `find(card)` - returns the index of the first occurrence of this card in this pile, or -1 if it is not found. Expects either a string representation of a card or a `Card` object.
+ `forall(function, thisValue)`
+ `foreach(function, thisValue)`
+ `isEmpty()`
+ `moveTo(destination, method)`
+ `peekSelected()`
+ `randomIndex()`
+ `remove()`
+ `reverse()`
+ `select(selector)`
+ `size()`
+ `stringSelected()`
+ `stringify()`
+ `swap(index1, index2)`
+ `tag(tags)`
+ `view()`