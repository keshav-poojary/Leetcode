# Minimum Window Substring

## Approach

Count the required occurrences of each character in `t`. Expand the right side of the window across `s`, decrementing the remaining count for each character encountered. Increment `matched` only when a character was still needed, so duplicate requirements in `t` are respected.

Once the window contains all `t` characters, try to shrink it from the left. Record the shortest valid window, then restore the departing character's requirement. If that character becomes needed again, the window is no longer valid and expansion resumes.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Counts as Required character counts
    Caller->>Solution: minWindow(s, t)
    Solution->>Counts: count required characters from t
    loop Move right endpoint across s
        Solution->>Counts: check and decrement count for s[right]
        Solution->>Solution: increase matched count if needed
        loop While all required characters are matched
            Solution->>Solution: save window if it is the shortest
            Solution->>Counts: restore count for s[left]
            Solution->>Solution: decrement matched if a character is needed again
            Solution->>Solution: increment left
        end
    end
    alt A valid window was found
        Solution-->>Caller: shortest covering substring
    else No valid window
        Solution-->>Caller: empty string
    end
```

## Complexity

- Time: `O(m + n)` average with hash-based character counts, where `m = s.length()` and `n = t.length()`. The ordered map in `solution.cpp` adds a logarithmic factor per map operation.
- Space: `O(d)`, where `d` is the number of distinct characters stored in the map.
