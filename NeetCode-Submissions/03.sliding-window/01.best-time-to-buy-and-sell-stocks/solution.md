# Best Time to Buy and Sell Stock

## Approach

Scan prices in day order while tracking the lowest price seen so far. For each day, calculate the profit from buying at that minimum and selling today, then update the best profit. This preserves the required buy-before-sell order because the minimum is updated with today's price before computing today's profit, which also allows a zero profit when buying and selling on the same day conceptually; an actual profitable trade still uses different days.

The source initializes the best profit to `INT_MIN`, but the first day's difference is zero, so the returned result is at least zero as required.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Prices
    Caller->>Solution: maxProfit(prices)
    Solution->>Solution: initialize minimum price and best profit
    loop For each day
        Solution->>Prices: read today's price
        Prices-->>Solution: price
        Solution->>Solution: update minimum price seen so far
        Solution->>Solution: calculate today's possible profit
        Solution->>Solution: update best profit
    end
    Solution-->>Caller: maximum profit
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
