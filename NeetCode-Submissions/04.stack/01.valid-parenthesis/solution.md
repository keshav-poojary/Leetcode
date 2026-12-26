# Valid Parentheses

## Approach

Scan the string from left to right. Push each opening bracket onto a stack. For a closing bracket, the stack must be non-empty and its top must be the matching opening bracket; otherwise the string is invalid. Pop a matching opener. The string is valid only if the stack is empty after the scan.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Brackets as Opening-bracket stack
    Caller->>Solution: isValid(s)
    loop For each character
        alt Character is an opening bracket
            Solution->>Brackets: push character
        else Character is a closing bracket
            Solution->>Brackets: check top and match type
            alt Stack is empty or top does not match
                Solution-->>Caller: false
            else Matching opener is on top
                Solution->>Brackets: pop opener
            end
        end
    end
    Solution->>Brackets: check whether stack is empty
    Brackets-->>Solution: empty or not empty
    Solution-->>Caller: validity result
```

## Complexity

- Time: `O(n)`.
- Space: `O(n)` in the worst case when all characters are opening brackets.
