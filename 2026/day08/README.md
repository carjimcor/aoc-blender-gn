# Day 8: Word Pass

https://adventofcode.com/2026/day/8

**Part 1:** a string grows from a seed word: step N takes the N letters that start at position N, reverses them and adds them to the end; the password is a run of letters of that string, given by its start and its length.

**Part 2:** the same password, but its start is 100,000,000,000,000 positions further, far beyond what can be built.

There is no visualization for this day, only an idea for one below. There are two files, one per part. Part 1 builds the string step by step in a Simulation zone. Part 2 never builds it: every letter is a copy of an earlier one, so each position of the password is traced back, hop by hop, to the seed. I would not have solved part 2 without AI: Claude explained the method and also the nodes, since carrying a position in two pieces (High and Low) was the hardest part to understand and to build.

<p align="center">
  <img src="media/visualization-idea.webp" alt="Visualization idea: the string as a staircase of empty cells; each letter of the password hops back from the last row to the seed, and only the cells on its way are filled" width="480"><br>
  <em>Visualization idea, not built: made-up data, animated outside Blender</em>
</p>

## Notes

- `aoc-2026-08-p1.blend` solves part 1 and `aoc-2026-08-p2.blend` solves part 2.
- The "Puzzle Input" node is inside the `Puzzle Input` group of each file. It holds a made-up input, not a real one. Paste your own input over it.
- Part 1 is a simulation: go to frame 1 and play. Each frame runs 30 steps, the value of the Integer node. The made-up input needs 3 frames; the answer is right once it stops changing.
- Part 2 needs no playback.
- The answer is in the Viewer of each file.
- In part 2 the offset is too large for an integer, so `Puzzle Input` gives its exponent instead: the Offset 10^n output, typed on the Group Output (14).

## Solution, part 1

### Day 08

The main tree of `aoc-2026-08-p1.blend` keeps the string in a Simulation zone. Each frame, a Repeat zone runs 30 steps: a step slices N letters from position N (Slice String), reverses them (Reverse String) and joins them to the end (Join Strings). Next Iteration carries the number of steps done from one frame to the next. Once the string reaches the end of the password the zone is skipped, and a last Slice String cuts the password out for the Viewer.

![Day 08 main tree, part 1](media/part-1-main-tree.png)

### Puzzle Input

Puzzle Input splits the input into its three lines and each line into words. It gives the seed, the start of the password minus 1, since Slice String counts from 0, and its length.

![Puzzle Input group, part 1](media/part-1-puzzle-input.png)

## Solution, part 2

### Day 08

The main tree of `aoc-2026-08-p2.blend` builds the password one letter per iteration of a Repeat zone. A position this large does not fit in an integer, so it travels as two pieces: the low one is the start plus the iteration, and the high one is the offset, 10 to the power of Offset 10^n minus Low Digits. Trace To Seed follows that position back to a position inside the seed, Slice String reads that letter of the seed and Join Strings adds it to the password.

![Day 08 main tree, part 2](media/main-tree.png)

### Puzzle Input

The same group as in part 1, with one more output: the exponent of the offset, typed on the Group Output.

![Puzzle Input group, part 2](media/puzzle-input.png)

### Constants

Constants holds the numbers of the method. A position is `High * Cut + Low`: Low Digits (8) is how many digits the low piece holds, Cut is 10 to that power and Half Cut is 10 to half of it, used to multiply piece by piece. Max Hops (12) is how many hops Trace To Seed runs; a position of 15 digits needs 6.

![Constants group](media/constants.png)

### Trace To Seed

Trace To Seed runs Hop in a Repeat zone, Max Hops times. After the first hop the position fits in the low piece alone, so the high piece is 0 from then on. Once the position is inside the seed, the hops left over do not change it.

![Trace To Seed group](media/trace-to-seed.png)

### Hop

Hop moves a position one copy back. It takes away the length of the seed, which leaves the letters added up to that position, and Find Step tells which step added the letter and its place in the block of that step. A block is a mirrored copy of the N letters that start at position N, so the letter came from position `2 * Step - Place`. A position already inside the seed passes through the Switch unchanged.

![Hop group](media/hop.png)

### Find Step

Find Step finds the step that added a letter. The blocks have 1, 2, 3... letters, so the steps before step N added `(N - 1) * N / 2` letters, and N is close to the square root of twice the letters added. That root is a float, not exact for numbers this large, so it is only an estimate: Place In Block gives the place that estimate would mean, and `(Place - 1) / estimate`, rounded down, is how many steps it is off. Place In Block then runs again with the right step.

![Find Step group](media/find-step.png)

### Place In Block

Place In Block takes the letters added before a step (Letters Before Step) away from the letters added, piece by piece. The result is small, so the two differences become one integer: the high one times Cut plus the low one.

![Place In Block group](media/place-in-block.png)

### Letters Before Step

Letters Before Step computes `(Step - 1) * Step / 2` as two pieces, without ever holding the whole product. One of Step and Step - 1 is even, and that one is halved first. Each of the two factors is then split by Half Cut into a high and a low part, the four partial products are computed, and they are put back together as Before High and Before Low.

![Letters Before Step group](media/letters-before-step.png)

## Visualization idea

An idea for an animation, drawn with Python and made-up data (made with AI, not in Blender): the seed `blender` and a password of 12 letters. The string is laid out as a staircase, with the seed at the top and one row per step holding the letters that step added. The password is in the last row. Each of its letters hops back to the cell it was copied from, again and again, until it lands in the seed; then the letter is known, and so is every cell on its way. At the end only 37 of the 217 letters have been read.

<p align="center">
  <img src="media/visualization-idea.webp" alt="Visualization idea: each letter of the password hops back through the staircase to the seed, and most cells stay empty" width="480"><br>
  <em>Made-up data, animated outside Blender</em>
</p>
