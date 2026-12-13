# Day 6: Obscured Airfield

https://adventofcode.com/2026/day/6

**Part 1:** the input lists, for each light of a square grid, some of the lights it is wired to, with the lights in no particular order; find the light in the middle of the grid.

**Part 2:** the grid can still be turned and mirrored in eight ways; place it so that lights 1, 2 and 3 are at three given coordinates and find the coordinates of light 2026.

There is no visualization for this day, only an idea for one below. The wires become the edges of a mesh, and counting steps along them does the rest: the middle is the light farthest from the border, and the steps from two neighbouring corners work as the two coordinates of every light. Part 2 tries the eight placements and keeps the one that fits.

<p align="center">
  <img src="media/visualization-idea.webp" alt="Visualization idea: a tangled 9 by 9 grid of lights is untangled, then moved, mirrored and rotated until lights 1, 2 and 3 sit on their marks" width="480"><br>
  <em>Visualization idea, not built: a made-up grid, animated outside Blender</em>
</p>

## Notes

- The "Puzzle Input" node holds a made-up input, not a real one. Paste your own input over it.
- The answers are in the two Viewers: P1 and P2.
- The coordinates of lights 1, 2 and 3 are typed into three nodes of the main tree: the Translation of the Transform Geometry in the zone (light 1) and the Distance nodes of the two frames (lights 2 and 3). Change them if yours differ.
- The output is the grid of wires, untangled and in its final place.

## Solution

### Day 06

The main tree builds the tangled mesh (Grid Positions, Create Connections, Preserve ID), finds the middle light (Find Center) and flattens the grid (Corner A, Adjacent Corner B, Flatten). It then moves light 1 to the origin, so that turning or mirroring the grid leaves it still. A For Each Element zone makes the eight placements from its index: a quarter turn for each index modulo 4, mirrored for indices 4 to 7, then moved to the coordinates of light 1. Only the placement that also has lights 2 and 3 at their coordinates passes the Switch, and Position of ID reads light 2026 from it.

![Day 06 main tree](media/main-tree.png)

### Grid Positions

Grid Positions finds the highest ID in the input and makes a grid of points with room for it, one point per ID. These are the tangled positions: light N sits on point N - 1. The IDs can have gaps, so the side is the square root of the highest ID, rounded up.

![Grid Positions group](media/grid-positions.png)

### Create Connections

Create Connections makes the wires. A For Each Element zone goes through the lines, and a second one through the lights listed on a line: each wire is a two-point Mesh Line from the point of the first light to the point of the listed one. Merge by Distance then welds the ends that meet, which leaves one vertex per light and one edge per wire.

![Create Connections group](media/create-connections.png)

### Preserve ID

Preserve ID stores the ID of each light on its vertex, since merging changes the order of the vertices: the index of the nearest grid point plus 1.

![Preserve ID group](media/preserve-id.png)

### Find Center

Find Center marks the border, the vertices with fewer than four wires, and counts the steps from every vertex to it with Shortest Edge Paths. The vertex with the most steps is the middle: the mesh is sorted by that count, and the ID of the first vertex is the answer to part 1.

![Find Center group](media/find-center.png)

### Corner A

Corner A picks one corner, the first vertex with two wires, and gives the steps from every vertex to it. Accumulate Field counts the corners seen so far, which tells the first one apart.

![Corner A group](media/corner-a.png)

### Adjacent Corner B

Adjacent Corner B picks a corner next to A and gives the steps to it. The opposite corner is the farthest vertex from A, and the two corners next to A are at half that distance; the first of them is B.

![Adjacent Corner B group](media/adjacent-corner-b.png)

### Flatten

Flatten places each light at X = steps to A and Y = steps to B. The result is the grid as a rhombus, turned 45 degrees and larger by the square root of 2, so a Transform Geometry turns it back and scales it down until neighbouring lights are 1 apart.

![Flatten group](media/flatten.png)

### Position of ID

Position of ID gives the position of the light with a given ID: the mean of Attribute Statistic over a selection of one vertex.

![Position of ID group](media/position-of-id.png)

## Visualization idea

An idea for an animation, drawn with Python and a made-up 9 by 9 grid (made with AI, not in Blender). The lights start where their IDs put them, with the wires crossing, and travel to their place in the flat grid, where the middle light turns yellow. The grid then moves until light 1 is on its mark, and is mirrored and rotated around it until lights 2 and 3 reach theirs. The green light is the one part 2 asks for.

<p align="center">
  <img src="media/visualization-idea.webp" alt="Visualization idea: the grid is untangled, mirrored and rotated around light 1 until the three marks turn green" width="480"><br>
  <em>A made-up grid, animated outside Blender</em>
</p>
