# Add Two Numbers

## Approach

The digits are stored in reverse order, so add corresponding nodes from the least significant digit onward. At each step, sum the available digits and the carry, append `sum % 10` to the result, and set the next carry to `sum / 10`. Continue while either input has digits or a carry remains.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant L1 as Number 1 list
    participant L2 as Number 2 list
    participant Result as Sum list
    Caller->>Solution: addTwoNumbers(l1, l2)
    loop While either input has nodes or carry is nonzero
        Solution->>L1: read current digit if present
        Solution->>L2: read current digit if present
        Solution->>Solution: sum digits and carry
        Solution->>Result: append sum modulo 10
        Solution->>Solution: carry = sum divided by 10
        Solution->>L1: advance if node exists
        Solution->>L2: advance if node exists
    end
    Solution-->>Caller: result list after dummy head
```

## Complexity

Let `n` and `m` be the lengths of the input lists.

- Time: `O(max(n, m))`.
- Space: `O(max(n, m))` for the newly created result list.
