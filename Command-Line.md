## [Home](https://github.com/ihave13digits/Bitmapper/wiki/Home)

> The Command Line is a way for the player to interact with the game in a more controlled manner.

## Commands

### teleport int(x) int(y)
> Moves the player to coordinates.

### warp int(x) int(y)
> Adds the coordinate values to the player's position.

### swap int(index) int(index)
> Swaps the indicated tiles.

### int int(index) int(value)
> Creates a whole number for later use (not implemented).

### float int(index) float(value)
> Creates a floating point number for later use (not implemented).

### get

* bp
* BP
* hp
* HP
* jp
* JP
* mp
* MP
* reach
* time
* tick
* mouse
* weather
* index
* type string(tile)
* int int(index 1-7)
* float int(index 1-7)

### set

* bp int(value)
* BP int(value)
* hp int(value)
* HP int(value)
* jp int(value)
* JP int(value)
* mp int(value)
* MP int(value)
* reach int(value)
* season string(season)
* weather float(value 0.0-1.0)
* time float(value 0.0-1.0)
* tick int(value 1-60)
* day int(value 0-360)
* year int(value)

### collision

* gas
* fume
* fluid
* gel
* grain

### toggle

* creative
* grid
* mouse