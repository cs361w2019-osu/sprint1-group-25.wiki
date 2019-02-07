# Design Quality Components

## Learnability

The simple minimalist layout contributes to the ease of learning our interface. When users first encounter the game, they are presented a list of ships and a message to place them on the grid. When the user is finished placing ships they can reset their choices or continue to the regular interface. The colors of the reset and attack buttons are intuitive for American users, green meaning continue, and red indicating a stop or reset instruction.

## Efficiency

While using the regular interface, the player clicks directly on the square they intend to attack. A popup message will alert the player if they clicked an invalid position or if they won the game. The error message continue button is placed in the center of the screen, reducing the distance a user must move their mouse.

## Memorability

If a player decides to play the game again, the layout of the blank interface reminds the user they are beginning the game. The simplistic regular interface shows the player what they need to know without extraneous details and the color of the boards make it clear which board the player is operating on.

## Errors

### Blank Design
* A user might attempt to start the game while not having placed all of the ships: the "Start" button will appear gray until the user fulfills the board requirements.
* A user might attempt to place ships over the edge of the board: an error message will be displayed in a pop-up describing the invalid action.

### Regular Design
* A user might attempt to click on their own board: an error message will be displayed in a pop-up describing the invalid action.
* A user might attempt to click on a square which has already been clicked: an error message will be displayed in a pop-up describing the invalid action upon a click.

### Error Design
No error conditions exist for this design, it simply displays the error messages in a pop-up.

## Satisfaction

As we are using very basic colors and grids for our design, the user satisfaction will not be as high as for game with intricate shapes and icons. However, the simplistic and intuitive interface provides adequate satisfaction for users.