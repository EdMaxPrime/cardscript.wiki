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
NOTE: some methods work refer to "selected cards." This means that they should be called after `Pile.select()` has been called, and whichever cards are selected will be the target of this method.
+ `add(arrayOfCards, where)` - adds the cards in the given array to this pile starting at the index where.
    * __arrayOfCards__ an array of Card objects, or a single Card object.
    * __where__ a valid index. If it is not valid, will default to the end of the Pile. 
+ `count()` - returns the number of cards selected
    * Returns a nonnegative number
+ `find(card)` - returns the index of the first occurrence of this card in this pile, or -1 if it is not found. Expects either a string representation of a card or a `Card` object.
    * __card__ a string representation of a Card or an actual Card object.
    * Returns a number
+ `forall(function, thisValue)` - loops through each card in this Pile and calls the provided function on it. The callback function will be provided with four parameters: a copy of the card, the current index, a boolean indicating whether this card is selected or not, and a boolean that will only be true when the last card is reached(false for all other cards). Optionally, the thisValue argument will be the value of `this` in the callback function. Otherwise, the Pile will be the value of `this`.
    * __function__ function(card:Card, index:Number, isSelected:Boolean, isLast:Boolean) called on each card.
    * __thisValue__ *optional* an object
+ `foreach(function, thisValue)` - loops through the selected cards in this Pile and calls the provided function on each. The callback function will be provided with three parameters: a copy of the card, the current index, and a boolean that will only be true when the last card is reached(false for all other cards). Optionally, the thisValue argument will be the value of `this` in the callback function. Otherwise, the Pile will be the value of `this`.
    * __function__ function(card:card, index:Number, isLast:Boolean) called on cards in the selection. Order is not guaranteed, meaning index might decrease or increase.
    * __thisValue__ *optional* an object.
+ `isEmpty()` - returns true if this Pile has no cards, false otherwise.
    * Returns: boolean
+ `moveTo(destination, method)` - removes the selected cards from this Pile and adds them to the destination Pile. If destination is not a Pile object, an error will be thrown. The method must be a string with a value of either "start", "end", "before", "after" or "random". The default value is "end". This second parameter indicates how cards will be moved into the destination Pile. Start will put them in the beginning, shifting everything else over. End will put them at the end. Before will try to place the cards before each selected index in the destination Pile(if 0 is selected, the card will be placed at 0) and wrap around if needed. After will try to place the cards after the selected indices in the destination Pile(if 0 is selected, the card will be placed at 1). Random will insert the cards randomly into the destination Pile. All of these will preserve the selection of the destination Pile, meaning destination's originally selected cards will stay selected. The selection of this pile will be deselected as those cards will no longer be in this Pile. USE MOVETO INSTEAD OF A COMBINATION OF REMOVE AND ADD FOR TRANSFERRING CARDS.
    * __destination__ a Pile
    * __method__ a string, default value is "end".
    * Throws an error if destination is missing or is not a Pile.
+ `peekSelected()` - returns an array of the selected indices. Modifying this array will not change which cards are selected. The length of this array will be `count()`
    * Returns an array of numbers.
+ `randomIndex()` - returns a random valid index from 0 to `size()`
    * Returns a number
+ `remove()` - removes selected cards and returns a new Pile object containing those cards. Deselects the previous selection.
    * Returns a new Pile object.
+ `reverse()` - reverses the order of the cards in this Pile. Selections are preserved; reversing the cards does not change which ones are selected. They are tracked.
+ `select(selector)` - possibly the most important method of a Pile object. If given a selector object, this will modify the current selection. See the section on [Selectors](#selectors) for more info. If the selector is a function, it will be passed over all the cards in the Pile and if it returns true then the card will be selected. If selector is `true`, then all the cards will be selected. If selector is a number, it will be treated as an index selector. If no selector is provided, then everything will be deselected. Subsequent calls to select will modify the selection rather than replace it.
    * __selector__: a Selector object, a function(card:Card, index:Number, selected:Boolean), a valid index, `true` or nothing.
+ `size()` - returns the number of cards in this Pile.
    * Returns a number
+ `stringSelected()` - returns a string representing the rank, suit and index of the selected cards in this Pile. Used for debugging.
    * Returns a string
+ `stringify()` - returns a string representing the rank, suit and ID of every card in this Pile. Used for debugging.
    * Returns a string
+ `swap(index1, index2)` - given two valid indices, this will swap the cards at those indices. If either is an invalid index, the operation will fail. If one or both of the cards are selected, they will be tracked through the swap. Selected cards will stay selected after the swap.
    * __index1__ a valid index
    * __index2__ a valid index
+ `tag(tags)` - given an object with key-value pairs, this will apply those tags to every selected card. If given a string, then every selected card will be tagged with this string and the value will be `true`.
    * __tags__ an Object or a String.
+ `view()` - returns an array of copies of the selected cards. Changes made to cards in this array will not be reflected in the cards in this Pile. The array will be of length `count()`.
    * Returns an array of Card objects

# <a name="selectors"></a> Selectors #
Selectors are a critical part of the Pile functionality. Support for selectors is very extensive and robust.

A selector is just an object with some special properties. A selector can have none, some or all of these properties, and most of these properties have default values or support more than one format. Here is a nice table describing each one:

<table>
<tr><th>name</th><th>priority</th><th>type</th><th>description</th></tr>

<tr><td>union</td><td>0</td><td>boolean</td><td>This flag affects the selector object rather than the selection.
 If it is set to true, then the following selectors will *add* to the selection from the pool of unselected cards.
 If it is set to false, then the following selectors will *limit* the selection by removing cards from the selected pool if they do not match this selector object in some way. This is an intersection operation, and so it will never increase the size of the selection. The default value for this is <b>true</b>.</td></tr>

<tr><td>index</td><td>1</td><td>a valid index or an array of valid indices</td><td>Selects cards by index. If an index is invalid, it will be ignored.</td></tr>

<tr><td>range</td><td>1</td><td>An object with from, to and step properties, or an array of those kinds of objects</td><td>This uses python-like syntax to specify many indices at once. By default, this will select the index at *from* and then skip *step* of them until it reaches *to*. Step can be positive or negative, but not zero. From and to must be valid indices. The default value for *from* is 0, the default for *to* is `size()` and the default for *step* is 1. To is exclusive, from is inclusive.</td></tr>

<tr><td>suit</td><td>2</td><td>A suit symbol or an array of those</td><td>...</td></tr>

<tr><td>rank</td><td>2</td><td>A rank symbol or an array of those</td><td>...</td></tr>

<tr><td>property</td><td>3</td><td>A string, either "highest" or "lowest"</td><td>...</td></tr>
</table>

The priority of each of the values above just indicates the order in which those properties are checked. It should not affect the execution of union or intersection operations, but it may influence the order in which cards are added to the selection pool. Note that order is not guaranteed in the selection pool, as a selector merely describes a set. The only thing a selector guarantees is that no card will appear more than once in the selection pool. If a Pile has two cards with the same rank and suit, then those may both appear in the selection pool, but never the same card instance.

Selector objects are not modified during selection operations, so you are able to save them and reuse.