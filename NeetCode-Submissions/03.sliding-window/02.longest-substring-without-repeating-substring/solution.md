# Longest Substring Without Repeating Characters

## Approach

Maintain a window `[left, right]` whose characters are unique and a frequency map for the window. Expand the window by adding `s[right]`. If its frequency becomes greater than one, move `left` forward and decrement the departing characters until the repeated character is removed. After restoring the unique-character invariant, update the longest window length.

This matches the current implementation.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Counts as Window frequency map
    Caller->>Solution: lengthOfLongestSubstring(s)
    loop For each right index
        Solution->>Counts: increment count of s[right]
        loop While s[right] occurs more than once
            Solution->>Counts: decrement count of s[left]
            Solution->>Solution: increment left
        end
        Solution->>Solution: update best length to right - left + 1
    end
    Solution-->>Caller: longest valid window length
```

## Complexity

- Time: `O(n log d)` with the source's `std::map`, where `d` is the number of distinct characters. With a hash map, average time is `O(n)`.
- Space: `O(d)`, at most one entry per distinct character in the current window.
