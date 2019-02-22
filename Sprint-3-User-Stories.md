## User Story 1:

As a user, I want to press a button, so that I can trigger the game's sonar feature.

### Conversation
- It will be clear when the user is in Sonar mode.
- The sonar mode should NOT be enabled by default.

### Confirmation
- An indicator will show whether the user is attempting to place a sonar beacon.
- The sonar indicator will be cleared once a map position has been selected.

## User Story 2:

As a user, I want minesweepers to have captain's quarters, so that they may be sunk with one hit.

### Conversation
- The location of the captain's quarters should be randomly generated out of the two occupied squares
- When the captain's quarters are hit, the ship should sink immediately

### Confirmation
- The minesweeper shows up as sunk when the captain's quarters are hit.

## User Story 3:

As a user, I want destroyers to have captain's quarters, so that they may be sunk with two hits.

### Conversation
- The location of the captain's quarters should be the middle of the three occupied squares.
- When the captain's quarters are hit, a miss should be indicated on the first hit.

### Confirmation

### User Story 4:

As a user, I want battleships to have captain's quarters, so that they may be sunk with two hits.

### Conversation
- The location of the captain's quarters should be randomly generated from the middle two of all four occupied squares.
- When the captain's quarters are hit, a miss should be indicated on the first hit.

### Confirmation
- The location of the captain's quarters should be square 1 for minesweeper, square 2 for destroyer, and square 3 for battleship.
- When the captain's quarters are hit, a miss should be indicated on the first hit.