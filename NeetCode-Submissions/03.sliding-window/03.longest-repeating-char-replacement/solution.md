# Longest Repeating Character Replacement

## Approach

Maintain a window and the frequency of each uppercase letter in it. The window can be changed into one repeated character if:

`window length - highest character frequency <= k`

For each new right endpoint, update its character count and find the maximum frequency. If the window requires more than `k` replacements, move the left endpoint forward once and update the counts. Track the maximum valid window length.

The current implementation recomputes the maximum frequency by scanning and copying a `std::map` each time. Since there are only 26 uppercase letters, this is bounded work per character, though a 26-entry array avoids the map-copy overhead.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Counts as Character frequencies
    Caller->>Solution: characterReplacement(s, k)
    loop For each right endpoint
        Solution->>Counts: increment count of s[right]
        Solution->>Counts: find highest frequency
        Solution->>Solution: calculate window length - highest frequency
        alt Required replacements <= k
            Solution->>Solution: update best length
        else Required replacements > k
            Solution->>Counts: decrement count of s[left]
            Solution->>Solution: increment left
            Solution->>Counts: recompute highest frequency
        end
    end
    Solution-->>Caller: longest achievable window length
```

## Complexity

- Time: `O(26n)` with the fixed uppercase alphabet, which is `O(n)` for this constraint. The map is copied and scanned on each iteration.
- Space: `O(26)`, bounded by the uppercase English alphabet.
