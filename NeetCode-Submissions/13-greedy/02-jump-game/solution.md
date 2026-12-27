# Jump Game

## Idea in simple words

Track the farthest index reachable so far. If the scan reaches an index beyond that point, there is no way to get there, so return false. Otherwise, each position may extend the farthest reachable index.

## Steps

1. Start with index `0` as the farthest reachable position.
2. Scan the array from left to right.
3. If the current index is beyond the farthest reachable position, return false.
4. Update the farthest reachable position with `i + nums[i]`.
5. If the scan completes, the last index is reachable.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Numbers as Jump lengths
    Caller->>Solution: canJump(nums)
    Solution->>Solution: farthest = 0
    loop For each index i
        alt i is greater than farthest
            Solution-->>Caller: false
        else i is reachable
            Solution->>Numbers: read nums[i]
            Numbers-->>Solution: maximum jump
            Solution->>Solution: farthest = max(farthest, i + nums[i])
        end
    end
    Solution-->>Caller: true
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
