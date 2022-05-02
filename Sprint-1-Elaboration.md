### Sprint Backlog

| Label | User Story |
| ----- | ----- |
| See Puzzle | Allow the user to choose a specific level and view the puzzle associated with it. |
| Solve Puzzle | Allow the user to take a scrambled video puzzle and solve it. Once solved a win screen should appear to take you to the next level, or home. The database should save this information that you've won this level. |

### Use Case Model
![image](https://user-images.githubusercontent.com/24445055/165151154-91e1c50d-8573-481d-b3b1-1a50beb8fd09.png)

### Actor Details
| Actor | Description |
| ----- | ----- |
| Player | The person who is able to see the various video puzzles and solve them |

## Requirement Analysis



### See Puzzle
![See Puzzle](https://cdn.discordapp.com/attachments/946130542846410755/970729619269517372/unknown.png)

### Solve Puzzle
![Solve Puzzle diagram](https://media.discordapp.net/attachments/946130542846410755/970515563623354418/unknown.png)

## Design

### Elaboration Class Diagram
![class Diagram image](https://media.discordapp.net/attachments/946130542846410755/968357391118778428/unknown.png)

### Detailed Architecture
![image](https://user-images.githubusercontent.com/24445055/165151270-92cb4849-49a7-420d-9437-0014e35d99bc.png)

## Sprint 1 Acceptance Plan

### Functionality Tested

After completion on Sprint 1, the following should be completed
* A main screen with 2 buttons. One to level select and one to skip to current level.
* The button to level select should lead to a series of levels to choose from.
* The button to current level should lead to either the next level not completed, or the last level if all levels are completed
* The levels should show a shuffled video that the player can shuffle to get a win screen. 
* The user data is saved when a level is completed, and they are given a win screen.
* A exit button to leave the level


### Testing Methodology
A series of players and developers will play the game and attempt to complete all the current levels.
