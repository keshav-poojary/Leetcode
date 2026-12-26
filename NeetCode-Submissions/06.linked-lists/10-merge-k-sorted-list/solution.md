# Merge K Sorted Lists

## Current approach

Traverse every input list and copy its values into a vector. Sort the vector, then create a new linked list from the sorted values. This returns a sorted list but does not reuse the original nodes.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Lists as Input lists
    participant Values as Value vector
    participant Result as New linked list
    Caller->>Solution: mergeKLists(lists)
    loop For each input list
        loop For each node in that list
            Solution->>Lists: read node value
            Lists-->>Solution: value
            Solution->>Values: append value
        end
    end
    Solution->>Values: sort all values
    loop For each sorted value
        Solution->>Result: allocate and append new node
    end
    Solution-->>Caller: head of new sorted list
```

## Complexity

Let `N` be the total number of nodes across all lists.

- Time: `O(N log N)`.
- Extra space: `O(N)` for the value vector and newly allocated output nodes.

A min-heap containing at most one current node per input list can merge the lists in `O(N log k)` time, where `k` is the number of lists.
