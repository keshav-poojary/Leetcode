# Trapping Rain Water

## Approach

At each index, the water level is limited by the shorter of the highest bars to its left and right. The trapped water there is:

`min(leftMax[i], rightMax[i]) - height[i]`

Build a left-maximum array in a left-to-right pass and a right-maximum array in a right-to-left pass. Sum the trapped water at every index. This matches the current `solution.cpp`.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Heights as Height array
    participant LeftMax as Left maxima
    participant RightMax as Right maxima
    Caller->>Solution: trap(height)
    loop Left to right, each index i
        Solution->>Heights: read height[i]
        Heights-->>Solution: bar height
        Solution->>Solution: update running left maximum
        Solution->>LeftMax: store maximum through i
    end
    loop Right to left, each index i
        Solution->>Heights: read height[i]
        Heights-->>Solution: bar height
        Solution->>Solution: update running right maximum
        Solution->>RightMax: store maximum from i onward
    end
    Solution->>RightMax: reverse values to align indices
    loop For each index i
        Solution->>LeftMax: read leftMax[i]
        Solution->>RightMax: read rightMax[i]
        Solution->>Heights: read height[i]
        Solution->>Solution: add min(leftMax[i], rightMax[i]) - height[i]
    end
    Solution-->>Caller: total trapped water
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(n)` for the two maximum arrays.

## Space optimization

A two-pointer variant can maintain the maximum height seen from each side and accumulate water as the pointers converge. It preserves `O(n)` time while using `O(1)` extra space.
