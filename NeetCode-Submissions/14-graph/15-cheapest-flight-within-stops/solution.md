# Cheapest Flights Within K Stops

## Idea

This is a shortest-path search with a constraint on the number of flights. The priority queue stores `{stopsUsed, node, cost}`.

An old route can be useful only if it has a lower cost or fewer stops. This submission limits the route length to `k + 1` edges.

## Steps

1. Build a directed weighted graph.
2. Initialize distances to infinity.
3. Push the source with zero stops and cost `0`.
4. Pop the minimum-cost state.
5. Skip states that have used more than `k` stops.
6. Relax each outgoing flight.
7. Return the destination cost or `-1` if unreachable.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Graph
    participant Heap
    Caller->>Graph: build flight graph
    Caller->>Heap: push source state
    loop Heap is not empty
        Heap-->>Caller: pop state
        alt Stops are at most k
            loop For each outgoing flight
                Caller->>Graph: calculate new cost
                alt Cost improves
                    Caller->>Heap: push next state
                end
            end
        end
    end
    Caller-->>Caller: destination cost or -1
```

## Complexity

- Time: `O(E log V)` for states retained by the heap
- Space: `O(V + E)`

