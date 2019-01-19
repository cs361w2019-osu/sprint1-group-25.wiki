### User Story:

As a player, I want to place a minesweeper on the board in such a way where they don't overlap or hang off the edge of the board, so that I can select where they are deployed on the game board.

Conversation
- It will be clear where the ships are being placed
- The game won't let players place ships incorrectly (overlapping or over the edge)
- Only the correct number of ships can be placed

Confirmation
- Player clicks ship type button
- Player can choose to place horizontally or vertically using the checkbox
- Player highlights desired spot and gets feedback on whether or not the placement is valid

### User Story:

As a player, I want to select board squares to attack, so that I can hit my enemy's ships.

Conversation
- It will be clear where the attack is being placed
- The game won't let players attack in the same spot twice
- There will be clear feedback on the result of the attack

Confirmation
- Player clicks square on board
   - If the spot has already been attacked feedback is given
   - If the spot is clear then feedback for a miss is given
   - If the spot is a ship then feedback for a hit or sink is given

### User Story:

As a player, I want to know if my attack was a hit or a miss, so that I can adjust my strategy accordingly.

Conversation
- It will be clear what the colors of squares mean
- 

Confirmation
- Player clicks square on board
   - If the spot has already been attacked feedback is given
   - If the spot is clear then the square turns blue
   - If the spot is a ship then the square turns orange, if sunk it turns red

### User Story 4:

As a player, I want to be able to sink my enemy's ships when I hit all of the ship's squares, so that I might win the game.

Conversation
- Ships will sink when completely hit
- Appropriate feedback is given

Confirmation
- Player clicks square on board
- If its a hit
    - If the ship has more squares that aren't hit the space turns orange
    - If the ship has no more untouched squares then all of its spaces turn red

### User Story 5:

As a player, I want to be able to play against my computer, and it needs to be able to perform the actions I can perform, so that I might have some form of challenge.

Conversation
- The computer can place its ships wherever it is valid to do so (i.e. randomly).
- The computer can select squares as targets (randomly).

Confirmation
- Computer selects a square
- If its a hit
    - If the ship has more squares that aren't hit the space turns orange
    - If the ship has no more untouched squares then all of its spaces turn red