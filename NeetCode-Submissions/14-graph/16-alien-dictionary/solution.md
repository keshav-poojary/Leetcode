# Alien Dictionary

## Idea

Compare adjacent words in the dictionary. The first different character gives a directed ordering edge:

```text
s1[i] -> s2[i]
```

The alien alphabet is obtained by topologically sorting these character edges.

## Steps

1. Build a directed graph for characters `0` through `k - 1`.
2. Compare neighboring words.
3. At the first differing character, add the ordering edge.
4. Calculate every character's indegree.
5. Add zero-indegree characters to a queue.
6. Perform topological sorting.
7. Convert character indices back to letters.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Dictionary
    participant Graph
    participant Queue
    Caller->>Dictionary: compare adjacent words
    loop For each word pair
        Dictionary-->>Caller: first differing character
        Caller->>Graph: add ordering edge
    end
    Caller->>Queue: add zero-indegree characters
    loop Queue is not empty
        Queue-->>Caller: remove character
        Caller->>Graph: reduce neighbor indegrees
        Graph-->>Queue: enqueue newly available characters
    end
    Caller-->>Caller: convert characters to alphabet
```

## Complexity

- Time: `O(N * M + K + E)`
- Space: `O(K + E)`
