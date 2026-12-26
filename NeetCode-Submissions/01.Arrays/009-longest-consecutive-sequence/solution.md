# Longest Consecutive Sequence

## Approach

The current `solution.cpp` sorts the array, then scans adjacent values. A difference of one extends the current consecutive run; a duplicate is ignored; any larger gap starts a new run. The longest run length is returned.

Sorting makes this implementation straightforward, but its `O(n log n)` time does not satisfy the problem's required `O(n)` time. The standard linear-time approach stores values in a hash set and only starts counting from values whose predecessor (`x - 1`) is absent.

## Sequence diagram (current sorting approach)

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Array
    Caller->>Solution: longestConsecutive(nums)
    alt nums is empty
        Solution-->>Caller: 0
    else nums is not empty
        Solution->>Array: sort ascending
        loop For each adjacent pair
            Solution->>Array: read nums[i - 1], nums[i]
            alt difference is 1
                Solution->>Solution: extend run and update maximum
            else difference is 0
                Solution->>Solution: ignore duplicate
            else difference is greater than 1
                Solution->>Solution: reset current run
            end
        end
        Solution-->>Caller: maximum run length
    end
```

## Complexity

- Time: `O(n log n)` due to sorting; this does not meet the required linear-time bound.
- Extra space: `O(1)` apart from sorting implementation details; sorting the input also changes its order.

## Linear-time alternative

Insert all values into a hash set. For each value `x` with no `x - 1` in the set, count upward from `x` while consecutive values exist. Keep the maximum count. This takes average `O(n)` time and `O(n)` space.
