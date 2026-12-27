# Greedy

## What greedy needs

At every step, choose a local option that is safe to keep forever. Prove or clearly maintain an invariant.

## Common greedy choices

- Maximum subarray: reset only when current sum becomes negative.
- Jump Game: maintain farthest reachable index.
- Gas station: reset start when the running fuel becomes negative.
- Meeting intervals: keep earliest finish.
- Hands of Straights: start at the smallest card.
- Triplets: use component-wise maximum matching.
- Assign cookies: pair smallest child greed requirement with smallest cookie.

## Jump template

```cpp
int farthest = 0;
for (int i = 0; i <= farthest && i < n; i++)
    farthest = max(farthest, i + nums[i]);
```

## Critical points

- If a solution works by exchanging choices, greedy is likely.
- Sort only when a global ordering gives the optimal exchange.
- Track running result and reset it at the correct boundary.
- Negative fuel, negative subarray sum, or lost connectivity are common reset points.

**Common bugs:**

- Resetting without proof.
- Using the largest remaining value where smallest is required.
- Updating answer before the complete range is covered.
