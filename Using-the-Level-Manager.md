The LevelManager can be easily edited to change the position of or add/remove levels. As well as changing the different gestures for each level.

To add a new Level. Just press the + button at the end of the list of Levels.
Existing levels can be moved with the corresponding buttons on their right as well as removed with the X button.

Each level has a number of values:

**Starting Level**: this is the level the game will begin at. If multiple levels have this checked, the lowest number level will be selected as the starting level.

**Postive, Neutral, & Negative Gestures**:
* Positive and Negative gestures push the level towards the promotion and demotion requirements (set at the bottom of the level). They both increment/decrement a value which if it reaches either extreme causes the level to move up or down.
* Neutral gestures have no impact on the progression, but will trigger minor effects within the level

**Promotion & Demotion Requirements**: as mentioned above. These are the upper and lower limits for advancing a level. If an internal incrementer reaches either of these values (demotion is flipped to negative internally. _Yes, this is silly and I'll fix it when I get a chance) then the level moves down the list (if you reached promotion_) or up the list (if you reached demotion). (_This inversion is perhaps another thing to fix. I left it this way because of the default way things are order in the editor_).

Editing gestures:
* Gestures can be added and removed with + and X buttons as with levels.
* Select any gesture from the drop down to add it to the particular group
* The Limit value of the gesture is the maximum number of times this gesture can be preformed during the level
