# Largest Rectangle in Histogram

## Approach

For each bar, find the nearest strictly smaller bar on both sides. The current bar can be the limiting height of a rectangle spanning every bar between those smaller bars. Its area is:

`height[i] * (nextSmaller[i] - previousSmaller[i] - 1)`

Monotonic stacks find the previous and next smaller indices in linear time. When no smaller bar exists on a side, use the corresponding array boundary (`-1` on the left and `n` on the right).

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Heights as Histogram heights
    participant Prev as Previous-smaller indices
    participant Next as Next-smaller indices
    Caller->>Solution: largestRectangleArea(heights)
    loop Scan left to right
        Solution->>Prev: pop indices with height >= current
        Solution->>Prev: record top index or -1
        Solution->>Prev: push current index
    end
    loop Scan right to left
        Solution->>Next: pop indices with height >= current
        Solution->>Next: record top index or n
        Solution->>Next: push current index
    end
    loop For each bar i
        Solution->>Heights: read height[i]
        Solution->>Solution: width = next[i] - previous[i] - 1
        Solution->>Solution: area = height[i] * width
        Solution->>Solution: update maximum area
    end
    Solution-->>Caller: maximum rectangle area
```

## Complexity

- Time: `O(n)`; each index is pushed and popped at most once in each scan.
- Space: `O(n)` for the two index arrays and monotonic stacks.
