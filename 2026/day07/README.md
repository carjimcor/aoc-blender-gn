# Day 7: Lava Flows

https://adventofcode.com/2026/day/7

**Part 1:** the input describes named locations on a plane, each one by its coordinates, by its offset from another location or as the middle point between two others; find the coordinates of the location called SHOVEL.

**Part 2:** find the coordinates of the location called X, which no line describes directly: it only appears as one of the two ends of a middle point.

There is no visualization for this day, only an idea for one below. One file solves both parts. Part 1 can be solved by placing a location once the ones it depends on are placed, but part 2 cannot: X sits in a group of locations that are only described in terms of each other. So every location is stored as `scale * root + offset`, its position in terms of another unknown location, and every line is an equation that either ties two groups together or pins a whole group down. I would not have solved part 2 without AI: this method was explained to me by Claude, and I then built the nodes.

<p align="center">
  <img src="media/visualization-idea.webp" alt="Visualization idea: hollow points drift in two clusters; line by line they are tied together and snap into place as filled points, until SHOVEL and X are marked" width="480"><br>
  <em>Visualization idea, not built: a made-up input, animated outside Blender</em>
</p>

## Notes

- The "Puzzle Input" node is inside the `_controls` group. It holds a made-up input, not mine, generated with a script written with AI: two clusters around the origin, and every location can be placed. Paste your own input over it.
- The solution is a simulation: go to frame 1 and play. Each frame is one pass over every line. The made-up input needs 13 frames, and a real one a similar number; the answers are right once they stop changing.
- The answers are in the Viewer: P1 and P2.
- `_controls` also holds Scale (0.001), which shrinks the coordinates so that 32-bit floats stay exact enough, and the Seed of the name hashes.
- The output is one point per location at its place, with SHOVEL and X larger.

## Solution

### Day 07

The main tree makes the points (Init Points) and runs a Simulation zone, one pass per frame. Inside it a Repeat zone applies the lines one at a time (Apply Line), since two lines applied at once could rewrite the same group in two ways. After the zone, the points whose scale is 0 are known and move to their offset, and Get Point Position reads SHOVEL and X.

![Day 07 main tree](media/main-tree.png)

### _controls

`_controls` holds the inputs shared by the other trees: the lines of the input, the Scale and the Seed.

![_controls group](media/controls.png)

### Init Points

Init Points makes three points per line, one per name the line can mention: the location it describes and up to two references. Each point stores its line, the hash of its name, its coefficient in the equation of the line and the constant of that equation. A line that gives coordinates is `1 * A = (x, y)`, an offset is `1 * A - 1 * B = (dx, dy)` and a middle point is `2 * Z - 1 * A - 1 * B = 0`. Each point also starts as its own unknown: root = its name, scale = 1, offset = 0.

![Init Points group](media/init-points.png)

### Parse Line

Parse Line splits a line into words and tells its kind from the words "from" and "at". It gives the name being described, the one or two names it refers to, and the coordinates, multiplied by Scale.

![Parse Line group](media/parse-line.png)

### Parse Coordinates

Parse Coordinates turns a text such as `+12,-7` into a vector.

![Parse Coordinates group](media/parse-coordinates.png)

### Apply Line

Apply Line applies one line to all the points. Line Equation rewrites the line in terms of roots, and Pick Root is used twice to find the first root in it (a) and a second one (b). If a third root is left, the line waits for a later pass. Otherwise the line gives `a = k * b + V`, and Rewrite Root replaces a in every point that hangs from it. With no second root, k is 0 and the group of a becomes known.

![Apply Line group](media/apply-line.png)

### Line Equation

Line Equation takes the three points of a line and substitutes what is known so far. W is the total weight of each root, the sum of coefficient times scale over the points that share it, and C is the constant minus the sum of coefficient times offset. It returns the points whose root still has a weight; the roots that cancel out or are already known drop out.

![Line Equation group](media/line-equation.png)

### Pick Root

Pick Root gives the root and the weight of the first point it receives, whether there is one, and the points that hang from a different root.

![Pick Root group](media/pick-root.png)

### Rewrite Root

Rewrite Root updates every point that hangs from a root, in this order: the offset grows by scale times V, the scale is multiplied by k, and the root becomes the new one if there is one.

![Rewrite Root group](media/rewrite-root.png)

### Get Point Position

Get Point Position finds the known point with a given name and gives its coordinates, divided by Scale and rounded.

![Get Point Position group](media/get-point-position.png)

## Visualization idea

An idea for an animation, drawn with Python and a made-up input of 67 locations (made with AI, not in Blender). Every location starts as a hollow point away from its place. The lines are applied one by one, with the current line at the top: an unknown group moves as one while it waits, and when a line pins it down its points snap into place and turn blue. The thin segments are the offsets and middle points already used. SHOVEL is marked in yellow and X in green.

<p align="center">
  <img src="media/visualization-idea.webp" alt="Visualization idea: groups of hollow points drift until a line pins them down, and SHOVEL and X are marked at the end" width="480"><br>
  <em>A made-up input, animated outside Blender</em>
</p>
