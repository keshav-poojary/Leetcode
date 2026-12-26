# 3Sum

## Approach

Sort the array. For each index `i`, use two pointers (`j = i + 1` and `k = last index`) to search for a pair whose sum is `-nums[i]`. If the three values sum to zero, store the triplet and move both pointers inward. If the sum is too large, decrement `k`; if too small, increment `j`.

The current implementation inserts sorted triplets into a set, which removes duplicates even though it does not skip repeated values while scanning. Sorting changes the input array's order.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Numbers as Sorted array
    participant Unique as Triplet set
    Caller->>Solution: threeSum(nums)
    Solution->>Numbers: sort nums
    loop For each fixed index i
        Solution->>Solution: set j = i + 1 and k = last index
        loop While j < k
            Solution->>Numbers: read nums[i], nums[j], nums[k]
            Numbers-->>Solution: three values
            Solution->>Solution: calculate their sum
            alt sum equals zero
                Solution->>Unique: insert sorted triplet
                Solution->>Solution: increment j and decrement k
            else sum is too large
                Solution->>Solution: decrement k
            else sum is too small
                Solution->>Solution: increment j
            end
        end
    end
    Solution->>Unique: collect unique triplets
    Unique-->>Solution: triplets
    Solution-->>Caller: result
```

## Complexity

Let `n` be the number of input values and `T` the number of distinct triplets found.

- Time: `O(n^2 log T)` for the two-pointer searches plus set insertion; commonly bounded as `O(n^2 log n)` in the worst case.
- Space: `O(T)` for the set and returned triplets, excluding sorting implementation details.
