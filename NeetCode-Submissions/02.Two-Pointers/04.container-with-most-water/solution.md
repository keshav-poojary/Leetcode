# Container With Most Water

## Approach

Start with the widest possible container, using the first and last lines. Its area is the distance between the lines multiplied by the shorter height. Record the best area seen so far.

Move the pointer at the shorter line inward. The shorter line limits the current water height, and moving the taller line inward would only reduce width without improving that limiting height. Continue until the pointers meet.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Heights as Height array
    Caller->>Solution: maxArea(height)
    Solution->>Solution: left = first, right = last, best = 0
    loop While left < right
        Solution->>Heights: read height[left] and height[right]
        Heights-->>Solution: endpoint heights
        Solution->>Solution: area = min(endpoint heights) * width
        Solution->>Solution: update best area
        alt left height is shorter
            Solution->>Solution: increment left
        else right height is shorter or equal
            Solution->>Solution: decrement right
        end
    end
    Solution-->>Caller: best area
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
