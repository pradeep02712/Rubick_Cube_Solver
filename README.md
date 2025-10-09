Rubik_Cube_Solver/
├─ src/
│ ├─ cube.hpp / cube.cpp # Cube representation, moves
│ ├─ solvers/
│ │ ├─ ida_star.hpp / .cpp # IDA* engine + pruning
│ │ ├─ thistlethwaite.hpp / .cpp # G0..G4 reducer
│ │ └─ kociemba.hpp / .cpp # (optional) 2-phase
│ ├─ tables/ # Generated pruning/phase tables
│ ├─ vision/ # (optional) OpenCV scanner
│ └─ main.cpp # CLI entry
├─ include/ # Public headers (if any)
├─ data/ # Sample cube states
├─ CMakeLists.txt
└─ README.md


> If your structure differs, keep this section in sync with your actual folders.

---

## 🧠 How It Works (High-Level)

1. **Cube Model**: Facelets or cubie model (corner/edge orientation & permutation).
2. **Moves**: Quarter/half turns in a fixed order (e.g., `U U' U2 R R' R2 ...`).
3. **Heuristics**:
   - **IDA\***: iterative deepening on `f(n)=g(n)+h(n)`, `h(n)` from pruning tables.
   - **Thistlethwaite**: reduce constraints across subgroups with precomputed lookups.
   - **Kociemba**: two-phase search with compact tables to jump to near-optimal solutions.
4. **Validation**: Check color counts, parity, and orientation constraints before solving.
5. **Output**: Move sequence, length in HTM/QTM, and timing.

---

## 🚀 Quick Start

### Prerequisites
- **Compiler**: C++17 or later (GCC/Clang/MSVC).  
  On Windows (MinGW): `g++ --version` should show C++17 support.
- **CMake**: 3.16+ recommended.
- *(Optional)* **OpenCV** (4.x) for camera scanning.

### Build (CMake)
```bash
# From repository root
mkdir build && cd build
cmake -DCMAKE_BUILD_TYPE=Release -DENABLE_OPENCV=OFF ..
cmake --build . --config Release


Enable camera scanning:

cmake -DCMAKE_BUILD_TYPE=Release -DENABLE_OPENCV=ON -DOpenCV_DIR="path\to\opencv" ..
cmake --build . --config Release

Run
# Basic usage (CLI mode)
./rubik_solver --solver ida --state "UUUUUUUUURRRRRRRRRFFFFFFFFFDDDDDDDDDLLLLLLLLLBBBBBBBBB"

# From file
./rubik_solver --solver thistle --state-file ./data/scramble1.cube

# With time & metrics
./rubik_solver --solver ida --max-depth 30 --time-limit-ms 5000 --print-stats

🖥️ CLI Usage
rubik_solver [OPTIONS]

Required:
  --solver {ida,thistle,kociemba}   Choose solving engine.
  --state "<54-facelets>"           Concatenated faces in URFDLB order,
                                    each face row-major (9 chars).
  OR
  --state-file <path>               File containing a single state string.

Optional:
  --metric {HTM,QTM}                Default: HTM
  --max-depth <int>                 Iterative limit for IDA* (default: 30)
  --time-limit-ms <int>             Abort search after this time (0 = no limit)
  --tables-dir <path>               Cache directory for pruning tables
  --print-stats                     Print nodes, depth, branching, time
  --scan                            (With OpenCV) scan cube via webcam
  --verbose                         Extra logs
  -h, --help                        Show help

State Format

Face order: U R F D L B

Per face: 9 characters (row-major).

Colors (example mapping): U=U, R=R, F=F, D=D, L=L, B=B (you can map to W,R,G,Y,O,B if you prefer, but keep it consistent).

Example solved state:

UUUUUUUUURRRRRRRRRFFFFFFFFFDDDDDDDDDLLLLLLLLLBBBBBBBBB

📈 Examples
# Example 1: IDA* with pruning
./rubik_solver --solver ida --state "UUU...BBB" --print-stats

# Example 2: Thistlethwaite from file
./rubik_solver --solver thistle --state-file ./data/hard1.cube --metric HTM

# Example 3: Kociemba 2-phase (shorter solutions, needs tables)
./rubik_solver --solver kociemba --state-file ./data/random_scramble.cube


Expected output:

Solution (HTM): R U R' U' F R2 U' ...
Length: 21
Nodes: 1,245,330
Time: 142 ms

🧪 Testing

Unit tests for:

Move correctness (inverses, composition)

Orientation/perm parity constraints

Heuristic admissibility (IDA*)

Table consistency

Build & run tests:

cmake -DBUILD_TESTS=ON ..
cmake --build . --config Release
ctest --output-on-failure

⚙️ Performance Tips

Build in Release mode.

Persist tables under src/tables/ to avoid regen each run.

Prefer HTM with balanced move ordering for stable pruning.

Use time-limit for near-real-time solutions and return best-so-far.

📷 (Optional) Vision Scanning

Enable with -DENABLE_OPENCV=ON. The scanner:

Captures six faces

Classifies colors via k-means/LAB thresholds (configurable)

Outputs a validated state string (or a diff prompt if inconsistent)

Run:

./rubik_solver --scan --solver ida

🗺️ Roadmap

 Transposition tables for IDA* (hash-based)

 GPU-accelerated table generation

 Multi-threaded iterative deepening

 Mobile build (Android NDK) demo

🤝 Contributing

Pull requests are welcome!
Please ensure:

Reasonable test coverage

Clean commit messages

No heavy dependencies by default (OpenCV stays optional)


🙏 Acknowledgements

Herbert Kociemba’s 2-phase algorithm

Thistlethwaite’s subgroup reduction approach

Community resources on cube theory and pruning heuristics
