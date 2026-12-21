# Grids and pathfinding

Creeps always take the shortest way around your towers. This page covers how the game finds that route.

## What it is

The board is a **grid**, aka a 2D array of square tiles. Each tile has a column and a row, so `(4, 0)` is the fifth column of the top row. Godot's type for that is `Vector2i`, where the `i` means the numbers are integers.

**Pathfinding** is finding the cheapest way between two tiles. It's the classic shortest path problem: each tile is a node in a graph, with edges to its neighbors.

This game uses **A\*** (pronounced "A star"), which is basically Dijkstra's algorithm with a sense of direction. Dijkstra spreads out evenly from the start. A\* adds a guess of how far each tile is from the goal, aka the **heuristic**, and tries the promising tiles first. As long as the guess never overestimates, the result is still the shortest path.

## How this project uses it

Godot comes with A\* for grids, so there's nothing to write by hand! The board sets up an `AStarGrid2D` once:

```gdscript
_grid.region = Rect2i(0, 0, columns, rows)
_grid.diagonal_mode = AStarGrid2D.DIAGONAL_MODE_ONLY_IF_NO_OBSTACLES
_grid.default_estimate_heuristic = AStarGrid2D.HEURISTIC_OCTILE   # the guess, for 8 directions
_grid.update()                                                    # build the grid
```

([scripts/rules/board.gd, lines 13-22](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/rules/board.gd#L13-L22))

A tower marks its tile as **solid**, and then the route is found again:

```gdscript
_grid.set_point_solid(tile, true)
_update_route()     # calls _grid.get_id_path(start, exit)
```

([scripts/rules/board.gd, lines 50-55](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/rules/board.gd#L50-L55))

The route is just a list of tiles. A creep doesn't search for anything itself. It only remembers how far it has walked, and `position_at(distance)` turns that into a spot on the board ([scripts/rules/board.gd, lines 63-68](https://github.com/mikeciav/tower-defense-poc/blob/6cc6cc53506797b6fafcb6ffba346274acabf571/scripts/rules/board.gd#L63-L68)).

## Gotchas

- **Without diagonals, "shortest" can look silly.** The first version only allowed up, down, left and right. Walking straight at a wall and then along it is exactly as long as zigzagging towards the gap, so the creeps took the silly-looking one. Allowing diagonals made them head straight for the gap.
- **Diagonals can leak through walls.** Two towers that touch only at the corners look like a wall, but a plain diagonal step slips right between them. `DIAGONAL_MODE_ONLY_IF_NO_OBSTACLES` only allows a diagonal when both tiles beside it are free.
- **A diagonal step is longer.** It covers about 1.41 tiles, not 1. The board adds up the real distances, otherwise creeps would speed up on diagonals.
- **Don't forget to call `update()`** after changing the grid's size, since the grid can't be used until then. Marking a tile solid doesn't need it.

## Related

- [Mazing](Mazing) - how players use the route to their advantage
- [Separating rules from visuals](Separating-Rules-from-Visuals) - why the board knows nothing about pixels
- [Tower attacks](Tower-Attacks) - geometry in tile units
- [Aura towers](Aura-Towers) - square distance on a grid
- [Godot docs: AStarGrid2D](https://docs.godotengine.org/en/stable/classes/class_astargrid2d.html)
