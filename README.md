# Tetris V1

## Overview

![showcase](examples/showcase.gif)

> [!NOTE]
> This project is hosted on <https://markan.codeberg.page/tetris_v1>.

**Tetris V1** is a feature-rich `Tetris` game written in `JavaScript`, offering
a variety of exciting enhancements and gameplay modes.

### Features

- **Animated Game Instructions**
- **Ghost Brick**
- **Recursive Gravity**: When a part of a falling brick disappears once a line is made, the remaining part keeps falling.
- **Modifiers**:
  - **Fire**: A firebrick burns bricks around after falling. It can't burn steel bricks.
  - **Steel**: A steel brick pushes bricks below. It can't push other steel bricks.
  - **Ice**: An ice brick can't be rotated.
  - **Glue**: A glue brick sticks to bricks around except steel, glue and ice ones.
- **Multipliers**: The product of all multipliers in a line is added to your score.
- **Brick editor**: You can select predefined brick sets, create your own ones, enable/disable certain modifiers and toggle multipliers.
- **Game Modes**:
  - **Classic**: `4` pixel bricks `without` modifiers and multipliers
  - **Modified**: `4` pixel bricks `with` modifiers and multipliers
  - **Extended**: `1-5` pixel bricks `without` modifiers and multipliers
  - **Extreme**: `1-5` pixel bricks `with` modifiers and multipliers
  - **Custom**: `custom` bricks `with` modifiers and multipliers
  - **Secret**: ???
- **Saving Best Scores**
- **Mobile Compatibility**
- **Music & Sounds**
- **Bonus display**
- **Auto-pause**

## Running

Just open the [index.html](index.html).

## License

This project is licensed under the `MIT` License. See the [LICENSE](LICENSE)
file for details.
