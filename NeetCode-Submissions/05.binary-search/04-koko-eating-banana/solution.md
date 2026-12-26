# Koko Eating Bananas

## Approach

Binary-search the eating speed from `1` to the largest pile. For a candidate speed `k`, calculate the total hours as the sum of `ceil(pile / k)` for every pile. If the total fits within `h`, `k` is feasible and a smaller speed may work; otherwise, increase the speed. Keep the smallest feasible speed.

The ceiling for positive integers is calculated as `(pile + k - 1) / k`.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Piles
    Caller->>Solution: minEatingSpeed(piles, h)
    Solution->>Solution: set speed bounds to 1 and largest pile
    loop While speed bounds overlap
        Solution->>Solution: choose midpoint speed
        loop For each pile
            Solution->>Piles: read pile size
            Piles-->>Solution: bananas
            Solution->>Solution: add ceil(bananas / speed) hours
        end
        alt Required hours <= h
            Solution->>Solution: save speed and search lower speeds
        else Required hours > h
            Solution->>Solution: search higher speeds
        end
    end
    Solution-->>Caller: minimum feasible speed
```

## Complexity

Let `n` be the number of piles and `M` the largest pile.

- Time: `O(n log M)`.
- Extra space: `O(n)` in the current implementation because `feasible` receives and copies the piles vector by value. Passing it by `const` reference would use `O(1)` auxiliary space.
