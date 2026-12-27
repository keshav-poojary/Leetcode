# Course Schedule II

## Idea

Return a valid course order. This is a topological sort of the prerequisite graph.

If a topological sort cannot include every course, a cycle exists and no valid order is possible.

## Steps

1. Build a prerequisite-to-course adjacency list.
2. Calculate every course's indegree.
3. Enqueue all zero-indegree courses.
4. Process courses in FIFO order.
5. Append each course to the answer.
6. Reduce dependent indegrees.
7. Return the order only if every course was processed.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Graph
    participant Queue
    Caller->>Graph: build graph and indegrees
    Caller->>Queue: enqueue courses with indegree zero
    loop Queue is not empty
        Queue-->>Caller: remove course
        Caller->>Caller: append course
        Caller->>Graph: reduce dependent indegrees
        Graph-->>Queue: enqueue newly available courses
    end
    alt All courses processed
        Caller-->>Caller: return order
    else Cycle exists
        Caller-->>Caller: return empty order
    end
```

## Complexity

- Time: `O(V + E)`
- Space: `O(V + E)`

