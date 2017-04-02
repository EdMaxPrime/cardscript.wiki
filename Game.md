# About #

The **Game** object represents your portal to, well, the game. Most of the inner workings are hidden from you, but the important stuff is exposed. You will most likely only need one of these, but it is possible to create more than one game per page. NOTE: this does not modify the html document in any way; this is purely javascript.

# Instantiation #

    var my_game = new cards.Game();

# Constructor #

    function Game(opts)

The optional argument should be an object with some of the following properties:
- **order** _Object_ contains the ordering for card ranks, used in comparisons and sorting. Each property should be the one-letter symbol of a rank, and the value should be a number.  
default: `{a: 1, 2: 2, 3: 3, 4: 4, 5: 5, 6: 6, 7: 7, 8: 8, 9: 9, t: 10, j: 11, q: 12, k: 13}`