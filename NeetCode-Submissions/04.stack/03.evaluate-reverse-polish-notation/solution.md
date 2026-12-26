# Evaluate Reverse Polish Notation

## Approach

Scan the tokens from left to right. Push integer operands onto a stack. When an operator appears, pop the right operand first, then the left operand, apply the operation in that order, and push the result. The final stack value is the expression result.

Operand order matters for subtraction and division: if the popped values are `right` and then `left`, evaluate `left - right` or `left / right`.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Values as Operand stack
    Caller->>Solution: evalRPN(tokens)
    loop For each token
        alt Token is an integer
            Solution->>Values: push parsed integer
        else Token is an operator
            Solution->>Values: pop right operand
            Values-->>Solution: right value
            Solution->>Values: pop left operand
            Values-->>Solution: left value
            Solution->>Solution: apply left operator right
            Solution->>Values: push result
        end
    end
    Solution->>Values: read final result
    Values-->>Caller: expression value
```

## Complexity

- Time: `O(n)` for `n` tokens.
- Space: `O(n)` in the worst case for the operand stack.
