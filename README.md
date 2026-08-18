# DAA Lab Exercises (CS218)

Programming assignments from CS218 - Design and Analysis of Algorithms.

## Exercises

- [LineSegments](LineSegments) - Area covered by union of trapeziums (sweep-line, O(n log n))
- [MinPeakMemory](MinPeakMemory) - Scheduling processes with minimum peak memory requirement (bitmask DP, O(2^n * poly(n)))

See [REPORT.md](REPORT.md) for the problem statements and solution approach.

## Build & run

```bash
g++ -O2 -o helper helper.cpp
./helper < input1.txt
```

Each folder has sample `input*`/`output*` files to check results against.
# daa-main
