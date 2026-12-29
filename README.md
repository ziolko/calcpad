# Calc Pad

A calculator notepad: write one calculation per line and see its result right after it, live as you type. Name your values, declare functions, work with vectors, matrices and tensors, and draw 2D and 3D charts, all in one sheet.

![Calc Pad: values, a vector, a function, matrices and a chart](screenshots/sheet.png)

## Requirements

Calc Pad is a tool for **[YOLO!](https://github.com/ziolko/yolo)** and is written in its language. It needs YOLO! to run: it is not a standalone program.

## Adding it to YOLO!

YOLO! adds tools straight from a Git repository:

1. Install and start YOLO! from https://github.com/ziolko/yolo.
2. Click **New tool** in the list of tools.
3. Under **Add a tool from Git**, paste the address of this repository and click **Fetch**.
4. Look over the files YOLO! shows you, then click **Add**.

Calc Pad then appears in your list of tools. Your sheet is saved in the tool's own storage and comes back the next time you open it.

## What you can write

| Write | What it does |
| --- | --- |
| `2 * (3 + 4)`, `2^10`, `7 mod 3` | arithmetic, power, remainder |
| `1200 * 23%` | percent: `23%` is `0.23` |
| `price = 120` | a named constant for the lines below |
| `gross(x) = x * 1.23` | your own function |
| `$`, `$3`, `sum` | the last result, the result of line 3, the sum since the last blank line |
| `[1, 2, 3]`, `[1, 2; 3, 4]` | a vector, a matrix (`;` ends a row) |
| `A @ B`, `m'`, `m[0, 1]`, `m[:, 0]` | matrix product, transpose, indexing from 0 |
| `det`, `inv`, `solve(A, b)`, `rank`, `eye`, `zeros`, `reshape`, … | linear algebra and tensors |
| `round(x, 2)`, `sqrt`, `sin`, `log`, … | functions on every element |
| `plot(x^2, x = -2..2)` | a curve; several at once with `plot([sin(t), cos(t)], t = 0..tau)` |
| `plot(xs, ys)`, `scatter(xs, ys)` | charts from data |
| `plot3(sin(x) * cos(y), x = -3..3, y = -3..3)` | a 3D surface: drag it to turn |
| `# a comment` | ignored to the end of the line |

`+ - * / ^` work element by element, so a function written for numbers also works on a whole vector.

Names may use letters of any alphabet (`kąt`, `α`, `Δx`). Constants and your functions are coloured wherever they are written.

## Editing

- **Enter** splits the line at the caret. Pasting several lines spreads them over lines.
- **Cmd+A** twice selects all lines, and the selection can span lines as in a browser.
- **Cmd+Z** / **Cmd+Shift+Z** undo and redo.
- **Backspace** at the start of a line joins it to the line above.
- Hover over a chart to read its values.

## Help and examples

The **Help & examples** button opens a panel with the syntax, the keys and ready examples: a ski trip, painting a room, saving up, a restaurant bill, fitting a line, a rotation in space and ripples in 3D. Each example can be added after your lines or replace the sheet. A blue snippet in the panel adds itself to your sheet when clicked.

![The help panel beside the sheet](screenshots/help.png)

## Files

| File | What it holds |
| --- | --- |
| `main.yolo` | the editor: lines, events, undo, saving |
| `calc.yolo` | the language: tokens, parser, functions, charts' arguments, colours of the text |
| `tensor.yolo` | tensors: broadcasting, matrix product, indexing, linear algebra |
| `number.yolo` | how numbers are shown |
| `display.yolo` | how results are shown: plaques, matrix grids |
| `chart.yolo`, `plotview.yolo` | charts: the data, and drawing 2D (canvas) and 3D (SVG) |
| `help.yolo` | the help panel and the examples |

To check the code without running it, use `build/jit/jit check main.yolo` from the tool's folder, with `build/jit/jit` from the YOLO! repository.
