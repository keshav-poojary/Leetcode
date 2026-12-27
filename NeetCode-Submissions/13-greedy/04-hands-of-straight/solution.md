# Hand of Straights

## Idea in simple words

Count how many cards have each value. The smallest remaining card must begin a group; otherwise, there would be no way to use it. For each group, use one card of that value and the next `groupSize - 1` consecutive values.

## Steps

1. If the hand size is not divisible by `groupSize`, return false.
2. Count the occurrences of every card value in an ordered map.
3. Take the smallest value still in the map as the start of the next group.
4. Decrease the count for each consecutive value in that group.
5. If any needed value is missing, return false; otherwise continue until all cards are used.

## Sequence diagram

```mermaid
sequenceDiagram
    participant Caller
    participant Solution
    participant Counts as Ordered card counts
    Caller->>Solution: isNStraightHand(hand, groupSize)
    alt Hand size is not divisible by groupSize
        Solution-->>Caller: false
    else Hand can be split into full-size groups
        Solution->>Counts: count each card value
        loop While cards remain
            Solution->>Counts: read smallest remaining value
            loop For each value in the consecutive group
                Solution->>Counts: use one card of required value
                alt Required card is missing
                    Solution-->>Caller: false
                else Card is available
                    Solution->>Counts: decrement count and erase if zero
                end
            end
        end
        Solution-->>Caller: true
    end
```

## Complexity

- Time: `O(n log n)` with the ordered map, where `n` is the number of cards.
- Space: `O(n)` for card counts.
