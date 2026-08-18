# Lab Report - CS218 Design and Analysis of Algorithms

## 1. LineSegments - Area covered by union of trapeziums

**Question:** Given `n` right-angle trapeziums, each with base on the x-axis and two edges parallel to the y-axis (corners `(a,0), (c,0), (a,b), (c,d)`), compute the total area covered by their union and the total length they cover on the x-axis.

**Solution:** Solved using a sweep-line approach over the x-axis combined with interval union, generalizing the classic "union of rectangles" area problem to slanted trapeziums, achieving O(n log n).

## 2. MinPeakMemory - Scheduling processes with minimum peak memory

**Question:** Given `n` processes with dependencies forming a DAG, each process `i` with memory requirement `m(i)` and inter-process data transfer costs `m(i,j)`, find a topological order (schedule) that minimizes the peak memory requirement during execution.

**Solution:** Solved using bitmask dynamic programming over subsets of scheduled processes, achieving O(2^n * poly(n)) instead of the brute-force O(n! * n^3).
