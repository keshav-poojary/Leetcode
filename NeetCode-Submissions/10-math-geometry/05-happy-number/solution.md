# Happy Number

## Idea in simple words

Replace a number with the sum of the squares of its digits, then repeat. If the result reaches `1`, the number is happy. For positive integers, an unhappy number eventually reaches `4`, so the solution can stop when it reaches either `1` or `4`.

For example, `19` becomes `1² + 9² = 82`, then `8² + 2² = 68`, then `6² + 8² = 100`, and finally `1`.

## Steps

1. Split the number into digits using `% 10` and `/ 10`.
2. Add the square of each digit.
3. Replace the number with that sum.
4. Repeat until the number is `1` or `4`.
5. Return true only if it reached `1`.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Helper as Sum squares of digits
    Caller->>Solution: isHappy(n)
    loop While n is neither 1 nor 4
        Solution->>Helper: calculate sum of squared digits
        loop For each digit
            Helper->>Helper: add digit * digit
        end
        Helper-->>Solution: new number
        Solution->>Solution: set n to new number
    end
    alt n equals 1
        Solution-->>Caller: true
    else n equals 4
        Solution-->>Caller: false
    end
```

## Complexity

- Time: `O(log n)` for the initial digit processing; after one transformation the value is bounded, so only a bounded number of further steps are needed.
- Extra space: `O(1)`.
