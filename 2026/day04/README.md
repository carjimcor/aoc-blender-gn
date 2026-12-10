# Day 4: Perilous Pier

https://adventofcode.com/2026/day/4

**Part 1:** each line is a barcode of coloured stripes, some of them unreadable; find the shortest list of colours that, repeated, matches every readable stripe of the barcode, and add up those lengths for all lines.

**Part 2:** join all lines into one long barcode and find the length of its shortest list.

There is no visualization for this day, only an idea for one below. A list of a given length works when the stripes it prints with the same instruction never show two different colours. The file tries each length from 1 up and keeps the first that works.
<p align="center">
  <img src="media/visualization-idea.webp" alt="Visualization idea: a barcode with unreadable stripes is folded into rows of 1 to 5 stripes; columns with two colours are outlined in red until every column agrees" width="480"><br>
  <em>Visualization idea, not built: a made-up barcode, animated outside Blender</em>
</p>

## Notes

- The "Puzzle Input" node holds a made-up placeholder, not an input. Paste your own input over it.
- The answers are in the Viewer: part 1 above, part 2 below.

## Solution

### Day 04

The main tree splits the input into lines and makes one point per line. A For Each Element zone runs Get Shortest Sequence on each line and stores the result on its point, and the sum of the points is the answer to part 1. For part 2 the line breaks are removed and the whole text goes through Get Shortest Sequence once.

![Day 04 main tree](media/main-tree.png)

### Get Shortest Sequence

Get Shortest Sequence makes one point per stripe, with its colour as a number (`letter`) and whether it is unreadable (`?`). A Repeat zone tries one length per iteration: stripes are grouped by their index modulo the length, and Field Min & Max gives the lowest and highest colour of each group. Unreadable stripes count as 99 for the lowest and as -1 for the highest, so they never matter. If the lowest is below the highest in any group, two colours clash and the length fails. The first length without a clash is the result.

![Get Shortest Sequence group](media/get-shortest-sequence.png)

## Visualization idea

An idea for an animation, drawn with Python and a made-up barcode (made with AI, not in Blender). The barcode is folded into rows as long as the list being tried, so each column holds the stripes printed by one instruction. A column with two colours is outlined in red. At the first length where every column agrees, the unreadable stripes take the colour of their column.

<p align="center">
  <img src="media/visualization-idea.webp" alt="Visualization idea: the folded barcode at each length, with clashing columns in red and agreeing columns in green" width="480"><br>
  <em>A made-up barcode, animated outside Blender</em>
</p>
