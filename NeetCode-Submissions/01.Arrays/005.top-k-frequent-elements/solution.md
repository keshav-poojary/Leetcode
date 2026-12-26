# Top K Frequent Elements

## Approach

Count the occurrences of each distinct value in a map. Copy each value and its frequency into a vector, sort that vector by descending frequency, then take the first `k` values.

This describes `solution.cpp`. It returns valid top-frequency values when the answer is unique as guaranteed by the problem. However, sorting all distinct values takes `O(u log u)`, where `u` is the number of unique values, so it does not meet the follow-up requirement to be better than `O(n log n)`. A bucket-sort approach can meet that requirement in `O(n)` time.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Counts as Frequency map
    participant Ranked as Frequency vector
    Caller->>Solution: topKFrequent(nums, k)
    loop For each number x
        Solution->>Counts: increment count[x]
    end
    Solution->>Counts: enumerate values and counts
    Counts-->>Solution: distinct value-frequency pairs
    Solution->>Ranked: copy pairs
    Solution->>Ranked: sort by descending frequency
    loop Until k values are selected
        Solution->>Ranked: read next value
    end
    Solution-->>Caller: k most frequent values
```

## Complexity

Let `n` be the number of input elements and `u` the number of distinct values.

- Time: `O(n + u log u)`.
- Space: `O(u)`.
