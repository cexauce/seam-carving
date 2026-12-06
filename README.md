# Seam Carving

A Python implementation of the energy and seam-finding steps of **seam carving**, a content-aware image resizing technique. It was written in 2020 by Colombe Mboungou as the programming project for the *Algorithms, Data Structures and Problem Solving* course at Halmstad University. The assignment is adapted from Princeton's [COS 226 Seam Carving assignment](https://www.cs.princeton.edu/courses/archive/fall20/cos226/assignments/seam/specification.php).

All the code lives in the notebook [`project-adsps-Colombe MBOUNGOU 2020.ipynb`](project-adsps-Colombe%20MBOUNGOU%202020.ipynb).

## What is seam carving?

Ordinary resizing either **scales** the image, which squashes or stretches everything in it, or **crops** it, which throws away whatever lies near the edges. Seam carving, introduced by Shai Avidan and Ariel Shamir in *"Seam Carving for Content-Aware Image Resizing"* (SIGGRAPH 2007), shrinks an image one pixel of width or height at a time. Each step removes the least noticeable path of pixels, so the important content keeps its shape while flat, uniform regions (sky, walls, water) absorb most of the reduction.

Each step does three things:

1. **Compute an energy for every pixel.** Energy measures how "important" a pixel is. High energy means a sharp change in colour, such as an edge or texture. Low energy means the pixel blends into its neighbours.
2. **Find the minimum-energy seam.** A seam is a connected path of pixels that crosses the whole image:
   - A *vertical seam* runs from top to bottom with exactly one pixel per row. Removing it reduces the width by 1.
   - A *horizontal seam* runs from left to right with exactly one pixel per column. Removing it reduces the height by 1.

   Consecutive pixels in a seam must be adjacent, either directly below or diagonally below (for a vertical seam). Seams do not wrap around the image's edges.
3. **Remove the seam** and repeat until the image reaches the target size.

This project implements steps 1 and 2.

### Coordinates

Pixel `(x, y)` is column `x`, row `y`. `(0, 0)` is the top-left corner and `(W-1, H-1)` is the bottom-right corner.

### Energy: the dual-gradient function

The energy of pixel `(x, y)` is

```
energy(x, y) = sqrt( Δx²(x, y) + Δy²(x, y) )

Δx²(x, y) = Rx² + Gx² + Bx²     where Rx = R(x+1, y) − R(x−1, y), and likewise for G and B
Δy²(x, y) = Ry² + Gy² + By²     where Ry = R(x, y+1) − R(x, y−1), and likewise for G and B
```

On the borders, the image is treated as if it wraps around: the left neighbour of column `0` is column `W-1`, and the top neighbour of row `0` is row `H-1`. If the image is only one pixel wide or high, the gradient in that direction is 0.

### Finding a seam as a shortest-path problem

Finding the minimum-energy seam is a shortest-path problem on a directed acyclic graph:

- **Vertices:** one per pixel, so `W × H` vertices.
- **Edges:** for a vertical seam, pixel `(x, y)` has edges to `(x−1, y+1)`, `(x, y+1)` and `(x+1, y+1)`, where those pixels exist. Pixels in the bottom row have no outgoing edges, and pixels in the side columns have only two. That gives roughly `3 × W × (H−1)` edges.
- **Weights:** the weights are on the vertices, not the edges. A path's cost is the sum of the energies of the pixels it visits.
- **Sources and targets:** the path may start at any pixel in the top row and end at any pixel in the bottom row.

Horizontal seams work the same way with the axes swapped.

## Implementation

| Piece | Role |
|---|---|
| `PriorityQ` | Min-priority queue built on `heapq`. It removes entries lazily, by marking them as removed. |
| `pix(x, y, width)` / `coordinates(v, width)` | Convert between `(x, y)` coordinates and a single vertex index `x + y·W`. |
| `vert_adjacentTo` / `horiz_adjacentTo` | Return a pixel's outgoing edges for a vertical or horizontal seam. |
| `seam_carving._calculate_energy` | Fills the energy matrix with the dual-gradient energy, wrapping around at the borders. |
| `seam_carving.dijsktra_vseam` / `dijsktra_hseam` | Run Dijkstra's algorithm once from each top-row pixel (or left-column pixel). The distance and path tables are shared between runs, so they end up holding the best path from any source. |
| `seam_carving.vertical_seam` / `horizontal_seam` | Scan the last row (or column) for the lowest total energy. They return the seam as a list of x coordinates, one per row, or y coordinates, one per column. |
| `energy_im`, `show_v_seam`, `show_h_seam` | Draw the energy as a greyscale image, with the seam marked in green. |

The code does not define a graph class. The graph exists only implicitly, through the vertex numbering and the adjacency functions.

### Complexity and a better approach

Running Dijkstra once from each of the `W` sources costs about `O(W · WH log(WH))`. Because the graph is a DAG whose vertices are already in topological order (row by row), you can compute the same result with **dynamic programming** in a single pass, in `O(WH)` time:

```
cost[x][0] = energy[x][0]
cost[x][y] = energy[x][y] + min(cost[x−1][y−1], cost[x][y−1], cost[x+1][y−1])
```

Then pick the smallest `cost` in the bottom row and trace back through the stored predecessors. The course introduces this technique the week after the project.

## Running it

Requirements: Python 3 (written with 3.8), [Pillow](https://pypi.org/project/pillow/) and Jupyter.

```bash
pip install pillow notebook
jupyter notebook "project-adsps-Colombe MBOUNGOU 2020.ipynb"
```

Run the cells in order, then experiment in the test cell:

```python
sc = seam_carving("6x5.png")
sc.energy_im()        # energy as a greyscale image
sc.vertical_seam()    # → [3, 4, 3, 2, 2]
sc.horizontal_seam()  # → [2, 2, 1, 2, 1, 2]
sc.show_v_seam()      # energy image with the vertical seam in green
```

## Test data

The repository includes small test images named `WxH.png`, from `1x1` up to `12x10`. Most of them come with a `WxH.printseams.txt` file that gives the expected energy table, the minimum vertical and horizontal seams, and their total energies. For example, `3x4.printseams.txt` contains:

```
Vertical seam: { 0 0 0 0 }
 144.25*  228.08   144.25
 144.25*  228.53   145.67
 144.25*  228.09   144.25
 144.25*  228.53   145.67
Total energy = 577.002600
```

When several seams have the same minimum energy, any one of them is a correct answer.

## Limitations

- Only seam *finding* is implemented. The code never removes a seam, so it cannot actually resize an image yet.
- Debug `print` calls are still in the queue-filling helpers and the seam functions, so they produce a lot of console output.
- `PriorityQ.decrease_key` calls a method `_insert` that does not exist. Nothing in the code calls `decrease_key`, so this does not cause any errors.

## References

- S. Avidan and A. Shamir, [*Seam Carving for Content-Aware Image Resizing*](https://dl.acm.org/doi/10.1145/1276377.1276390), ACM SIGGRAPH 2007.
- [Princeton COS 226: Seam Carving assignment](https://www.cs.princeton.edu/courses/archive/fall20/cos226/assignments/seam/specification.php)
- [Seam carving on Wikipedia](https://en.wikipedia.org/wiki/Seam_carving)
- [Interactive seam carving demo](https://www.aryan.app/seam-carving/)
