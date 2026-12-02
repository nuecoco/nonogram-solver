# Nonogram Solver

Entry for the make.fun bounty `nonogram-solver-01-run-20261202` — build the best nonogram solver.

- `main.ts` — single-file solver, run with Node 22 (`node main.ts`). It reads puzzles from the input directory and writes answers to the output directory.
- Practice set score: 1,000,000 (10/10 puzzles), deterministic, ~15 s for the full set (60 s budget).
- Algorithm: exact boolean line DP + belief propagation + BP-guided decimation + DFS tail, written from scratch.
