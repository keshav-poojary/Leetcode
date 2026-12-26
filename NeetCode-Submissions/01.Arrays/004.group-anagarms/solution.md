# Group Anagrams

## Approach

Use the sorted letters of a word as its canonical key. For each input word, sort a copy of it and append the original word to the group for that key. Words with the same sorted key are anagrams. Finally, collect the groups from the map.

An empty string also works: its key is the empty string, so it is placed in its own group or alongside other empty strings.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Groups as Map: sorted key -> words
    Caller->>Solution: groupAnagrams(strs)
    loop For each word
        Solution->>Solution: sort a copy to form key
        Solution->>Groups: append original word under key
        Groups-->>Solution: updated group
    end
    Solution->>Groups: read all groups
    Groups-->>Solution: grouped words
    Solution-->>Caller: vector of anagram groups
```

## Complexity

Let `n` be the number of strings and `k` their maximum length.

- Time: `O(n * k log k)` for sorting each word, plus map-operation overhead.
- Space: `O(n * k)` for keys and grouped words.
