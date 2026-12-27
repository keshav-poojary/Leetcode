# Heaps

## Heap selection

| Need | Heap |
|---|---|
| kth largest / largest candidate to reject | Min heap of size k |
| kth smallest / smallest candidate to reject | Max heap of size k |
| closest K | Max heap by distance |
| merge shortest costs | Min heap |
| median stream | Max heap lower half + min heap upper half |

## Templates

### K largest

```cpp
priority_queue<int, vector<int>, greater<int>> heap;
for (int x : nums) {
    heap.push(x);
    if (heap.size() > k) heap.pop();
}
```

### Median

```text
lower half = max heap
upper half = min heap
size difference <= 1
```

## Crucial points

- Heap root is the boundary element.
- A min heap stores the smallest at top.
- A max heap stores the largest at top.
- Task scheduler: schedule highest-frequency tasks in each cycle.
- Twitter: timestamps decide news feed order; cap each merge at 10.

**Common bugs:**

- Choosing heap direction backward.
- Forgetting to rebalance median heaps.
- Using a heap of pairs with the wrong comparator.
