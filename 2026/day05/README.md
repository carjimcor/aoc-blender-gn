# Day 5: Rhythmic Factory

https://adventofcode.com/2026/day/5

**Part 1:** a display starts at 0 and each button changes its number in one way: append a digit, multiply, divide, replace a digit by another, write it in octal or delete the last digit; add up every different number that can be shown with at most three presses.

**Part 2:** with any number of presses, and with a button doing nothing when its result would have more than four digits, add up every different number that can be shown.

There is no visualization for this day, only an idea for one below. Part 1 makes one point per sequence of three presses and reads the buttons of each sequence from the digits of its index. Part 2 keeps one point per number reached and grows that set round by round until it stops changing.

<p align="center">
  <img src="media/visualization-idea.webp" alt="Visualization idea: a 100 by 100 grid with one cell per number from 0 to 9999; cells light up in the round their number is first reached, with a counter of numbers and presses above" width="480"><br>
  <em>Visualization idea, not built: made-up buttons, animated outside Blender</em>
</p>

## Notes

- The "Puzzle Input" node holds made-up buttons, not an input. Paste your own input over it.
- The answers are in the Viewer: part 1 above, part 2 below.
- Part 2 runs a fixed number of rounds, the "High Enough Number" node in P2 (30). The made-up buttons need 12. If one more round changes the answer, raise it.
- Append expects a one-digit number on the button.

## Solution

### Day 05

The main tree parses the buttons with Parse Input, solves each part in its own group and shows both answers in the Viewer.

![Day 05 main tree](media/main-tree.png)

### Parse Input

Parse Input removes the brackets, splits the text at the spaces and makes one point per button. A For Each Element zone runs Parse Button on each one and stores the result on its point as `button_idx`, `left` and `right`.

![Parse Input group](media/parse-input.png)

### Parse Button

Parse Button gives the kind of a button as a number: 0 for append, 1 for `*`, 2 for `/`, 3 for `->`, 4 for `oct` and 5 for `bksp`. Each frame tests one kind and gives its number or 0, and the results are added. It also gives the number of the button (Left) and, for `->`, the digit that replaces it (Right).

![Parse Button group](media/parse-button.png)

### Push Button

Push Button gives the value of each point after pressing one button. It reads the kind and the numbers of the button with Sample Index, computes the result of every kind and picks one with an Index Switch. Replace and octal go through text: the value becomes a string, in base 8 for octal, and is read back as a number.

![Push Button group](media/push-button.png)

### P1

P1 makes one point per sequence of three presses. With N buttons there are N + 1 choices per press, the extra one being no press, so shorter sequences are included. The index of a point, written in base N + 1, has one digit per press: iteration i of the Repeat zone takes digit i and presses that button on every point at once. Remove Repeated keeps one point per value, and their sum is the answer.

![P1 group](media/p1.png)

### P2

P2 keeps one point per number reached, starting with 0. Each iteration of the Repeat zone copies every point once per button, presses that button on the copy, keeps the old value when the result is above 9999 and joins the copies with the points it had. Remove repeated then keeps one point per value, so there are never more than 10000. The sum of the last set is the answer.

![P2 group](media/p2.png)

## Visualization idea

An idea for an animation, drawn with Python and made-up buttons (made with AI, not in Blender). The grid has one cell per number from 0 to 9999, 100 per row. A cell lights up in the round its number is first reached, yellow at first and then green, and the cells that stay dark are numbers the buttons can never show. The counters give the numbers reached so far and the presses used.

<p align="center">
  <img src="media/visualization-idea.webp" alt="Visualization idea: the grid of numbers filling up over twelve rounds of presses" width="480"><br>
  <em>Made-up buttons, animated outside Blender</em>
</p>
