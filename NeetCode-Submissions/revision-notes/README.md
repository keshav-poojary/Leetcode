# NeetCode Revision Notes

Use this as a pattern-first revision guide. Before solving, identify the signal in the problem, choose the matching pattern, then recall the critical edge case and complexity.

## Fast pattern map

| If the problem says or looks like | Try |
|---|---|
| duplicate, missing, frequency, map of values | Hashing |
| sorted array, search answer, minimize/maximize a threshold | Binary search |
| subarray/substring under a window constraint | Sliding window |
| opposite ends or sorted pairs | Two pointers |
| nested or valid-bracket-like structure | Stack |
| kth largest/smallest, closest, top K, frequent | Heap |
| all combinations, permutations, choices | Backtracking |
| repeated node or component in a grid | DFS/BFS |
| shortest path, weighted graph | Dijkstra/Bellman-Ford-style relaxation |
| prerequisite before task | Topological sort |
| minimum tree cost or connect all nodes | Prim/Kruskal |
| intervals overlap or need sorting | Interval greedy |
| local/greedy choices make future answer easier | Greedy |
| repeated overlapping subproblems | Dynamic programming |
| linked node reorder/cycle/middle | Fast/slow pointers or stack |

## Revision sheets

- [Arrays and Hashing](./01-arrays-and-hashing.md)
- [Two Pointers](./02-two-pointers.md)
- [Sliding Window](./03-sliding-window.md)
- [Stack](./04-stack.md)
- [Binary Search](./05-binary-search.md)
- [Linked Lists](./06-linked-list.md)
- [Binary Trees](./07-binary-tree.md)
- [Heaps](./08-heaps.md)
- [Backtracking](./09-backtracking.md)
- [Math and Geometry](./10-math-and-geometry.md)
- [Bit Manipulation](./11-bit-manipulation.md)
- [Intervals](./12-intervals.md)
- [Greedy](./13-greedy.md)
- [Graphs](./14-graphs.md)

## Universal review checklist

1. Confirm input validity and constraints.
2. Name the pattern before coding.
3. State the invariant: what stays true after every step.
4. List edge cases: empty input, duplicates, negatives, `n = 1`, overflow.
5. Derive time and space complexity.
6. Trace one example manually.
7. After solving, reduce the solution to 3-5 lines of understanding.
