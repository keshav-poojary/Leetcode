# Min Stack

## Approach

Maintain two stacks:

- The value stack stores every pushed value.
- The minimum stack stores each value that is less than or equal to the current minimum.

On `pop`, remove the value from the minimum stack too when it equals the popped value. Keeping duplicate minimum values is important: when one copy is popped, the next minimum remains available.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant MinStack
    participant Values as Value stack
    participant Minimums as Minimum stack
    Caller->>MinStack: push(value)
    MinStack->>Values: push value
    alt Minimum stack is empty or value <= current minimum
        MinStack->>Minimums: push value
    end
    Caller->>MinStack: getMin()
    MinStack->>Minimums: read top
    Minimums-->>Caller: current minimum
    Caller->>MinStack: pop()
    MinStack->>Values: pop top value
    alt Popped value equals current minimum
        MinStack->>Minimums: pop top minimum
    end
    Caller->>MinStack: top()
    MinStack->>Values: read top
    Values-->>Caller: top value
```

## Complexity

- `push`, `pop`, `top`, and `getMin`: `O(1)` each.
- Space: `O(n)` across the two stacks.
