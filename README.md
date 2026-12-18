# 💡 Lights Out | Excel VBA

A Microsoft Excel implementation of the classic **Lights Out**
puzzle game, developed using Visual Basic for Applications (VBA).

The objective is simple — turn off all 25 lights on a 5×5 grid.
Solving the puzzle, however, is a little more challenging!

## 🎮 Game Rules

- The game consists of a 5×5 grid of lights.
- Each light can be either ON or OFF.
- Clicking a light toggles its current state and the state of
  each horizontally and vertically adjacent light.
- Diagonally adjacent lights are unaffected.
- The game is won when all 25 lights are turned off.

| Light Position | Lights Affected |
|----------------|:---------------:|
| Corner         | 3               |
| Edge           | 4               |
| Interior       | 5               |

## 💡 Example

Clicking the center light toggles the five lights shown below.

⬛⬛⬛⬛⬛<br>
⬛⬛🟨⬛⬛<br>
⬛🟨🟨🟨⬛<br>
⬛⬛🟨⬛⬛<br>
⬛⬛⬛⬛⬛

🟨 Affected lights  
⬛ Unaffected lights

## 📋 Requirements

- Microsoft Excel desktop application
- VBA macro support
- Macros enabled for the trusted workbook

> [!NOTE]
> Excel for the web does not support running VBA macros.

## 🚀 Getting Started

1. Download the macro-enabled Excel workbook (`.xlsm`).
2. Open the workbook in Microsoft Excel.
3. Enable macros if you trust the workbook and its source.
4. Start playing!

## 🧠 Strategy Tips

- Clicking the same light twice cancels both moves.
- The order in which lights are clicked does not affect
  the final result.
- Try working from the top row down.
- Click directly below an illuminated light to turn it off.
- Remember that sometimes you must turn lights ON
  to turn others OFF.

## 🛠️ Technologies Used

- Microsoft Excel
- Visual Basic for Applications (VBA)

## 👨‍💻 Viewing the Source Code

The VBA source code is embedded within the Excel workbook.

To view the source code on Windows:

1. Open the workbook in Microsoft Excel.
2. Press `Alt + F11` to open the Visual Basic Editor.
3. Press `Ctrl + R` to display the Project Explorer.
4. Expand the workbook's VBA project.
5. Explore the worksheets, modules, and other VBA components.

## 📸 Screenshot

<!-- Uncomment the following line after adding a screenshot. -->

<!-- ![Lights Out Game](images/lights-out.png) -->

## 👤 Author

**Greg Roy Bean**

## 📄 License

This project is licensed under the MIT License - see the LICENSE.md file for details.

---

**Can you turn out all the lights?**
