# tetris_v1

## Overview

This is a feature-rich Tetris game implemented in vanilla JavaScript, offering a variety of exciting enhancements and gameplay modes.

## Features

- **Recursive Gravity**: When a part of a falling brick dissappears once a line is made, the remaining part keeps falling.
- **Modifiers**:
    - **Fire**: A fire brick burns bricks around after falling. It can't burn steel bricks.
    - **Steel**: A steel brick pushes bricks below. It can't push other steel bricks.
    - **Ice**: An ice brick can't be rotated.
    - **Glue**: A glue brick sticks to bricks around except steel, glue and ice ones.
- **Multipliers**: The product of all multipliers in a line is added to your score.
- **Game Modes**:
    - **Classic**: 4 pixel bricks without modifiers and multipliers
    - **Modified**: 4 pixel bricks with modifiers and multipliers
    - **Extended**: 1-5 pixel bricks without modifiers and multipliers
    - **Extreme**: 1-5 pixel bricks with modifiers and multipliers
    - **Custom**: Custom bricks can be created in the editor, where you can toggle certain modifiers and use predefined brick sets.
- **Ghost Brick**: Visualize where your current brick will land, helping you make strategic decisions.
- **Animated Game Instructions**: Learn how to play with engaging animated tutorial.

## Mobile Compatibility

App is designed to be fully responsive, allowing you to enjoy the game on your mobile device.
