# How to Set It Up
Have a `<DIV>` element in the HTML document and the jQuery javascript library included, like so:

    <html>
      <body>
        <div id="table"></div>
        <script type="text/javascript" src="path/to/jQuery" />
        <script type="text/javascript" src="cardscript.js" />
      </body>
    </html>

And then in your script, make a card game like so:

    var myGame = new cards.Game();
    $("#table").cardgame(myGame, {});

The first parameter of the `cardgame` function is an instance of the card Game object. The second parameter should contain settings for the game, which are described in the next section. The jQuery plugin comes with the cardscript library, so all you have to do is include jQuery and call `cardgame` on an element that you would like to use as a table.

# Incomplete