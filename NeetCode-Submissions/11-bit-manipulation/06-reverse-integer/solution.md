# Reverse Integer

## Idea in simple words

Take the last decimal digit using `% 10`, append it to the result by multiplying the result by 10, and remove that digit from the input using `/ 10`. Continue until no digits remain.

For example, `123` becomes `3`, then `32`, then `321`.

## Steps

1. Start the result at zero.
2. Get the last digit with `x % 10`.
3. Append it to the result: `result = result * 10 + digit`.
4. Remove the last digit from `x` with `x / 10`.
5. Return zero if the reversed value is outside the 32-bit signed integer range.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Number as Remaining input digits
    Caller->>Solution: reverse(x)
    loop While x is not zero
        Solution->>Number: get last digit with x % 10
        Number-->>Solution: digit
        Solution->>Solution: append digit to result
        Solution->>Number: remove last digit with x / 10
    end
    Solution->>Solution: check signed 32-bit range
    alt Result is out of range
        Solution-->>Caller: 0
    else Result fits
        Solution-->>Caller: reversed integer
    end
```

## Complexity

- Time: `O(d)`, where `d` is the number of decimal digits.
- Extra space: `O(1)`.

## Constraint note

The current code stores the intermediate result in `long long`, although the problem says not to use a 64-bit integer. To follow that constraint, check whether appending the next digit would overflow before doing `result * 10 + digit`.
