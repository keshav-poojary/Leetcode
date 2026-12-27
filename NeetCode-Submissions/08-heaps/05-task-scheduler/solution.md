# Task Scheduler

## Idea in simple words

Place task frequencies in a max heap. In every interval of length `n + 1`, execute up to `n + 1` different available tasks, prioritizing the tasks with the greatest remaining frequency.

After executing a task, decrease its frequency and save it temporarily. Reinsert tasks with remaining executions after the interval ends.

## Steps

1. Count the frequency of every task.
2. Insert frequencies into a max heap.
3. Process up to `n + 1` tasks for the current interval.
4. Decrease every executed frequency by one.
5. Temporarily store each executed task.
6. Reinsert tasks that still have remaining executions.
7. Add the interval length to the answer, or only the number of executed tasks if the heap is empty.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Heap as Max heap
    participant Waiting
    Caller->>Heap: insert task frequencies
    loop Heap is not empty
        loop Up to n + 1 available tasks
            Heap->>Heap: remove highest frequency
            Heap-->>Waiting: decrease and temporarily store
        end
        Waiting->>Heap: reinsert tasks with remaining work
        Heap-->>Caller: add interval time
    end
```

## Complexity

- Time: `O(T log T)`, where `T` is the number of tasks or processed intervals
- Space: `O(T)` for the heap and temporary interval list

