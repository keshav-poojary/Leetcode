# Daily Temperatures

## Approach

Scan temperatures from right to left while keeping a stack of future day indices with strictly warmer temperatures. For each day, pop indices whose temperatures are less than or equal to today's temperature; they cannot be the next warmer day for today. If the stack remains non-empty, its top gives the nearest warmer day. Push today's index for earlier days to use.

The solution stores answers in reverse order during the backward scan, then reverses the result.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Temps as Temperatures
    participant Future as Stack of future day indices
    Caller->>Solution: dailyTemperatures(temperatures)
    loop For each day from right to left
        Solution->>Future: pop days with temperature <= today's
        Solution->>Future: check top index
        alt No warmer day remains
            Solution->>Solution: append 0
        else Warmer day exists
            Future-->>Solution: nearest warmer day index
            Solution->>Solution: append index difference
        end
        Solution->>Future: push today's index
    end
    Solution->>Solution: reverse answers
    Solution-->>Caller: wait days for each day
```

## Complexity

- Time: `O(n)`; each index is pushed and popped at most once.
- Space: `O(n)` for the stack and result.
