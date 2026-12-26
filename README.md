# Rubik's Cube Solver

An optimal 3×3 Rubik's Cube solver in C++ that uses iterative-deepening A* with a corner pattern database, alongside three cube representations and simpler search algorithms for comparison.

![C++14](https://img.shields.io/badge/C%2B%2B-14-00599C?logo=cplusplus&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-3.20%2B-064F8C?logo=cmake&logoColor=white)

## Highlights

- **Three cube models** behind one abstract interface: 3D array, flat 1D array and a 64-bit bitboard.
- **Four solvers**, templated on the cube model and its hash function: DFS, BFS, IDDFS and IDA*.
- **Corner pattern database** of 100,179,840 states (8! × 3⁷), packed two entries per byte into about 50 MB and included in the repository.
- **Move set** of 18 moves (quarter and half turns of all six faces).

## How it works

```mermaid
flowchart LR
    S["Scrambled cube"] --> I["IDA* search"]
    DB[("Corner pattern database<br/>depths 0 to 8")] -->|"lower bound on remaining moves"| I
    I -->|"cost exceeds bound"| B["Raise bound to the<br/>smallest rejected cost"]
    B --> I
    I --> R["Move sequence"]
```

The database is built by breadth-first search from the solved cube up to depth 8; positions not reached are stored as 9. Every stored value is therefore a lower bound on the true distance, so the heuristic is admissible and the solutions returned are shortest in this move set. Each iteration orders its frontier with a priority queue on `depth + estimate`.

| Algorithm | File | Practical use |
|---|---|---|
| DFS | [`Solver/DFSSolver.h`](Solver/DFSSolver.h) | Depth-limited baseline |
| BFS | [`Solver/BFSSolver.h`](Solver/BFSSolver.h) | Shortest path for shallow scrambles; memory-bound |
| IDDFS | [`Solver/IDDFSSolver.h`](Solver/IDDFSSolver.h) | Shortest path with low memory, shallow scrambles |
| IDA* | [`Solver/IDAstarSolver.h`](Solver/IDAstarSolver.h) | Deeper scrambles, guided by the database |

## Build and run

Requires GCC or MinGW (the sources use `<bits/stdc++.h>`).

1. Clone the repository.

   ```bash
   git clone https://github.com/pradeep02712/Rubick_Cube_Solver.git
   cd Rubick_Cube_Solver
   ```

2. In [`main.cpp`](main.cpp), set `fileName` to the database path on your machine, for example `"Databases/cornerDepth5V1.txt"`. It currently holds an absolute path from the original development setup.

3. Compile. `-include cassert` is needed on recent GCC releases.

   ```bash
   g++ -std=c++14 -O2 -include cassert -IModel main.cpp Model/*.cpp PatternDatabases/*.cpp -o solver
   ./solver
   ```

A `CMakeLists.txt` is also provided; with a recent GCC, pass `-DCMAKE_CXX_FLAGS="-include cassert"` when configuring.

## Example

`main.cpp` scrambles a cube with 13 random moves, prints it, solves it with IDA*, and prints the solved cube and the solution. One run (GCC 16.1, `-O2`):

```text
Scramble: U' B' R2 R2 U R' R2 F' F2 U R2 R2 D
Solution: D' U' F' R' U' B U
```

The solution is shorter than the scramble because consecutive random moves on one face cancel or combine.

To try another solver or cube model, edit `main.cpp`; it contains commented examples for each.

## Project layout

```text
Model/              Cube interface and the three representations
Solver/             DFS, BFS, IDDFS and IDA*
PatternDatabases/   Database builder, nibble array, permutation ranking
Databases/          Prebuilt corner database
main.cpp            Entry point
```

## Limitations

- Only corner positions are used as a heuristic. Without edge databases, search time grows quickly for deep scrambles.
- There is no command-line input; the scramble is generated in code.

## Acknowledgements

The pattern-database, nibble-array and permutation-ranking design follows the approach popularised by [benbotto/rubiks-cube-cracker](https://github.com/benbotto/rubiks-cube-cracker), based on Richard Korf's work on optimal Rubik's Cube solving.
