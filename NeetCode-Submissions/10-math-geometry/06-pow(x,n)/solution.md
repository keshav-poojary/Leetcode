# Pow(x, n)

## Idea in simple words

Use exponentiation by squaring instead of multiplying `x` by itself `n` times. When the exponent is even, square `x` and halve the exponent. When it is odd, multiply the answer by `x` once and reduce the exponent.

For a negative exponent, use the reciprocal (`1 / x`) and make the exponent positive.

## Steps

1. Start the answer at `1`.
2. If `n` is negative, set `x` to `1 / x` and make `n` positive.
3. While `n` is greater than zero:
   - If `n` is odd, multiply the answer by `x` and subtract one from `n`.
   - If `n` is even, square `x` and divide `n` by two.
4. Return the answer.

The implementation accepts `n` as `long long`, so it can safely negate the minimum 32-bit exponent.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    Caller->>Solution: myPow(x, n)
    alt n is negative
        Solution->>Solution: x = 1 / x, n = -n
    end
    Solution->>Solution: answer = 1
    loop While n > 0
        alt n is odd
            Solution->>Solution: answer *= x
            Solution->>Solution: n = n - 1
        else n is even
            Solution->>Solution: x *= x
            Solution->>Solution: n = n / 2
        end
    end
    Solution-->>Caller: answer
```

## Complexity

- Time: `O(log |n|)`.
- Extra space: `O(1)`.
