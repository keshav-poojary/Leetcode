# Gas Station

## Idea in simple words

First compare the total gas with the total travel cost. If there is less gas than cost overall, a full trip is impossible.

Otherwise, scan the stations while tracking the current tank. If the tank becomes negative at station `i`, none of the stations since the current start can be a valid start: together they did not have enough gas to reach `i + 1`. Start over at the next station.

## Steps

1. Add all gas amounts and all costs.
2. If total gas is less than total cost, return `-1`.
3. Scan stations, adding `gas[i] - cost[i]` to the current tank.
4. If the tank drops below zero, set the next station as the candidate start and reset the tank.
5. Return the candidate start.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Stations as Gas and cost arrays
    Caller->>Solution: canCompleteCircuit(gas, cost)
    Solution->>Stations: calculate total gas and total cost
    alt Total gas is less than total cost
        Solution-->>Caller: -1
    else A full trip is possible in total
        loop For each station
            Solution->>Stations: read gas[i] and cost[i]
            Stations-->>Solution: amounts
            Solution->>Solution: add gas[i] - cost[i] to tank
            alt Tank becomes negative
                Solution->>Solution: candidate start = i + 1, reset tank
            end
        end
        Solution-->>Caller: candidate start index
    end
```

## Complexity

- Time: `O(n)`.
- Extra space: `O(1)`.
