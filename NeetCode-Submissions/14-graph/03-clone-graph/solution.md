# Clone Graph

## Idea

Clone a graph without losing node identity or cycles. A map links every original node to its clone. BFS visits every original node once and creates clone neighbors.

## Steps

1. Return `null` for an empty graph.
2. Create the clone of the starting node and store it in the map.
3. Add the original start node to a queue.
4. Remove a node from the queue.
5. For every neighbor, create a clone if it does not exist and enqueue it.
6. Append the clone neighbor to the current clone.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Map
    participant Queue
    Caller->>Map: map original to clone
    Caller->>Queue: enqueue original node
    loop Queue is not empty
        Queue-->>Caller: remove original node
        loop For each neighbor
            alt Neighbor is not cloned
                Caller->>Map: create clone
                Caller->>Queue: enqueue original neighbor
            end
            Caller->>Map: append clone neighbor
        end
    end
    Map-->>Caller: return cloned root
```

## Complexity

- Time: `O(V + E)`
- Space: `O(V)`

