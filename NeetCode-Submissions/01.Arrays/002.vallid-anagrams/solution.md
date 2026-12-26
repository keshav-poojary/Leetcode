# Valid Anagram

## Approach

Anagrams must have equal lengths and the same characters with the same multiplicities. First reject strings with different lengths. Then sort copies of both strings and compare them; equal sorted strings are anagrams.

This is the sorting approach used by `solution.cpp`. For lowercase English letters, a 26-entry frequency array can reduce time to `O(n)`.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant S as String s
    participant T as String t
    Caller->>Solution: isAnagram(s, t)
    alt lengths differ
        Solution-->>Caller: false
    else lengths match
        Solution->>S: sort characters
        Solution->>T: sort characters
        Solution->>Solution: compare sorted strings
        Solution-->>Caller: comparison result
    end
```

## Complexity

- Time: `O(n log n)` for strings of length `n`.
- Extra space: depends on the sorting implementation; the source comment's `O(1)` assumes in-place sorting and ignores its implementation-specific stack usage.

## Character set note

The current problem constrains inputs to lowercase English letters. For Unicode text, count normalized Unicode code points (or grapheme clusters if that is the intended definition), rather than assuming a fixed 26-character alphabet.
