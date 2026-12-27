# Course Schedule

## Idea

A course and all its prerequisites form a directed graph. The courses can be completed exactly when the graph has no cycle.

Use Kahn's algorithm to perform a topological sort.

## Steps

1. Build an edge from prerequisite to dependent course.
2. Count incoming edges for every course.
3. Add every zero-indegree course to a queue.
4. Remove a course from the queue.
5. Decrease indegree for every dependent course.
6. Enqueue newly zero-indegree courses.
7. Return true if all courses were processed.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Graph
    participant Queue
    Caller->>Graph: build directed graph
    Caller->>Queue: add zero-indegree courses
    loop Queue is not empty
        Queue-->>Caller: remove course
        Caller->>Graph: reduce dependent indegrees
        Graph-->>Queue: add newly available courses
    end
    Caller-->>Caller: compare processed count with courses
```

## Complexity

- Time: `O(V + E)`
- Space: `O(V + E)`

