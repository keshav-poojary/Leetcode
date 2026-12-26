# Valid Palindrome

## Approach

Filter the input to a new string containing only alphanumeric characters, converting each to lowercase. Then compare characters from both ends, moving inward. Any mismatch means the string is not a palindrome; if the pointers meet or cross, it is.

This matches `solution.cpp`. A two-pointer scan over the original string can avoid allocating the filtered copy, but this implementation is straightforward and uses `O(n)` extra space.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Filtered as Normalized string
    Caller->>Solution: isPalindrome(s)
    loop For each character c in s
        Solution->>Solution: check whether c is alphanumeric
        alt c is alphanumeric
            Solution->>Filtered: append lowercase(c)
        else c is punctuation or whitespace
            Solution->>Solution: skip c
        end
    end
    Solution->>Solution: set low and high to string ends
    loop While low < high
        Solution->>Filtered: compare characters at low and high
        alt Characters differ
            Solution-->>Caller: false
        else Characters match
            Solution->>Solution: move low forward and high backward
        end
    end
    Solution-->>Caller: true
```

## Complexity

- Time: `O(n)`.
- Space: `O(n)` for the normalized string.
